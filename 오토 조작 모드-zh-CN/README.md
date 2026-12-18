[한국어](../오토%20조작%20모드/README.md) · [English](../오토%20조작%20모드-en/README.md) · [日本語](../오토%20조작%20모드-ja/README.md) · [简体中文](../오토%20조작%20모드-zh-CN/README.md)

> 本文档为韩语原版的翻译。

# ScoreBlacker

用于 Sixtar Gate STARTRAIL 游戏的 MelonLoader 模组，是分析和修改分数系统的工具。

## 概述

本模组使用 Harmony 补丁 Hook 游戏的分数计算系统，将分数增量限制为受控步长（每次 `0.01`），并将所有判定强制修改为 Perfect。

## 主要功能

### 1. 分数修改
- **限制分数增长**：将原始分数增量限制为每次仅增加 `0.01`
- **强制修改判定**：将所有判定（Great、Good、Miss 等）自动改为 Perfect
- **直接修改分数字段**：用修改后的值覆盖 `JudgeScore`、`Score` 属性及相关字段

### 2. 场景分析
- **游玩场景分析**：加载 `"Play"` 场景时自动搜索并输出包含 Score 的对象
- **类型分析**：在 `Assembly-CSharp.dll` 中自动搜索分数相关类型、方法和字段
- **判定系统分析**：对 `RG_PS_Judgement` 类型进行详细分析（字段、方法、判定类型枚举）

### 3. 键盘快捷键
- **按一次 ESC**：强制调用 `RG_PS_Pause.Show()` 与 `Start()` 方法
- **双击 ESC**（0.5 秒内）：强制调用 `RG_PS_Pause.Close()` 方法
- **数字键 `1`**：强制调用 `Show()` 与 `Start()` 方法

## 项目结构

### 核心类

#### `SceneDetector.cs`（主模组）
- MelonLoader 模组入口点
- 应用与管理 Harmony 补丁
- 处理键盘输入（ESC、`1` 键）
- 处理场景加载事件
- 管理分数修改设置（`ScoreMultiplier`、`AdditionalScore`、`DebugMode`）

#### `ScorePatches.cs`（分数补丁）
- `AddStarlightScore`：Hook 星光分数增加方法
- `CalculateJudgeScore`：Hook 判定分数计算方法
- `OnScoreUpdated`：Hook 分数更新方法（核心逻辑）
  - 将判定强制改为 Perfect
  - 将分数限制为每次仅增加 `0.01`
  - 直接修改 `JudgeScore` 字段
- Hook `Score` / `JudgeScore` 属性 getter
- `AddCombo`：Hook 连击增加方法

#### `JudgePatches.cs`（判定补丁）
- `JudgeAction`：Hook 判定动作方法
  - 在 Postfix 中将所有判定改为 Perfect
  - 记录判定信息日志
- `JudgeDivergence`：Hook 判定分支方法
- `TryJudgeShortNote`：Hook 短音符判定方法

#### `WidgetPatches.cs`（UI 组件补丁）
- `PlayWidget.OnGetScore`：在 UI 显示分数时进行 Hook
- `RG_Scoreboard.InterpolateToScore`：Hook 记分板分数插值
- `HighscoreMeter.OnGetScore`：Hook 最高分仪表盘分数
- 通用 Hook 方法：
  - `GenericIntPrefix`：Hook 接收 1 个 `int` 参数的方法
  - `GenericFloatPrefix`：Hook 接收 1 个 `float` 参数的方法
  - `GenericInt2Prefix`：Hook 接收 2 个 `int` 参数的方法
  - `GenericFloat2Prefix`：Hook 接收 2 个 `float` 参数的方法

### 分析工具类

#### `SceneAnalyzer.cs`
- 在游玩场景中递归搜索名称包含 `"Score"` 的对象
- 输出对象路径和组件信息
- 调用其他分析器执行详细分析

#### `JudgementAnalyzer.cs`
- 详细分析 `RG_PS_Judgement` 类型：
  - 输出所有字段
  - 详细分析分数相关方法
  - 详细分析判定相关方法
  - 分析 `JudgeCounter` 类型
  - 分析判定类型枚举（Perfect、Great、Good 等）

#### `ScoreTypeAnalyzer.cs`
- 搜索名称包含 `"Score"` 的所有类型
- 搜索分数管理相关类型（`Manager`、`Judgement` 等）
- 输出类型的方法、字段与属性

#### `PauseButtonsAnalyzer.cs`
- 分析 `RhythmGame.Play.PauseButtons` 类型
- 搜索并分析暂停 UI 相关类型

## 工作原理

### 1. 初始化过程
1. 在 `SceneDetector.OnInitializeMelon()` 中应用 Harmony 补丁
2. 在 `ApplyScorePatches()` 中自动搜索并 Hook 分数相关方法
3. 搜索通用分数方法（`ApplyGenericScorePatches`）

### 2. 分数修改逻辑
1. **OnScoreUpdated Prefix**：
   - 将 `JudgeCounter` 的 `judgeCount` 数组中所有非 Perfect 判定设为 `0`
   - 将所有判定计数累加到 Perfect 索引（`0`）
   - 从 `JudgeScore` 字段读取原始分数
   - 若原始分数增加了 `0.1` 或以上，则将 `LastManipulatedScore` 增加 `0.01`
   - 将参数 `__0` 替换为修改后的值
   - 直接修改 `JudgeScore` 字段

2. **OnScoreUpdated Postfix**：
   - 检查 `JudgeScore` 字段是否被还原为原始值
   - 重新将其修改为修改后的值
   - 一并修改其他与 Score 相关的字段

3. **属性 Getter Hook**：
   - 读取 `Score` / `JudgeScore` 属性时返回修改后的值

### 3. 强制修改判定
- 在 `JudgeAction` Postfix 和 `OnScoreUpdated` Prefix 中：
  - 读取 `JudgeCounter` 的 `judgeCount` 数组
  - 将索引 `1` 及以上（非 Perfect 判定）的值全部设为 `0`
  - 将所有判定计数累加到索引 `0`（Perfect）

### 4. 通用方法 Hook
- 扫描 `Assembly-CSharp.dll` 中的所有类型
- 自动 Hook 方法名包含 `"Score"` 或参数名包含 `"score"` 的方法
- 根据参数类型（`int`/`float`）选择对应的通用 Hook 方法

## 配置

### `SceneDetector` 静态字段
- `ScoreMultiplier` (`float`)：分数倍率（默认值：`1.0f`）
- `AdditionalScore` (`float`)：附加分数（默认值：`0.0f`）
- `DebugMode` (`bool`)：是否启用调试模式（默认值：`false`）
- `LastManipulatedScore` (`float`)：追踪修改后的分数（每次增加 `0.01`）

## 构建

### 环境要求
- Visual Studio 2022 (MSBuild)
- .NET Framework 4.7.2
- MelonLoader（需安装于游戏安装目录）
- Harmony（随 MelonLoader 附带）

### 构建方法
1. **常规构建**：运行 `build.bat`
2. **清理构建**：运行 `clean_build.bat`

构建输出：`scoreblacker\bin\Debug\scoreblacker.dll`

### 安装
1. 将构建生成的 `scoreblacker.dll` 复制到游戏的 `Mods` 文件夹
2. 启动游戏时 MelonLoader 会自动加载

## 已 Hook 方法列表

### `RG_PS_Judgement` 类
- `AddStarlightScore(float)`
- `CalculateJudgeScore(float)` (private)
- `OnScoreUpdated(int)` (private)
- `AddCombo(int)` (private)
- `JudgeAction()`
- `JudgeDivergence()`
- `TryJudgeShortNote()`
- `Score` 属性 getter
- `JudgeScore` 属性 getter

### UI 组件类
- `PlayWidget.OnGetScore(int)`
- `PlayWidget.OnGetScore(int, int)`
- `RG_Scoreboard.InterpolateToScore(int)`
- `HighscoreMeter.OnGetScore(int)`

### 通用 Hook
- 自动扫描并 Hook `Assembly-CSharp.dll` 内所有与分数相关的方法

## 日志记录

### 调试模式 (`DebugMode = true`)
- 所有已 Hook 方法的调用日志
- 分数变更明细
- 判定信息
- 字段修改明细

### 安静模式 (`DebugMode = false`，默认)
- 仅输出核心行为日志
- 最小化日志以防止刷屏

## 本地模式

本地模式用于在没有联网功能的本地环境中游玩并测试游戏。

### 特点
- **判定自动化**：将所有音符自动判定为 Perfect
- **分数稳定化**：将分数增量限制为每次 `0.01`，提供一致的结果
- **自动演奏**：通过自动判定系统实现完全自动游玩
- **场景自动检测**：在 Play 场景中自动启用功能
- **结果拦截**：拦截成绩保存入口，使自动演奏结果不会计入最佳成绩与服务器排行榜

### 工作方式
1. 游戏加载进入 Play 场景时自动开启自动演奏
2. 每帧捕获当前游戏时间
3. 按精准时机对各轨道音符进行自动判定
4. 将所有判定强制转换为 Perfect
5. 在结算场景拦截 `ComparePlayResultHighScore`、`PostRequestPlayResult`，防止更新最佳成绩/排行榜
6. 离开游玩场景后自动关闭

### 应用场景
1. 自制谱面开发与验证
2. 游戏系统分析
3. 模组功能测试
4. 制作自动演奏视频与演示

## 扩展文档

### 自动演奏详细指南
- [AUTOPLAY_GUIDE.md](./AUTOPLAY_GUIDE.md) - 自动演奏系统的工作原理、实现方式与调试技巧
  - 场景检测机制
  - 时间捕获与同步
  - 字段缓存与性能优化
  - 使用游戏内置的 `AutoPlayJudge` 方法
  - 拦截自动演奏成绩保存/排行榜提交
  - 调试与可扩展性

## 注意事项

1. **游戏版本兼容性**：游戏更新后 `Assembly-CSharp.dll` 的类型结构可能会发生变化
2. **在线功能**：目前会在结算场景的保存/排行榜提交入口拦截自动演奏结果
3. **调试模式**：开启后会输出大量日志，可能影响性能

## 许可证

本项目仅用于教育与研究目的。
