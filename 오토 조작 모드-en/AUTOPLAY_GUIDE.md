[한국어](../오토%20조작%20모드/AUTOPLAY_GUIDE.md) · [English](../오토%20조작%20모드-en/AUTOPLAY_GUIDE.md) · [日本語](../오토%20조작%20모드-ja/AUTOPLAY_GUIDE.md) · [简体中文](../오토%20조작%20모드-zh-CN/AUTOPLAY_GUIDE.md)

> This is a translation of the Korean document.

# AutoPlay System Guide

## Overview

AutoPlay is a feature that automatically plays rhythm game charts in Sixtar Gate STARTRAIL. Using Harmony patches, it hooks the game's judgment system and automatically judges notes according to the current playback time.

## How It Works

### 1. Scene Detection

```text
MusicSelect scene → contains "play"/"rhythm"/"game" → AutoPlayEnabled = true
     ↓
  Play scene ← AutoPlay automatically enabled
     ↓
SelectMusic scene → AutoPlayEnabled = false (automatically disabled)
```

**Implementation location**: `Main.cs`
- `OnActiveSceneChanged()`: Detects scene changes
- `IsPlaySceneName()`: Determines whether the scene is a play scene (handles multiple variants)
  - Contains `"play"`
  - Contains `"rhythm"`
  - Contains `"game"`

### 2. Time Capture

Captures the game's current playback time for use by AutoPlay.

**Implementation location**: `AutoPlayPatch.cs` - `TimeCapturePatch` nested class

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
        Main.CurrentTimeSeconds = __0;  // Store current time
    }
}
```

**Characteristics**:
- Captures time in the Prefix of `ManagerPlay.CheckGameFinished(float currentTime)`
- Updates the current time on every game update frame
- Stored in `Main.CurrentTimeSeconds` and referenced by AutoPlay

### 3. AutoPlay Judgment Logic

**Implementation location**: `AutoPlayPatch.cs` - `RG_PS_Judgement_Update_Postfix()`

```text
Game update frame
    ↓
RG_PS_Judgement.Update() called
    ↓
Postfix executes
    ↓
AutoPlayEnabled == true?
    ↓ (Yes)
Iterate over all lanes (0 ~ numLanes-1)
    ↓
Call AutoPlayJudge(currentTime, lane) on each lane
    ↓
Perform automatic judgment
```

### 4. Field Caching

Resolves methods and fields via reflection only on the first run, then reuses them from cache.

**Cached members**:
```csharp
private static Action<RG_PS_Judgement, float, int> _autoPlayJudge;
private static FieldInfo _noteJudgeCursorField;
private static FieldInfo _numLanesField;
```

**Caching method**:
```csharp
private static void EnsureCaches()
{
    // 1. Create delegate for AutoPlayJudge method
    if (_autoPlayJudge == null)
    {
        var m = AccessTools.Method(typeof(RG_PS_Judgement), 
            "AutoPlayJudge", 
            new[] { typeof(float), typeof(int) });
        if (m != null)
            _autoPlayJudge = AccessTools.MethodDelegate<Action<RG_PS_Judgement, float, int>>(m);
    }

    // 2. Cache FieldInfo references
    if (_noteJudgeCursorField == null)
        _noteJudgeCursorField = AccessTools.Field(typeof(RG_PS_Judgement), "noteJudgeCursor");
    if (_numLanesField == null)
        _numLanesField = AccessTools.Field(typeof(RG_PS_Judgement), "numLanes");
}
```

**Performance optimization**:
- Cache miss: Performs reflection only once (at startup)
- Cache hit: O(1) lookup every frame
- Eliminates reflection overhead to maintain 60 FPS

### 5. Blocking AutoPlay Results

Blocks only the result-saving entry points in the result scene so that plays performed with AutoPlay are not reflected in best scores, Full Combo status, rank updates, or server leaderboard submissions.

**Implementation location**: `SaveBestRankingBlockPatch.cs`

There are two blocked targets:

- `RhythmGame.Result.ManagerResult.ComparePlayResultHighScore`
  - Blocks the call flow for best score, Full Combo, rank updates, and `SavePlayData`
- `RhythmGame.Result.ManagerResult.PostRequestPlayResult`
  - Blocks the `LyrebirdServer.PostUserScore` server leaderboard submission flow

The current implementation sets `Main.BlockSaveBestRanking` to `true` upon entering a play scene, and returns `false` from the Prefix of the two methods above to prevent the original methods from running.

## Key Methods

### Main.cs

#### `OnInitializeMelon()`
- MelonLoader initialization entry point
- Applies Harmony patches
- Registers scene detection events
- Applies initial scene state

#### `OnActiveSceneChanged(Scene prev, Scene next)`
- Scene change detection callback
- Calls `ApplyAutoPlayByScene()`

#### `IsPlaySceneName(string sceneName)`
- Play scene detection logic
- Checks whether the name contains `"play"`, `"rhythm"`, or `"game"`
- Uses substring matching (`Contains`) for version compatibility

#### `ApplyAutoPlayByScene(string sceneName)`
- Sets `AutoPlayEnabled` based on scene name
- Sets `BlockSaveBestRanking` when entering a play scene
- Resets `CurrentTimeSeconds` when leaving the scene
- Logs only state changes (omits logs when unchanged)

### AutoPlayPatch.cs

#### `RG_PS_Judgement_Update_Postfix(RG_PS_Judgement __instance)`
- Postfix: Executes after `RG_PS_Judgement.Update()`
- Performs AutoPlay judgment for all lanes
- Exception handling: Prevents crashes caused by patch errors during gameplay

#### `EnsureCaches()`
- Initializes field/method caches
- Uses the Lazy Initialization pattern

#### `GetLaneCount(RG_PS_Judgement instance)`
- Determines the number of lanes (judgment channels) in the game
- Priority order:
  1. `noteJudgeCursor` list length (most reliable)
  2. `numLanes` field value (range check: `0 < n <= 10`)
  3. Default value `10` (worst-case fallback)

### SaveBestRankingBlockPatch.cs

#### `TargetMethods()`
- Hooks only the top-level entry points for result saving and server submission
- Currently blocked targets:
  - `ComparePlayResultHighScore`
  - `PostRequestPlayResult`

#### `Prefix(MethodBase __originalMethod)`
- Blocks original method execution when `Main.BlockSaveBestRanking == true`
- Logs each blocked method once on first block
- Returns `false` so Harmony skips executing the original method

## The Game's AutoPlayJudge Method

Calls the game's built-in `RG_PS_Judgement.AutoPlayJudge(float currentTime, int lane)` method.

**Inferred behavior**:
```text
Based on current time (currentTime) and lane
    ↓
Find the next note in that lane (using noteJudgeCursor)
    ↓
Compare with the note's judgment timing (hitTiming)
    ↓
If within -50ms ~ +50ms (or game-specific window)
    ↓
Perform automatic judgment (call JudgeAction)
    ↓
Process as a Perfect judgment
```

## Advantages

1. **Automatic toggling**: Automatically turns ON/OFF on scene changes
2. **Performance**: Minimizes reflection overhead through caching
3. **Stability**: Exception handling prevents game crashes
4. **Flexibility**: Reuses the game's `AutoPlayJudge` method (no manual reimplementation needed)
5. **Compatibility**: String-based type lookup resilient to game version changes

## Notes & Caveats

1. **Scene names**: Scene names may change across game versions
   - Handled case-insensitively
   - Uses substring matching for flexibility

2. **Method signature**: Will not work if `AutoPlayJudge(float, int)` is missing
   - May cause compatibility issues across game versions

3. **Timing accuracy**: Determined by the game's own judgment window
   - Outside the mod's control

4. **Multithread safety**: `CurrentTimeSeconds` must only be accessed on the main thread
   - Accessing from another thread can cause a race condition

## Debugging Tips

### When AutoPlay Does Not Work

1. **Check the logs**:
   ```text
   [Scene] Play -> AutoPlay ON
   ```
   Verify that scene detection works properly

2. **Verify method existence**: Confirm that the game has the `AutoPlayJudge` method
   - The method name may differ depending on game version

3. **Check timing**: Confirm that `CurrentTimeSeconds` updates properly
   - Verify that `TimeCapturePatch`'s `TargetMethod` is correct

4. **Lane count**: Check the return value of `GetLaneCount()`
   - Confirm that it matches the game's actual lane count

## Extensibility

### Adjusting AutoPlay Accuracy/Difficulty
- Adjust the time or judgment window before calling `AutoPlayJudge`
- Possible to implement a mix of Great/Good/Miss judgments

### Selective AutoPlay
- Enable AutoPlay only for specific lanes

### Performance Monitoring
- Monitor FPS while AutoPlay is active
- Measure cache hit efficiency

## References

- [Main.cs](../sxtg%20auto/Main.cs) - Scene detection and initialization
- [AutoPlayPatch.cs](../sxtg%20auto/AutoPlayPatch.cs) - AutoPlay implementation
- [SaveBestRankingBlockPatch.cs](../sxtg%20auto/SaveBestRankingBlockPatch.cs) - Blocking AutoPlay result saving and leaderboard submission
