[한국어](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

> 本文是韩文 README 的翻译。链接的文档均为韩文。

# SXTG Auto

`SXTG Auto` 是用于 **Sixtar Gate: STARTRAIL** 的 MelonLoader 自动演奏模组。
检测到游玩场景后，它会对游戏的判定流程应用 Harmony 补丁，自动判定每条轨道上的音符。

## 主要功能

- 在游玩场景中自动开启自动演奏
- 以游戏当前的播放时间为基准，对每条轨道调用 `AutoPlayJudge`
- 离开游玩场景后自动关闭自动演奏
- 拦截成绩保存的入口，使自动演奏的结果不会计入最佳成绩，也不会提交到服务器排行榜

## 环境要求

- Sixtar Gate: STARTRAIL
- MelonLoader
- Visual Studio 或 MSBuild
- .NET Framework 4.7.2

## 构建

1. 将 `sxtg auto/sxtg auto.csproj` 中的 `GamePath` 改为你自己的游戏安装路径。
2. 运行仓库根目录下的 `build.bat`。
3. 构建完成后，`SxtgAuto.dll` 会被复制到游戏的 `Mods` 文件夹。

`build.bat` 和 `install.bat` 中也写有游戏路径，请根据你的环境一并确认。

## 安装

将构建好的 `SxtgAuto.dll` 放入游戏安装目录下的 `Mods` 文件夹，然后启动游戏。
使用 `build.bat` 时，会在构建后一并完成复制。

## 工作原理

1. 模组初始化时注册 Harmony 补丁。
2. 如果场景名中包含 `play`、`rhythm` 或 `game`，则开启自动演奏。
3. 游玩过程中获取当前时间，并对每条轨道调用游戏自带的自动判定方法。
4. 通过自动演奏得到的结果，会在最佳成绩比较和服务器成绩提交的入口处被拦截。

## 文档

- [自动演奏实现指南](./%EC%98%A4%ED%86%A0%20%EC%A1%B0%EC%9E%91%20%EB%AA%A8%EB%93%9C/AUTOPLAY_GUIDE.md)

## 注意事项

- 如果游戏更新导致内部类型名或方法名发生变化，补丁可能会失效。
- 本项目用于游戏模组开发及自动演奏行为的验证。
