# System: T-0 — Project Handoff

> **Updated:** Day 23 · 28 November 2026  
> **Purpose:** Primary context for a fresh Claude conversation. Read this first. Do not re-scan all history unless a specific detail is needed.

## 1. Quick Start

- **Project:** System: T-0, an RPG-inspired gamified productivity app.
- **Local app:** `K:\System T0\system-t-zero`
- **GitHub documentation:** https://github.com/Kanishksurwade/System-T0
- **Important:** GitHub contains documentation and Devlogs. The current app source is maintained locally and is not in this repository.
- **Developer:** Beginner using Windows, Cursor, Expo Go and Android devices. The owner manually pastes complete code files into Cursor.
- **Platform priority:** Android / Google Play first; iOS later.
- **Communication:** Simple English, short structured replies, one feature at a time. Save Claude tokens. Ask only for the exact files needed.
- **Never claim code is device-tested unless the owner confirms it. A syntax check is not device testing.**
- **Next feature:** Shop screen. Goals screen comes after Shop.
- **Do not modify working Profile, Calendar or Widget designs unless explicitly requested.**

Before coding, verify the actual local tree and dependencies:
```powershell
cd "K:\System T0\system-t-zero"
Get-ChildItem -Recurse -File src,assets | Select-Object -ExpandProperty FullName
Get-Content package.json
```

## 2. Product Vision and Current Status

System: T-0 turns daily planning into a light RPG experience: tasks, streaks, levels, character customisation and future rewards. Visual identity: polished lavender/purple, minimal, friendly, game-like, with Apple-like simplicity.

**Owner-confirmed working screens at end of Day 23:**
1. Profile
2. Calendar
3. Widgets (in-app Widget Store and previews)

**Still to build:** Shop first, then Goals. After the core screens: dark mode, Settings polish and broader visual refinements.

This is an active prototype, not a release-ready app.

## 3. Architecture and Source of Truth

The task list is the single source of truth. Do not create separate task or streak counters for individual screens.

```mermaid
flowchart TD
  A[App Entry: src/app/index.tsx] --> B[ProgressProvider]
  B --> C[GoalsProvider]
  C --> D[ProgressSync]
  C --> E[AppShell: Custom Tab Navigation]
  E --> F[Profile Screen]
  E --> G[Calendar Screen]
  E --> H[Widgets Screen]
  E --> I[Goals: To Build]
  E --> J[Shop: To Build]
  G -->|Add, complete, undo, delete tasks| C
  C -->|Task list| D
  D -->|Derived progress| B
  B -->|Level, streak, stats| F
  B -->|Streak and mood| H
  C -->|Today's tasks| H
```

### Core data

| Data | Shape / responsibility | Storage |
|---|---|---|
| Task | `{ id, title, dateKey: 'YYYY-MM-DD', done, createdAt }` | `systemt0.tasks.v1` |
| Progress | `{ level, successfulDays, streak, lastSuccessDate, coins, goalsCompleted }` | `systemt0.progress.v1` |

`useGoals()` exposes `tasks, ready, addTask, addTasks, toggleTask, removeTask, clearTasksForDate`.  
`useProgress()` exposes `progress, setProgress, ready`.

### Progress rules currently implemented

- A successful day has at least one task and **all tasks for that day are completed**.
- `ProgressSync` derives progress from task data and updates when tasks/date change; it also checks the date periodically.
- Level never decreases. Current maximum is Level 5; thresholds are 1, 2, 4, 8 and 16 successful days.
- A past day's cleared/deleted tasks can remove that day from streak history; level remains at its highest achieved value.
- `visibleStreak` shows the streak only when the last successful day is today or yesterday.
- Mood logic: Happy = at least one task today and all done; Sleepy = no tasks today, yesterday had unfinished tasks, or it is 8 PM or later with unfinished tasks; otherwise Neutral.
- `coins` exists in progress data but is not earned yet. Do not invent a reward economy.

**Important tests still outstanding:** app restart persistence, undo/clear effects, date rollover, and all real mood transitions.

## 4. Current File Map

The following is based on the owner-provided project tree and uploaded files. Recheck the local tree before editing; some paths or details may have changed.

| Path | Role / status |
|---|---|
| `src/app/index.tsx` | Root providers; mounts ProgressSync and AppShell. Updated Day 22–23. |
| `src/screens/AppShell.js` | Custom tab navigation, not Expo Router tabs. |
| `src/screens/ProfileScreen.js` | Character carousel, customisation, stats and profile UI. |
| `src/screens/CalendarScreen.js` | Monthly calendar and dated task management. |
| `src/screens/WidgetsScreen.js` | Widget Store and all four previews; main Day 22–23 UI file. |
| `src/screens/PlaceholderScreen.js` | Placeholder screen(s), likely used for Goals and Shop. Inspect before implementing. |
| `src/screens/SettingsScreen.js` | Settings screen opened from Profile. |
| `src/goals/GoalsContext.js` | Persistent task store. Keep this as the only task source. |
| `src/progress/progress.js` | Pure progress, level, streak and mood helpers. |
| `src/progress/ProgressContext.js` | Progress state and AsyncStorage persistence. |
| `src/progress/ProgressSync.js` | New Day 22–23 component deriving progress from tasks. |
| `src/theme.js` | Shared `colors` and `spacing` theme values. |
| `src/components/BottomTabBar.js` | Floating bottom tab bar; Android opacity/overlap needs review. |
| `src/components/GlassCard.js` | Glass card; props include children, style, contentStyle, radius, tone, tint, intensity. |
| `assets/mascot/streak_happy.png` | Happy voxel companion. |
| `assets/mascot/streak_neutral.png` | Neutral voxel companion. |
| `assets/mascot/streak_sleepy.png` | Sleepy voxel companion. |

Other Profile-related components previously seen: AvatarCarousel, CustomizeMenu, Header, LayeredCharacter, NameCard, PartPickerModal, PremiumPopup, QuickLinks, StatsRow, VitalsCard and WeekStrip. Verify exact paths and exports.

## 5. Widget Store: Approved Design and Behaviour

**Important:** These are currently previews inside the app. Real Android Home Screen widgets have not been built and require separate native/development-build work.

| Widget | Approved design | Data / limitation |
|---|---|---|
| Focus Quest | Dark-to-light purple gradient; goal in white capsule; large timer; translucent Start pill; SAMPLE label | Sample only. Timer is not implemented and settings are not saved. |
| Streak Guardian | Purple gradient; fire + streak count; voxel mascot; weekly MON–SUN status panel | Uses real task/progress data and task-driven mood. |
| Progress Report | Indigo-purple gradient, white metrics and progress bars | Real today/week task counts. |
| Daily Quests | Light lavender-white card, purple header, green completed tick and strikethrough | Real tasks for today; unfinished tasks first. Kept light intentionally; reconsider colour only after user feedback. |
| Lock Screen | Card marked LATER | Not implemented. |

### Streak Guardian details

- Three assets: `assets/mascot/streak_{happy,neutral,sleepy}.png`; same transparent canvas, 512×605.
- Small layout: mascot height about 50% of widget width; right gap 8%; flame 17%; number 20.5%; caption “day streak” centred below the fire/number group.
- Medium layout: mascot height about 37% of widget width; right gap 10%; top 0.
- These positions were tuned through multiple Android screenshot rounds. **Do not casually change the mascot, animation or layout.**
- Floating animation differs by mood and was specifically approved by the owner.
- Three-mood preview selector is temporary and lets the owner inspect Happy, Neutral and Sleepy. It does not change task data. Remove only when the owner explicitly approves removal.

### Small / Medium swipe navigation

A horizontal swipe interaction was added to the Widget Store size preview:
- Swipe left from Small to Medium; swipe right from Medium to Small.
- Small/Medium selector pill animates with the cards.
- Tap buttons still work.
- Vertical scrolling must continue to work and must not switch size.
- Swiping on the bottom navigation must do nothing; bottom tabs remain tap-only.
- Child controls such as Customize preview and mood buttons must remain tappable.
- The implementation uses React Native `Animated` and `PanResponder`; no new package was reported.

**Status: supplied by Claude and syntax-checked, but the owner has not yet confirmed device testing of swipe behaviour.** Test both directions, vertical scrolling, taps on buttons/controls, and bottom tabs before calling it complete.

## 6. Dependencies / Stack

Versions previously provided from `package.json`:
- Expo `~58.0.23`
- React Native `0.88.1`
- expo-blur `~58.0.5`
- expo-linear-gradient `~58.0.3`
- react-native-reanimated `4.7.1`
- react-native-safe-area-context `~5.11.1`

Also imported/used: AsyncStorage and @expo/vector-icons. Exact versions and current package list must be checked in the local `package.json`. No new package was reported for Day 22–23. Widget swipe uses built-in React Native Animated/PanResponder, not Reanimated.

## 7. Development Workflow and Rules

1. Inspect the current file and relevant dependencies before changing code.
2. Ask the owner about product behaviour/design where decisions are not already recorded.
3. Make the smallest safe change. Preserve working features.
4. Avoid new packages unless essential; explain why before adding one.
5. Provide complete replacement file(s) with exact paths. Owner manually pastes into Cursor.
6. Give simple run instructions. Owner tests on Android and sends screenshots/errors.
7. Record tested vs untested honestly.
8. Use local date keys; do not use UTC `toISOString()` for calendar-day logic.
9. Do not fake tasks, XP, streaks, timers or rewards. Clearly label sample-only previews.
10. Never build a second task store. Goals, Profile and Widgets must reuse GoalsContext.
11. Keep responses short and token-efficient. Do not re-read every Devlog; this file is the primary context.

## 8. Known Issues and Remaining Verification

| Item | Current status |
|---|---|
| Bottom tab bar on Android | Too transparent and can overlap content. Owner wants about 90% opacity. Inspect `BottomTabBar.js` before changing. |
| Floating gear button | Appears over Widgets; source not yet identified. Inspect AppShell/Profile/settings overlay before changing. |
| Profile on narrow Android phones | Earlier reports: name/title clipping and streak/stat cards wrapping awkwardly. Re-test before fixing. |
| Android back button and popups | Not fully tested. |
| Android blur/shadows | May differ from iOS; use Android-specific elevation only if needed. |
| Small/Medium swipe | Implemented and syntax-checked; device verification pending. |
| Progress persistence | Restart/undo/clear/midnight tests pending. |
| Temporary mood preview | Keep for now; remove only after owner approval. |
| Focus Quest timer | Not built; preview only. |
| Native Home Screen widgets | Not built. |
| Xiaomi tablet layout | Two-column widget layout needs confirmation. |
| Character asset Day 14 work | Check current assets and in-app result if character customisation work resumes. |

## 9. Next Priorities (Owner's Order)

1. **Shop screen:** first new screen. Ask the owner what the Shop should sell and how it should work. Existing `progress.coins`, `src/config/premium.js` and `PremiumPopup` are not proof of a finished economy or purchase system. Inspect `PlaceholderScreen.js`, `AppShell.js`, relevant components and theme first.
2. **Goals screen:** second. Reuse GoalsContext; do not create another task store.
3. Finish the Android bottom bar and remaining Android layout fixes at the appropriate time.
4. Dark mode.
5. Settings polish.
6. Final visual refinements and release preparation.
7. Later: Focus Quest timer, native Home Screen widgets and Play Store preparation.

Do not start dark mode or broad redesign before the owner wants it. The owner plans to complete Shop and Goals first, then do a deliberate design/settings pass.

## 10. Day 23 Summary

**Date:** 28 November 2026.

- Completed the Widget Store visual direction across Focus Quest, Streak Guardian, Progress Report and Daily Quests.
- Refined Streak Guardian mascot sizing/placement for Small and Medium; retained the approved floating animation.
- Added temporary Happy / Neutral / Sleepy preview controls so all mascot moods can be inspected.
- Connected streak/progress display to the shared task-derived progress architecture through ProgressSync and persistent ProgressContext.
- Added horizontal Small/Medium preview switching with an animated selector. Syntax check reported by Claude; device gesture verification remains pending.

Changed files during the Day 22–23 widget/progress work:
`src/screens/WidgetsScreen.js`, `src/progress/progress.js`, `src/progress/ProgressContext.js`, new `src/progress/ProgressSync.js`, `src/app/index.tsx`, and three mascot PNG assets. Profile, Calendar and GoalsContext were not intentionally changed during this work.

The GitHub repository contains Devlogs through Day 23. Use those logs selectively for historical details; do not spend tokens re-reading all of them. This handoff is the concise current-state source.

---

**First action in the next Claude chat:** read this file, acknowledge the current state in 3–5 bullets, then ask only the essential Shop-screen product question. Do not start coding until the owner confirms the Shop's first feature scope.
