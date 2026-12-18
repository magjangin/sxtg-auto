[한국어](../오토%20조작%20모드/README.md) · [English](../오토%20조작%20모드-en/README.md) · [日本語](../오토%20조작%20모드-ja/README.md) · [简体中文](../오토%20조작%20모드-zh-CN/README.md)

> This is a translation of the Korean document.

# ScoreBlacker

A MelonLoader mod for Sixtar Gate STARTRAIL designed to analyze and manipulate the score system.

## Overview

This mod uses Harmony patches to hook the game's score calculation system, restrict score increments to small steps (`0.01` per update), and force all judgments to Perfect.

## Key Features

### 1. Score Manipulation
- **Restricted score increment**: Limits original score increments to `0.01` at a time
- **Forced judgment conversion**: Automatically converts all judgments (Great, Good, Miss, etc.) to Perfect
- **Direct score field modification**: Overwrites `JudgeScore`, the `Score` property, and related fields with manipulated values

### 2. Scene Analysis
- **Play scene analysis**: Automatically searches and prints Score-related objects when loading the `"Play"` scene
- **Type analysis**: Automatically searches score-related types, methods, and fields in `Assembly-CSharp.dll`
- **Judgment system analysis**: Detailed analysis of the `RG_PS_Judgement` type (fields, methods, judgment type enum)

### 3. Keyboard Shortcuts
- **Press ESC once**: Forces calls to `RG_PS_Pause.Show()` and `Start()`
- **Double-press ESC** (within 0.5 seconds): Forces a call to `RG_PS_Pause.Close()`
- **Key `1`**: Forces calls to `Show()` and `Start()`

## Project Structure

### Core Classes

#### `SceneDetector.cs` (Main Mod)
- MelonLoader mod entry point
- Applies and manages Harmony patches
- Handles keyboard input (ESC, `1` key)
- Handles scene load events
- Manages score manipulation settings (`ScoreMultiplier`, `AdditionalScore`, `DebugMode`)

#### `ScorePatches.cs` (Score Patches)
- `AddStarlightScore`: Hooks the Starlight score addition method
- `CalculateJudgeScore`: Hooks the judgment score calculation method
- `OnScoreUpdated`: Hooks the score update method (core logic)
  - Forces judgment to Perfect
  - Restricts score increments to `0.01`
  - Directly modifies the `JudgeScore` field
- `Score` / `JudgeScore` property getter hooks
- `AddCombo`: Hooks the combo addition method

#### `JudgePatches.cs` (Judgment Patches)
- `JudgeAction`: Hooks the judgment action method
  - Converts all judgments to Perfect in Postfix
  - Logs judgment details
- `JudgeDivergence`: Hooks the judgment divergence method
- `TryJudgeShortNote`: Hooks the short-note judgment method

#### `WidgetPatches.cs` (UI Widget Patches)
- `PlayWidget.OnGetScore`: Hooks score display in UI
- `RG_Scoreboard.InterpolateToScore`: Hooks scoreboard score interpolation
- `HighscoreMeter.OnGetScore`: Hooks highscore meter score
- Generic hooking methods:
  - `GenericIntPrefix`: Hooks methods taking 1 `int` parameter
  - `GenericFloatPrefix`: Hooks methods taking 1 `float` parameter
  - `GenericInt2Prefix`: Hooks methods taking 2 `int` parameters
  - `GenericFloat2Prefix`: Hooks methods taking 2 `float` parameters

### Analysis Utility Classes

#### `SceneAnalyzer.cs`
- Recursively searches for objects whose names contain `"Score"` in the Play scene
- Prints object hierarchy paths and component information
- Invokes other analyzers for detailed inspection

#### `JudgementAnalyzer.cs`
- Detailed analysis of the `RG_PS_Judgement` type:
  - Prints all fields
  - Detailed analysis of score-related methods
  - Detailed analysis of judgment-related methods
  - `JudgeCounter` type analysis
  - Judgment type enum analysis (Perfect, Great, Good, etc.)

#### `ScoreTypeAnalyzer.cs`
- Searches all types whose names contain `"Score"`
- Searches score-management types (`Manager`, `Judgement`, etc.)
- Prints methods, fields, and properties of matched types

#### `PauseButtonsAnalyzer.cs`
- Analyzes the `RhythmGame.Play.PauseButtons` type
- Searches and analyzes Pause UI-related types

## How It Works

### 1. Initialization
1. Applies Harmony patches in `SceneDetector.OnInitializeMelon()`
2. Automatically discovers and hooks score-related methods in `ApplyScorePatches()`
3. Searches generic score methods (`ApplyGenericScorePatches`)

### 2. Score Manipulation Logic
1. **OnScoreUpdated Prefix**:
   - Sets all non-Perfect judgments in `JudgeCounter`'s `judgeCount` array to `0`
   - Adds all counts into the Perfect index (`0`)
   - Reads the original score from the `JudgeScore` field
   - If the original score increased by `0.1` or more, increments `LastManipulatedScore` by `0.01`
   - Replaces parameter `__0` with the manipulated value
   - Directly modifies the `JudgeScore` field

2. **OnScoreUpdated Postfix**:
   - Checks whether `JudgeScore` was reverted to the original value
   - Re-applies the manipulated value
   - Modifies other Score-related fields as well

3. **Property Getter Hooks**:
   - Returns the manipulated value when reading `Score` / `JudgeScore` properties

### 3. Forced Judgment Conversion
- In `JudgeAction` Postfix and `OnScoreUpdated` Prefix:
  - Reads `JudgeCounter`'s `judgeCount` array
  - Sets all values at index `1` and above (non-Perfect judgments) to `0`
  - Adds all counts to index `0` (Perfect)

### 4. Generic Method Hooking
- Scans all types in `Assembly-CSharp.dll`
- Automatically hooks methods whose name contains `"Score"` or whose parameter name contains `"score"`
- Selects the appropriate generic hook based on parameter types (`int`/`float`)

## Configuration

### `SceneDetector` Static Fields
- `ScoreMultiplier` (`float`): Score multiplier (default: `1.0f`)
- `AdditionalScore` (`float`): Additional score (default: `0.0f`)
- `DebugMode` (`bool`): Whether debug mode is enabled (default: `false`)
- `LastManipulatedScore` (`float`): Tracks the manipulated score (increments by `0.01`)

## Build

### Requirements
- Visual Studio 2022 (MSBuild)
- .NET Framework 4.7.2
- MelonLoader (must be installed in the game folder)
- Harmony (bundled with MelonLoader)

### Build Commands
1. **Normal build**: Run `build.bat`
2. **Clean build**: Run `clean_build.bat`

Build output: `scoreblacker\bin\Debug\scoreblacker.dll`

### Installation
1. Copy the built `scoreblacker.dll` into the game's `Mods` folder
2. MelonLoader loads it automatically when the game starts

## Hooked Methods

### `RG_PS_Judgement` Class
- `AddStarlightScore(float)`
- `CalculateJudgeScore(float)` (private)
- `OnScoreUpdated(int)` (private)
- `AddCombo(int)` (private)
- `JudgeAction()`
- `JudgeDivergence()`
- `TryJudgeShortNote()`
- `Score` property getter
- `JudgeScore` property getter

### UI Widget Classes
- `PlayWidget.OnGetScore(int)`
- `PlayWidget.OnGetScore(int, int)`
- `RG_Scoreboard.InterpolateToScore(int)`
- `HighscoreMeter.OnGetScore(int)`

### Generic Hooking
- Automatically scans and hooks all score-related methods in `Assembly-CSharp.dll`

## Logging

### Debug Mode (`DebugMode = true`)
- Logs every hooked method call
- Score change details
- Judgment details
- Field modification history

### Quiet Mode (`DebugMode = false`, default)
- Logs only essential actions
- Minimal logging to avoid log spam

## Local Mode

Local Mode is a mode for playing and testing the game in a local environment without online features.

### Features
- **Judgment automation**: Automatically judges all notes as Perfect
- **Score stabilization**: Limits score increments to `0.01` for consistent results
- **AutoPlay**: Fully automated play through the auto-judgment system
- **Automatic scene detection**: Automatically activates features in the Play scene
- **Result blocking**: Blocks result-saving entry points so AutoPlay results do not affect best scores or server leaderboards

### How It Works
1. Automatically enables AutoPlay when the game loads into the Play scene
2. Captures the current game time every frame
3. Automatically judges notes in each lane at exact timing
4. Forces all judgments to Perfect
5. Blocks `ComparePlayResultHighScore` and `PostRequestPlayResult` in the result scene to prevent best-score/leaderboard updates
6. Automatically disables when leaving the game scene

### Use Cases
1. Custom chart development and verification
2. Game system analysis
3. Mod feature testing
4. Creating AutoPlay videos and demos

## Extended Documentation

### Detailed AutoPlay Guide
- [AUTOPLAY_GUIDE.md](./AUTOPLAY_GUIDE.md) - How the AutoPlay system works, implementation details, and debugging tips
  - Scene detection mechanism
  - Time capture and synchronization
  - Field caching and performance optimization
  - Using the game's `AutoPlayJudge` method
  - Blocking AutoPlay result saving / leaderboard submission
  - Debugging and extensibility

## Notes & Caveats

1. **Game version compatibility**: Type structures in `Assembly-CSharp.dll` may change across game updates
2. **Online features**: Currently, AutoPlay results are blocked at the result scene's save/leaderboard submission entry points
3. **Debug mode**: Enabling it outputs large volumes of logs, which can affect performance

## License

This project was created for educational and research purposes.
