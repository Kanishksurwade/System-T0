# Day 31 — Daily Health, Stamina & Reward System

> **Date:** 26 December 2026  
> **Project:** System: T-0  
> **Focus:** Daily progress tracking, goal priority rewards, deletion rules and integration review  
> **Status:** Code changes applied; Health and Stamina still need real-device verification.

<p align="center">

# ⚔️ SYSTEM: T-0
### DAY 31 · TRACK THE EFFORT. BUILD THE HABIT.

*Turning daily quests into visible progress.*

</p>

---

## ✨ Today's work

| Area | Work completed | Status |
|---|---|---|
| Daily Health | Added daily goal-completion tracking, displayed on a 0–100 scale | ⚠️ Needs device verification |
| Daily Stamina | Added effort-based tracking using goal priority weights | ⚠️ Needs device verification |
| Goal priorities | Confirmed High / Normal / Low selection in Add Goal flow | 🧩 Code reviewed |
| Coin rewards | Corrected the Low-priority reward label in the Goals priority popup | 🧩 Fix applied |
| Delete protection | Reviewed the one-hour lock for individual and bulk goal deletion | 🧩 Code reviewed |
| Daily storage | Added a separate local daily-data store and reviewed provider initialization | 🧩 Code reviewed |
| Existing data | Reviewed that task, reward and progress storage keys remain separate and unchanged | 🧩 Code reviewed |

## ❤️ Health & ⚡ Stamina

The daily system is designed to show two simple scores:

- **Health:** how many planned goals were completed.
- **Stamina:** how much planned effort was completed.

Priority effort weights:

| Priority | Effort weight |
|---|---:|
| 🔥 High | 3 |
| ⭐ Normal | 2 |
| 🌱 Low | 1 |

### Daily tracking flow

```mermaid
flowchart TD
    A[Plan today's goals] --> B[Save planned goals and effort]
    B --> C[Complete or miss goals]
    C --> D[Calculate Health]
    C --> E[Calculate Stamina]
    D --> F[Show daily scores]
    E --> F
    F --> G[Lock the finished day at date rollover]
```

Both scores are intended to stay between **0 and 100**. A new or empty day can show 0. However, after applying the changes, the developer observed Health and Stamina displaying 0. Their live calculation has **not yet been confirmed on-device**.

## 🪙 Priority rewards

| Priority | Coins |
|---|---:|
| 🔥 High | **10** |
| ⭐ Normal | **5** |
| 🌱 Low | **2** |

The Low-priority coin amount shown in the Goals priority popup was corrected to match the reward constant. Existing reward safeguards remain part of the design: no duplicate payout for the same goal, and deleting a completed goal should not remove coins already earned.

## 🔒 Local-first data

Daily tracking uses its own storage key:

- Tasks: `systemt0.tasks.v1`
- Rewards: `systemt0.rewards.v1`
- Progress: `systemt0.progress.v1`
- Daily records: `systemt0.daily.v1`

No backend, account, cloud database or cloud sync was added.

## 🧪 Verification status

**Reviewed in code:**
- Add Goal priority values are passed into the goal store.
- Calendar single-goal deletion uses the shared one-hour lock check.
- Daily store/provider initialization was reviewed.
- Existing task, reward and progress storage keys were left unchanged.
- The Low reward display was corrected.

**Still needs hands-on testing:**
- [ ] Create goals and confirm Health rises after completion.
- [ ] Confirm Stamina changes according to completed effort.
- [ ] Check the scores after closing and reopening the app.
- [ ] Check behaviour after local midnight.
- [ ] Verify the one-hour delete lock on Android.
- [ ] Recheck coins for High, Normal and Low goals.

**Important:** Code review and syntax checks are not the same as testing on a phone. Health and Stamina are not marked complete until their live values are verified.

## 🔜 Next plan

1. Start a fresh Claude coding chat with the current project context.
2. Diagnose why Health and Stamina remain at 0 and fix the actual calculation/update path.
3. Test the daily system on Android before adding more features.
4. Finish only the remaining essential app functionality.
5. Create a small set of original GIFs and visual assets where they add value.
6. Prepare the project for an **open-source GitHub release**.

### Release direction

The current plan is to publish the source on GitHub. Play Store and App Store release preparation are out of scope for now. Browser/PWA support should be checked separately before promising a web release.

---

<p align="center">

**DAY 31 · VERIFY THE SYSTEM. THEN SHIP THE OPEN SOURCE PROJECT.**

*System: T-0 — one more step towards completion.*

</p>
