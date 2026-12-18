[한국어](../오토%20조작%20모드/AUTOPLAY_GUIDE.md) · [English](../오토%20조작%20모드-en/AUTOPLAY_GUIDE.md) · [日本語](../오토%20조작%20모드-ja/AUTOPLAY_GUIDE.md) · [简体中文](../오토%20조작%20모드-zh-CN/AUTOPLAY_GUIDE.md)

> 本文档为韩语原版的翻译。

# 自动演奏（AutoPlay）系统指南

## 概述

自动演奏是用于自动游玩 Sixtar Gate STARTRAIL 节奏游戏谱面的功能。通过 Harmony 补丁 Hook 游戏的判定系统，并根据当前播放时间自动对音符进行判定。

## 工作原理

### 1. 场景检测（Scene Detection）

```text
MusicSelect 场景 → 包含 "play"/"rhythm"/"game" → AutoPlayEnabled = true
     ↓
  Play 场景 ← 自动开启自动演奏
     ↓
SelectMusic 场景 → AutoPlayEnabled = false（自动关闭）
```

**实现位置**：`Main.cs`
- `OnActiveSceneChanged()`：检测场景切换
- `IsPlaySceneName()`：判断是否为游玩场景（兼容多种命名）
  - 包含 `"play"`
  - 包含 `"rhythm"`
  - 包含 `"game"`

### 2. 时间捕获（Time Capture）

捕获游戏当前的播放时间以供自动演奏使用。

**实现位置**：`AutoPlayPatch.cs` - `TimeCapturePatch` 内部类

```csharp
[HarmonyPatch]
private static class TimeCapturePatch
{
    private static MethodBase TargetMethod()
    {
        // Hook ManagerPlay.CheckGameFinished(float currentTime)
        var t = AccessTools.TypeByName("RhythmGame.Play.ManagerPlay") 
             ?? AccessTools.TypeByName("ManagerPlay");
        return AccessTools.Method(t, "CheckGameFinished", new[] { typeof(float) });
    }

    private static void Prefix(float __0)
    {
        Main.CurrentTimeSeconds = __0;  // 保存当前时间
    }
}
```

**特点**：
- 在 `ManagerPlay.CheckGameFinished(float currentTime)` 的 Prefix 中捕获时间
- 在每个游戏更新帧刷新当前时间
- 保存在 `Main.CurrentTimeSeconds` 中供自动演奏引用

### 3. 自动演奏判定逻辑

**实现位置**：`AutoPlayPatch.cs` - `RG_PS_Judgement_Update_Postfix()`

```text
游戏更新帧
    ↓
调用 RG_PS_Judgement.Update()
    ↓
执行 Postfix
    ↓
AutoPlayEnabled == true?
    ↓ (Yes)
遍历所有轨道 (0 ~ numLanes-1)
    ↓
在每条轨道上调用 AutoPlayJudge(currentTime, lane)
    ↓
执行自动判定
```

### 4. 字段缓存（Field Caching）

仅在首次运行时通过反射查找方法/字段，之后直接从缓存复用。

**缓存目标**：
```csharp
private static Action<RG_PS_Judgement, float, int> _autoPlayJudge;
private static FieldInfo _noteJudgeCursorField;
private static FieldInfo _numLanesField;
```

**缓存方法**：
```csharp
private static void EnsureCaches()
{
    // 1. 创建 AutoPlayJudge 方法委托
    if (_autoPlayJudge == null)
    {
        var m = AccessTools.Method(typeof(RG_PS_Judgement), 
            "AutoPlayJudge", 
            new[] { typeof(float), typeof(int) });
        if (m != null)
            _autoPlayJudge = AccessTools.MethodDelegate<Action<RG_PS_Judgement, float, int>>(m);
    }

    // 2. 缓存字段信息
    if (_noteJudgeCursorField == null)
        _noteJudgeCursorField = AccessTools.Field(typeof(RG_PS_Judgement), "noteJudgeCursor");
    if (_numLanesField == null)
        _numLanesField = AccessTools.Field(typeof(RG_PS_Judgement), "numLanes");
}
```

**性能优化**：
- 缓存未命中：仅在首次（程序启动时）执行 1 次反射
- 缓存命中：每帧 O(1) 查询
- 消除反射开销以维持 60FPS

### 5. 拦截自动演奏结果

仅拦截结算场景中的成绩保存入口，使自动演奏的成绩不会反映到最佳成绩、Full Combo、评级更新以及服务器排行榜提交中。

**实现位置**：`SaveBestRankingBlockPatch.cs`

拦截目标共有两个：

- `RhythmGame.Result.ManagerResult.ComparePlayResultHighScore`
  - 拦截最佳成绩、Full Combo、评级更新与 `SavePlayData` 调用流程
- `RhythmGame.Result.ManagerResult.PostRequestPlayResult`
  - 拦截 `LyrebirdServer.PostUserScore` 服务器排行榜提交流程

当前实现会在进入游玩场景时将 `Main.BlockSaveBestRanking` 设为 `true`，并在上述两个方法的 Prefix 中返回 `false`，阻止原方法执行。

## 核心方法

### Main.cs

#### `OnInitializeMelon()`
- MelonLoader 初始化入口
- 应用 Harmony 补丁
- 注册场景检测事件
- 应用初始场景状态

#### `OnActiveSceneChanged(Scene prev, Scene next)`
- 场景切换检测回调
- 调用 `ApplyAutoPlayByScene()`

#### `IsPlaySceneName(string sceneName)`
- 游玩场景判断逻辑
- 检查是否包含 `"play"`、`"rhythm"`、`"game"`
- 为保证版本兼容性使用部分匹配（`Contains`）

#### `ApplyAutoPlayByScene(string sceneName)`
- 根据场景名称设置 `AutoPlayEnabled`
- 进入游玩场景时设置 `BlockSaveBestRanking`
- 离开场景时重置 `CurrentTimeSeconds`
- 仅在状态变化时输出日志（无变化时不记录日志）

### AutoPlayPatch.cs

#### `RG_PS_Judgement_Update_Postfix(RG_PS_Judgement __instance)`
- Postfix：在 `RG_PS_Judgement.Update()` 之后执行
- 对所有轨道执行自动演奏判定
- 异常处理：防止游玩过程中因补丁错误导致游戏崩溃

#### `EnsureCaches()`
- 初始化字段/方法缓存
- 使用延迟初始化（Lazy Initialization）模式

#### `GetLaneCount(RG_PS_Judgement instance)`
- 获取游戏的轨道（判定通道）数量
- 优先级：
  1. `noteJudgeCursor` 列表长度（最可靠）
  2. `numLanes` 字段值（范围校验：`0 < n <= 10`）
  3. 默认值 `10`（最坏情况回退值）

### SaveBestRankingBlockPatch.cs

#### `TargetMethods()`
- 仅 Hook 成绩写入和服务器提交的顶层入口方法
- 当前拦截目标：
  - `ComparePlayResultHighScore`
  - `PostRequestPlayResult`

#### `Prefix(MethodBase __originalMethod)`
- 当 `Main.BlockSaveBestRanking == true` 时阻止原方法执行
- 每个被拦截的方法仅在首次拦截时输出日志
- 通过返回 `false` 使 Harmony 跳过执行原方法

## 游戏内置的 AutoPlayJudge 方法

调用游戏自身实现的 `RG_PS_Judgement.AutoPlayJudge(float currentTime, int lane)` 方法。

**推测行为**：
```text
基于当前时间 (currentTime) 和 lane
    ↓
查找该轨道的下一个音符（使用 noteJudgeCursor）
    ↓
与音符的判定时机 (hitTiming) 进行比较
    ↓
若处于 -50ms ~ +50ms（或游戏特定范围）内
    ↓
执行自动判定（调用 JudgeAction）
    ↓
按 Perfect 判定处理
```

## 优势

1. **自动切换**：切换场景时自动开启/关闭
2. **性能**：通过缓存将反射开销降至最低
3. **稳定性**：异常处理机制防止游戏崩溃
4. **灵活性**：直接复用游戏的 `AutoPlayJudge` 方法（无需自行重写）
5. **兼容性**：基于字符串的类型查找，可适应游戏版本变化

## 注意事项

1. **场景名称**：场景名称可能随游戏版本变化
   - 不区分大小写处理
   - 通过部分匹配确保灵活性

2. **方法签名**：若不存在 `AutoPlayJudge(float, int)` 方法则无法工作
   - 不同游戏版本间可能出现兼容性问题

3. **时机精度**：由游戏自身的判定窗口决定
   - 不在模组控制范围内

4. **多线程安全性**：`CurrentTimeSeconds` 只能在主线程中访问
   - 若从其他线程访问，可能引发竞态条件（Race Condition）

## 调试技巧

### 自动演奏不生效时

1. **检查日志**：
   ```text
   [Scene] Play -> AutoPlay ON
   ```
   确认场景检测是否正常工作

2. **确认方法是否存在**：检查游戏中是否存在 `AutoPlayJudge` 方法
   - 不同游戏版本的方法名可能不同

3. **确认时间更新**：检查游戏时间（`CurrentTimeSeconds`）是否正常刷新
   - 确认 `TimeCapturePatch` 的 `TargetMethod` 是否正确

4. **轨道数量**：检查 `GetLaneCount()` 的返回值
   - 确认是否与游戏实际的轨道数量一致

## 扩展方向

### 调整自动演奏难度
- 在调用 `AutoPlayJudge` 前调整时间或判定范围
- 可实现 Great/Good/Miss 混合判定

### 选择性自动演奏
- 仅对特定轨道启用自动演奏

### 性能监控
- 在自动演奏开启时监控 FPS
- 可测量缓存命中效率

## 参考资料

- [Main.cs](../sxtg%20auto/Main.cs) - 场景检测与初始化
- [AutoPlayPatch.cs](../sxtg%20auto/AutoPlayPatch.cs) - 自动演奏实现
- [SaveBestRankingBlockPatch.cs](../sxtg%20auto/SaveBestRankingBlockPatch.cs) - 自动演奏成绩保存/排行榜拦截
