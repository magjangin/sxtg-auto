[한국어](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

> This is a translation of the Korean README. Linked documents are written in Korean.

# SXTG Auto

`SXTG Auto` is a MelonLoader autoplay mod for **Sixtar Gate: STARTRAIL**.
When it detects a play scene, it applies Harmony patches to the game's judgment flow and judges the notes in each lane automatically.

## Features

- Enables autoplay automatically in play scenes
- Calls `AutoPlayJudge` for each lane based on the game's current playback time
- Disables autoplay automatically when you leave the play scene
- Blocks the result-saving entry points so that autoplay results are not counted toward your best score or submitted to the server leaderboard

## Requirements

- Sixtar Gate: STARTRAIL
- MelonLoader
- Visual Studio or MSBuild
- .NET Framework 4.7.2

## Build

1. Edit `GamePath` in `sxtg auto/sxtg auto.csproj` to match your game installation path.
2. Run `build.bat` in the repository root.
3. When the build finishes, `SxtgAuto.dll` is copied to the game's `Mods` folder.

`build.bat` and `install.bat` also contain the game path, so check them against your environment as well.

## Installation

Put the built `SxtgAuto.dll` into the `Mods` folder inside the game installation folder, then launch the game.
If you use `build.bat`, it builds and copies the file in one step.

## How it works

1. When the mod initializes, it registers its Harmony patches.
2. If the scene name contains `play`, `rhythm`, or `game`, autoplay is enabled.
3. During play, it captures the current time and calls the game's own auto-judgment method for each lane.
4. Results played with autoplay are blocked at the best-score comparison and server result submission entry points.

## Documentation

- [Autoplay implementation guide](./%EC%98%A4%ED%86%A0%20%EC%A1%B0%EC%9E%91%20%EB%AA%A8%EB%93%9C/AUTOPLAY_GUIDE.md)

## Notes

- If a game update renames internal types or methods, the patches may stop working.
- This project was written for game mod development and for verifying autoplay behavior.
