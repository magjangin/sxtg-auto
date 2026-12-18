[한국어](../오토%20조작%20모드/README.md) · [English](../오토%20조작%20모드-en/README.md) · [日本語](../오토%20조작%20모드-ja/README.md) · [简体中文](../오토%20조작%20모드-zh-CN/README.md)

> このドキュメントは韓国語版の翻訳です。

# ScoreBlacker

Sixtar Gate STARTRAIL 用の MelonLoader MOD であり、スコアシステムを解析・操作するためのツールです。

## 概要

この MOD は Harmony パッチを使用してゲームのスコア計算システムをフックし、スコアの増加量を制限された刻み幅（`0.01` ずつ）に操作し、すべての判定を Perfect に強制変換する機能を提供します。

## 主な機能

### 1. スコア操作
- **制限されたスコア増加**: 元のスコア増加量を `0.01` ずつだけ増えるように制限
- **判定の強制変換**: すべての判定（Great、Good、Miss など）を自動で Perfect に変換
- **スコアフィールドの直接書き換え**: `JudgeScore`、`Score` プロパティおよび関連フィールドを操作後の値で上書き

### 2. シーン解析
- **プレイシーン解析**: `"Play"` シーンのロード時に Score 関連オブジェクトを自動検索して出力
- **型解析**: `Assembly-CSharp.dll` からスコア関連の型・メソッド・フィールドを自動検索
- **判定システム解析**: `RG_PS_Judgement` 型の詳細解析（フィールド、メソッド、判定タイプ enum）

### 3. キーボードショートカット
- **ESC 1 回**: `RG_PS_Pause.Show()` と `Start()` メソッドを強制呼び出し
- **ESC 2 回**（0.5 秒以内）: `RG_PS_Pause.Close()` メソッドを強制呼び出し
- **1 キー**: `Show()` と `Start()` メソッドを強制呼び出し

## プロジェクト構成

### コアクラス

#### `SceneDetector.cs`（メイン MOD）
- MelonLoader MOD エントリポイント
- Harmony パッチの適用と管理
- キーボード入力処理（ESC、`1` キー）
- シーンロードイベント処理
- スコア操作設定の管理（`ScoreMultiplier`、`AdditionalScore`、`DebugMode`）

#### `ScorePatches.cs`（スコアパッチ）
- `AddStarlightScore`: スターライトスコア加算メソッドをフック
- `CalculateJudgeScore`: 判定スコア計算メソッドをフック
- `OnScoreUpdated`: スコア更新メソッドをフック（コアロジック）
  - 判定を Perfect に強制変更
  - スコア増加を `0.01` ずつに制限
  - `JudgeScore` フィールドを直接書き換え
- `Score` / `JudgeScore` プロパティ getter をフック
- `AddCombo`: コンボ加算メソッドをフック

#### `JudgePatches.cs`（判定パッチ）
- `JudgeAction`: 判定アクションメソッドをフック
  - Postfix で全判定を Perfect に変更
  - 判定情報をログ出力
- `JudgeDivergence`: 判定分岐メソッドをフック
- `TryJudgeShortNote`: ショートノーツ判定メソッドをフック

#### `WidgetPatches.cs`（UI ウィジェットパッチ）
- `PlayWidget.OnGetScore`: UI へのスコア表示時をフック
- `RG_Scoreboard.InterpolateToScore`: スコアボードのスコア補間をフック
- `HighscoreMeter.OnGetScore`: ハイスコアメーターのスコアをフック
- 汎用フックメソッド:
  - `GenericIntPrefix`: `int` パラメータ 1 個のメソッドをフック
  - `GenericFloatPrefix`: `float` パラメータ 1 個のメソッドをフック
  - `GenericInt2Prefix`: `int` パラメータ 2 個のメソッドをフック
  - `GenericFloat2Prefix`: `float` パラメータ 2 個のメソッドをフック

### 解析ユーティリティクラス

#### `SceneAnalyzer.cs`
- プレイシーンで `"Score"` を含むオブジェクトを再帰的に検索
- オブジェクトパス、コンポーネント情報を出力
- 他の Analyzer を呼び出して詳細解析を実行

#### `JudgementAnalyzer.cs`
- `RG_PS_Judgement` 型の詳細解析:
  - すべてのフィールドを出力
  - スコア関連メソッドの詳細解析
  - 判定関連メソッドの詳細解析
  - `JudgeCounter` 型の解析
  - 判定タイプ enum の解析（Perfect、Great、Good など）

#### `ScoreTypeAnalyzer.cs`
- `"Score"` を含むすべての型を検索
- スコア管理関連の型を検索（`Manager`、`Judgement` など）
- 型のメソッド、フィールド、プロパティを出力

#### `PauseButtonsAnalyzer.cs`
- `RhythmGame.Play.PauseButtons` 型を解析
- Pause UI 関連の型を検索・解析

## 動作原理

### 1. 初期化処理
1. `SceneDetector.OnInitializeMelon()` で Harmony パッチを適用
2. `ApplyScorePatches()` でスコア関連メソッドを自動検索してフック
3. 汎用スコアメソッドを検索（`ApplyGenericScorePatches`）

### 2. スコア操作ロジック
1. **OnScoreUpdated Prefix**:
   - `JudgeCounter` の `judgeCount` 配列で Perfect 以外の判定をすべて `0` に設定
   - Perfect インデックス（`0`）にすべての判定数を合算
   - `JudgeScore` フィールドから元のスコアを読み取り
   - 元のスコアが `0.1` 以上増加していれば `LastManipulatedScore` を `0.01` 増加
   - パラメータ `__0` を操作後の値に置換
   - `JudgeScore` フィールドを直接書き換え

2. **OnScoreUpdated Postfix**:
   - `JudgeScore` フィールドが元の値に戻っていないか確認
   - 操作後の値で再度書き換え
   - その他の Score 関連フィールドも書き換え

3. **プロパティ Getter フック**:
   - `Score` / `JudgeScore` プロパティの読み取り時に操作後の値を返却

### 3. 判定の強制変更
- `JudgeAction` Postfix と `OnScoreUpdated` Prefix において:
  - `JudgeCounter` の `judgeCount` 配列を読み取り
  - インデックス `1` 以上（Perfect 以外の判定）の値をすべて `0` に設定
  - インデックス `0`（Perfect）にすべての判定数を合算

### 4. 汎用メソッドフック
- `Assembly-CSharp.dll` のすべての型を検索
- メソッド名に `"Score"` が含まれるか、パラメータ名に `"score"` が含まれるメソッドを自動フック
- パラメータ型（`int`/`float`）に応じて適切な汎用フックメソッドを選択

## 設定

### `SceneDetector` 静的フィールド
- `ScoreMultiplier` (`float`): スコア倍率（デフォルト: `1.0f`）
- `AdditionalScore` (`float`): 追加スコア（デフォルト: `0.0f`）
- `DebugMode` (`bool`): デバッグモード有効化フラグ（デフォルト: `false`）
- `LastManipulatedScore` (`float`): 操作後スコアの追跡値（`0.01` ずつ増加）

## ビルド

### 必要環境
- Visual Studio 2022 (MSBuild)
- .NET Framework 4.7.2
- MelonLoader（ゲームインストールフォルダに導入が必要）
- Harmony（MelonLoader に同梱）

### ビルド方法
1. **通常ビルド**: `build.bat` を実行
2. **クリーンビルド**: `clean_build.bat` を実行

ビルド出力: `scoreblacker\bin\Debug\scoreblacker.dll`

### インストール
1. ビルドした `scoreblacker.dll` をゲームの `Mods` フォルダにコピー
2. ゲーム起動時に MelonLoader が自動でロード

## フック対象メソッド一覧

### `RG_PS_Judgement` クラス
- `AddStarlightScore(float)`
- `CalculateJudgeScore(float)` (private)
- `OnScoreUpdated(int)` (private)
- `AddCombo(int)` (private)
- `JudgeAction()`
- `JudgeDivergence()`
- `TryJudgeShortNote()`
- `Score` プロパティ getter
- `JudgeScore` プロパティ getter

### UI ウィジェットクラス
- `PlayWidget.OnGetScore(int)`
- `PlayWidget.OnGetScore(int, int)`
- `RG_Scoreboard.InterpolateToScore(int)`
- `HighscoreMeter.OnGetScore(int)`

### 汎用フック
- `Assembly-CSharp.dll` 内のすべてのスコア関連メソッドを自動検索してフック

## ログ出力

### デバッグモード (`DebugMode = true`)
- フックした全メソッドの呼び出しログ
- スコア変更履歴
- 判定情報
- フィールド書き換え履歴

### 静音モード (`DebugMode = false`, デフォルト)
- 主要な動作のみログ出力
- スパム防止のため最小限のログに抑制

## ローカルモード

ローカルモードは、オンライン機能を使わずにローカル環境でゲームをプレイ・テストするためのモードです。

### 特徴
- **判定自動化**: すべてのノーツを自動で Perfect 判定
- **スコア安定化**: スコア増加を `0.01` ずつに制限し、一貫した結果を提供
- **オートプレイ**: 自動判定システムによる完全自動プレイ
- **シーン自動検出**: Play シーンで自動的に機能を有効化
- **結果ブロック**: オートプレイの結果がベストスコアやサーバーランキングに反映されないよう結果保存のエントリポイントをブロック

### 動作方式
1. ゲームが Play シーンとしてロードされると自動的にオートプレイを有効化
2. 毎フレーム現在のゲーム時刻をキャプチャ
3. 各レーンのノーツに対して正確なタイミングで自動判定
4. すべての判定を Perfect に強制変換
5. リザルトシーンで `ComparePlayResultHighScore`、`PostRequestPlayResult` をブロックしてベスト/ランキング反映を防止
6. ゲームシーンを離れると自動的に無効化

### 活用事例
1. カスタム譜面の開発および検証
2. ゲームシステムの解析
3. MOD 機能のテスト
4. オートプレイ動画およびデモの作成

## 拡張ドキュメント

### オートプレイ詳細ガイド
- [AUTOPLAY_GUIDE.md](./AUTOPLAY_GUIDE.md) - オートプレイシステムの動作原理、実装方式、デバッグのヒント
  - シーン検出メカニズム
  - 時刻キャプチャと同期
  - フィールドキャッシュとパフォーマンス最適化
  - ゲームの `AutoPlayJudge` メソッドの活用
  - オートプレイ結果保存/ランキングのブロック
  - デバッグと拡張性

## 注意事項

1. **ゲームバージョン互換性**: ゲームアップデート時に `Assembly-CSharp.dll` の型構造が変更される可能性があります
2. **オンライン機能**: 現在、オートプレイ結果はリザルトシーンの保存/ランキング送信エントリポイントでブロックしています
3. **デバッグモード**: 有効化すると大量のログが出力され、パフォーマンスに影響する可能性があります

## ライセンス

このプロジェクトは教育および研究目的で作成されました。
