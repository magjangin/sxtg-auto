[한국어](../오토%20조작%20모드/AUTOPLAY_GUIDE.md) · [English](../오토%20조작%20모드-en/AUTOPLAY_GUIDE.md) · [日本語](../오토%20조작%20모드-ja/AUTOPLAY_GUIDE.md) · [简体中文](../오토%20조작%20모드-zh-CN/AUTOPLAY_GUIDE.md)

> このドキュメントは韓国語版の翻訳です。

# オートプレイ（AutoPlay）システムガイド

## 概要

オートプレイは、Sixtar Gate STARTRAIL のリズムゲームプレイを自動で実行する機能です。Harmony パッチを使用してゲームの判定システムをフックし、現在時刻に合わせてノーツを自動で判定します。

## 動作原理

### 1. シーン検出（Scene Detection）

```text
MusicSelect シーン → "play"/"rhythm"/"game" を含む → AutoPlayEnabled = true
     ↓
  Play シーン ← オートプレイを自動有効化
     ↓
SelectMusic シーン → AutoPlayEnabled = false（自動無効化）
```

**実装箇所**: `Main.cs`
- `OnActiveSceneChanged()`: シーン変更を検出
- `IsPlaySceneName()`: プレイシーンかどうかを判定（複数パターンに対応）
  - `"play"` を含む
  - `"rhythm"` を含む
  - `"game"` を含む

### 2. 時刻キャプチャ（Time Capture）

ゲームの現在の再生時間をキャプチャしてオートプレイで使用します。

**実装箇所**: `AutoPlayPatch.cs` - `TimeCapturePatch` 内部クラス

```csharp
[HarmonyPatch]
private static class TimeCapturePatch
{
    private static MethodBase TargetMethod()
    {
        // ManagerPlay.CheckGameFinished(float currentTime) をフック
        var t = AccessTools.TypeByName("RhythmGame.Play.ManagerPlay") 
             ?? AccessTools.TypeByName("ManagerPlay");
        return AccessTools.Method(t, "CheckGameFinished", new[] { typeof(float) });
    }

    private static void Prefix(float __0)
    {
        Main.CurrentTimeSeconds = __0;  // 現在時刻を保存
    }
}
```

**特徴**:
- `ManagerPlay.CheckGameFinished(float currentTime)` の Prefix で時刻をキャプチャ
- すべてのゲーム更新フレームごとに現在時刻を更新
- `Main.CurrentTimeSeconds` に保存され、オートプレイから参照

### 3. オートプレイ判定ロジック

**実装箇所**: `AutoPlayPatch.cs` - `RG_PS_Judgement_Update_Postfix()`

```text
ゲーム更新フレーム
    ↓
RG_PS_Judgement.Update() 呼び出し
    ↓
Postfix 実行
    ↓
AutoPlayEnabled == true?
    ↓ (Yes)
全レーンを走査 (0 ~ numLanes-1)
    ↓
各レーンで AutoPlayJudge(currentTime, lane) を呼び出し
    ↓
自動判定を実行
```

### 4. フィールドキャッシュ（Field Caching）

初回実行時のみリフレクションでメソッド・フィールドを取得し、以降はキャッシュから再利用します。

**キャッシュ対象**:
```csharp
private static Action<RG_PS_Judgement, float, int> _autoPlayJudge;
private static FieldInfo _noteJudgeCursorField;
private static FieldInfo _numLanesField;
```

**キャッシュ処理メソッド**:
```csharp
private static void EnsureCaches()
{
    // 1. AutoPlayJudge メソッドのデリゲートを作成
    if (_autoPlayJudge == null)
    {
        var m = AccessTools.Method(typeof(RG_PS_Judgement), 
            "AutoPlayJudge", 
            new[] { typeof(float), typeof(int) });
        if (m != null)
            _autoPlayJudge = AccessTools.MethodDelegate<Action<RG_PS_Judgement, float, int>>(m);
    }

    // 2. フィールド情報をキャッシュ
    if (_noteJudgeCursorField == null)
        _noteJudgeCursorField = AccessTools.Field(typeof(RG_PS_Judgement), "noteJudgeCursor");
    if (_numLanesField == null)
        _numLanesField = AccessTools.Field(typeof(RG_PS_Judgement), "numLanes");
}
```

**パフォーマンス最適化**:
- キャッシュミス: 初回（起動時）に 1 回だけリフレクションを実行
- キャッシュヒット: 毎フレーム O(1) で参照
- リフレクションのオーバーヘッドを排除して 60FPS を維持

### 5. オートプレイ結果のブロック

オートプレイで進めた結果がベストスコア、フルコンボ、ランク更新、サーバーランキング送信に反映されないよう、リザルトシーンの保存エントリポイントのみをブロックします。

**実装箇所**: `SaveBestRankingBlockPatch.cs`

ブロック対象は次の 2 つです。

- `RhythmGame.Result.ManagerResult.ComparePlayResultHighScore`
  - ベストスコア、フルコンボ、ランク更新、`SavePlayData` の呼び出しフローをブロック
- `RhythmGame.Result.ManagerResult.PostRequestPlayResult`
  - `LyrebirdServer.PostUserScore` によるサーバーランキング送信フローをブロック

現在の実装では、プレイシーンに入ると `Main.BlockSaveBestRanking` を `true` に設定し、上記 2 つのメソッドの Prefix で `false` を返して元の処理の実行を阻止します。

## 主要メソッド

### Main.cs

#### `OnInitializeMelon()`
- MelonLoader 初期化エントリポイント
- Harmony パッチを適用
- シーン検出イベントを登録
- 初期シーン状態を適用

#### `OnActiveSceneChanged(Scene prev, Scene next)`
- シーン変更検出コールバック
- `ApplyAutoPlayByScene()` を呼び出し

#### `IsPlaySceneName(string sceneName)`
- プレイシーン判定ロジック
- `"play"`、`"rhythm"`、`"game"` が含まれるか確認
- バージョン互換性のため部分一致（`Contains`）を使用

#### `ApplyAutoPlayByScene(string sceneName)`
- シーン名に応じて `AutoPlayEnabled` を設定
- プレイシーン進入時に `BlockSaveBestRanking` を設定
- シーン離脱時に `CurrentTimeSeconds` を初期化
- 状態変化時のみログ出力（変化がなければ出力しない）

### AutoPlayPatch.cs

#### `RG_PS_Judgement_Update_Postfix(RG_PS_Judgement __instance)`
- Postfix: `RG_PS_Judgement.Update()` の後に実行
- 全レーンに対してオートプレイ判定を実行
- 例外処理: プレイ中のパッチエラーによるクラッシュを防止

#### `EnsureCaches()`
- フィールド/メソッドキャッシュの初期化
- 遅延初期化（Lazy Initialization）パターンを使用

#### `GetLaneCount(RG_PS_Judgement instance)`
- ゲームのレーン（判定チャンネル）数を取得
- 優先順位:
  1. `noteJudgeCursor` リストの長さ（最も信頼性が高い）
  2. `numLanes` フィールド値（範囲検証: `0 < n <= 10`）
  3. デフォルト値 `10`（最悪ケースのフォールバック）

### SaveBestRankingBlockPatch.cs

#### `TargetMethods()`
- 結果反映とサーバー送信の最上位エントリポイントのみをフック
- 現在のブロック対象:
  - `ComparePlayResultHighScore`
  - `PostRequestPlayResult`

#### `Prefix(MethodBase __originalMethod)`
- `Main.BlockSaveBestRanking == true` のとき元のメソッド実行をブロック
- ブロックされたメソッドは初回のみログ出力
- `false` を返すことで Harmony が元のメソッドを実行しないように制御

## ゲームの AutoPlayJudge メソッド

ゲーム自体に実装されている `RG_PS_Judgement.AutoPlayJudge(float currentTime, int lane)` メソッドを呼び出します。

**推定される動作**:
```text
現在時刻 (currentTime) と lane に基づいて
    ↓
該当レーンの次のノーツを検索（noteJudgeCursor を使用）
    ↓
ノーツの判定タイミング (hitTiming) と比較
    ↓
-50ms ~ +50ms（またはゲーム固有の範囲）以内であれば
    ↓
自動判定を実行（JudgeAction を呼び出し）
    ↓
Perfect 判定として処理
```

## 利点

1. **自動切り替え**: シーン変更時に自動で ON/OFF
2. **パフォーマンス**: キャッシュによりリフレクションのオーバーヘッドを最小化
3. **安定性**: 例外処理によりゲームクラッシュを防止
4. **柔軟性**: ゲームの `AutoPlayJudge` メソッドを活用（自前実装が不要）
5. **互換性**: ゲームバージョン変化に対応できる文字列ベースの型検索

## 注意事項

1. **シーン名**: ゲームバージョンによってシーン名が変わる場合があります
   - 大文字・小文字を区別せずに処理
   - 部分一致で柔軟性を確保

2. **メソッドシグネチャ**: `AutoPlayJudge(float, int)` メソッドが存在しない場合は動作しません
   - ゲームバージョン間の互換性問題が発生する可能性があります

3. **タイミング精度**: ゲーム側の判定幅に依存します
   - MOD 側の制御範囲外です

4. **マルチスレッド安全性**: `CurrentTimeSeconds` はメインスレッドからのみアクセスしてください
   - 別スレッドからアクセスすると競合状態（Race Condition）が発生する可能性があります

## デバッグのヒント

### オートプレイが動作しない場合

1. **ログの確認**:
   ```text
   [Scene] Play -> AutoPlay ON
   ```
   シーン検出が正常に動作しているか確認

2. **メソッドの存在確認**: ゲームに `AutoPlayJudge` メソッドがあるか確認
   - ゲームバージョンによってメソッド名が異なる場合があります

3. **タイミングの確認**: ゲーム時刻（`CurrentTimeSeconds`）が正常に更新されているか確認
   - `TimeCapturePatch` の `TargetMethod` が正しいか確認

4. **レーン数**: `GetLaneCount()` の戻り値を確認
   - ゲームの実際のレーン数と一致しているか確認

## 拡張性

### オートプレイ難易度の調整
- `AutoPlayJudge` 呼び出し前に時刻や判定範囲を調整
- Great/Good/Miss を混在させる実装も可能

### 選択的オートプレイ
- 特定のレーンだけオートプレイを有効化

### パフォーマンス監視
- オートプレイ有効時の FPS 監視
- キャッシュ効率の測定が可能

## 参考資料

- [Main.cs](../sxtg%20auto/Main.cs) - シーン検出と初期化
- [AutoPlayPatch.cs](../sxtg%20auto/AutoPlayPatch.cs) - オートプレイ実装
- [SaveBestRankingBlockPatch.cs](../sxtg%20auto/SaveBestRankingBlockPatch.cs) - オートプレイ結果保存/ランキングブロック
