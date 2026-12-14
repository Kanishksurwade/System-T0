# Day 26 — First Goals Screen & Design Review

> **Date:** 14 December 2026  
> **Project:** System: T-0  
> **Focus:** Goals screen implementation, Android review, and next-step planning  
> **Status:** First version implemented; refinement required

## 1. Today's Summary

Day 26 focused on building the first Goals screen for System: T-0. The screen was connected to the app and tested on an Android device. The first version includes goal management and a battle-scene placeholder.

The test revealed areas that need improvement, especially screen-transition smoothness, the complexity of adding goals, and the daily-goal workflow. These findings will guide the next iteration.

## 2. Work Completed

| Area | Work completed | Status |
|---|---|---|
| Goals screen | Added the first dedicated Goals screen and connected it to app navigation | Implemented; Android reviewed |
| Goal list | Added goal creation, completion, deletion, and active/completed views | Implemented; basic interactions reviewed |
| Goal details | Added priority, difficulty, and deadline options | Implemented; now planned for simplification |
| Countdown | Added a countdown display for goal deadlines | Visible; interaction needs redesign as a user-controlled timer |
| Calendar connection | Connected Goals to the shared task data and added a Sync Calendar message | Current behaviour needs a clearer user-facing action |
| Battle scene | Added a temporary hero, enemy placeholders, and subtle idle motion | Temporary; planned for replacement with custom animation |
| Completed state | Added a completion tick and strikethrough treatment | Reviewed on Android |

## 3. Android Review and Findings

The first version works as a starting point, but the review identified these improvements:

- Improve navigation and screen transitions so the app feels smoother.
- Replace the complex Add Goal form with a simple title-only entry screen.
- Show only today's goals on the Goals screen. Other dates belong in Calendar.
- Use one goals list, with completed-goal count and completed items visible in the same daily view. Remove the separate Completed tab.
- Remove the Goals screen back button and retain the app's main navigation.
- Redesign the countdown control as a usable timer that a person can set for a goal.
- Make Sync Calendar an intentional action that adds today's goals to the Calendar history, without displaying the current explanatory message.
- Reduce coin icon size and show the reward amount beside each coin.
- Keep the battle area available for future custom GIFs or animations; remove the current placeholder characters from the final design.

## 4. Updated Daily Goals Flow

The intended workflow is simple: users add goals for today, work through them, and use Calendar to review their history or other dates.

```mermaid
flowchart TD
    A[Open Goals] --> B[View today's goals]
    B --> C[Add a goal]
    C --> D[Enter goal title]
    D --> E[Goal appears in today's list]
    E --> F[Complete the goal]
    F --> G[Show completed state and reward]
    B --> H[Set a goal timer]
    B --> I[Tap Sync Calendar]
    I --> J[Save today's goals to Calendar]
    J --> K[Review daily history in Calendar]
```

## 5. Reward Direction

The proposed reward display is:

| Goal position | Planned reward |
|---|---:|
| First three goals | 10 coins each |
| Every following goal | 5 coins each |

Rewards are a design decision for the next implementation stage. They must be awarded safely so that repeatedly unchecking and completing a goal cannot generate extra coins.

## 6. Future Ideas (Not Implemented)

- Settings to let users hide optional goal details such as priority and difficulty for a simpler experience.
- Dark mode.
- Custom battle animations and enemy artwork.
- Goal rewards connected to the real coin balance.
- Further performance and battery optimizations.

These ideas are recorded for later planning and are not part of today's completed implementation.

## 7. Next Steps

1. Simplify the Goals screen around a single daily list.
2. Make Add Goal a title-only flow.
3. Redesign the countdown as a user-set timer.
4. Define and implement the intended Calendar sync action.
5. Improve transitions and remove temporary battle-scene characters.
6. Re-test goal creation, completion, deletion, Calendar history, and app performance on Android.

## 8. End-of-Day Milestone

**The first Goals screen is implemented and has received its first Android review.** The review has turned into a clear refinement plan: make daily goal tracking simple, keep Calendar as the history and planning view, and make the experience smoother and more motivating.

---

*System: T-0 — Development log*
