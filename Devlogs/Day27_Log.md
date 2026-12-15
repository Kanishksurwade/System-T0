# Day 27 — Goals Screen Polish & Android Validation

> **Date:** 15 December 2026  
> **Project:** System: T-0  
> **Focus:** Goals layout, timer behaviour, popup usability, and battle background  
> **Status:** Implemented and tested successfully by the developer on Android

## Today's Result

The Goals screen received five focused improvements. The developer tested the updated app on Android and confirmed that the timer, layout, popup, and other existing interactions are working as expected.

## What Changed

| File | Improvement |
|---|---|
| `src/screens/GoalsScreen.js` | Timer, Sync Calendar, and Add Goal actions fit in one row; spacing and labels refined |
| `src/goals/GoalTimerContext.js` | Live countdown state updates every second; Start, Pause, Resume, and Reset behave correctly |
| `src/components/GoalTimerSheet.js` | Reset returns to the selected full duration; added **Change time** |
| `src/components/AddGoalSheet.js` | Centred popup with an X close button; outside tap and Android Back also close it |
| `src/components/BattleScene.js` | Battle panel reshaped and background scaled proportionally to show the landscape instead of a close-up crop |

## Quick Visual: Goals Screen

```mermaid
flowchart TD
    A[Goals Screen] --> B[Timer]
    A --> C[Sync Calendar]
    A --> D[Add Goal]
    A --> E[Today's Goal List]
    A --> F[Battle Background]
    D --> G[Centred Add Goal Popup]
    G --> H[Add or Close]
    B --> I[Start / Pause / Resume]
    I --> J[Reset or Change Time]
    F --> K[Full landscape framed in panel]
```

## Timer Behaviour

```mermaid
stateDiagram-v2
    [*] --> Ready
    Ready --> Running: Start
    Running --> Paused: Pause
    Paused --> Running: Resume
    Running --> Ready: Reset
    Paused --> Ready: Reset
    Ready --> Ready: Change time
    Running --> Finished: Countdown reaches zero
    Finished --> Ready: Reset
```

| Action | Expected behaviour |
|---|---|
| Start | Countdown updates live |
| Pause | Time freezes |
| Resume | Continues from the paused time |
| Reset | Returns to the selected full duration |
| Change time | Returns to duration and goal selection |
| Switch tabs | Timer continues running |

## Battle Background: The Fix

The original panel was too narrow for the landscape image, making the tree dominate the view. The panel now uses an approximately **2.2:1** shape, and the image is sized using its actual dimensions to preserve its proportions.

```mermaid
flowchart LR
    A[Original landscape image] --> B[Read image dimensions]
    B --> C[Calculate proportional size]
    C --> D[Centre image in panel]
    D --> E[Show the wider scene]
```

The existing background asset, rounded corners, and panel styling were retained.

## Android Validation

The developer tested the updated app on an Android device and confirmed:

- [x] Goals action buttons fit in one row.
- [x] Battle landscape displays correctly without visible stretching.
- [x] Timer counts down, pauses, resumes, and resets correctly.
- [x] Change time returns to timer setup.
- [x] Add Goal popup opens and closes correctly.
- [x] Existing goal interactions and other screens remain in good working order.

## Scope Kept Small

Only these five files were changed. **AppShell.js, Calendar, Profile, Widgets, Shop, Premium, and existing goal reward behaviour were left unchanged.** No new packages were added.

## Known Limitations

- Timer state is still in memory and resets if the app is restarted.
- There is no background completion alert; the completion vibration is handled when the app is active again.
- The current battle background is a static image. Animated GIF backgrounds remain a future enhancement.

## Day 27 Milestone

**The Goals screen polish is complete and the updated experience has been tested successfully on Android.** The live timer, cleaner controls, centred Add Goal popup, and properly framed battle landscape are now working together.

---

*System: T-0 — Development log*
