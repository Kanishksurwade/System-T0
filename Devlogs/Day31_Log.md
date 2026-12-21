# Day 31 — Local Coin & Reward System

> **Date:** 22 December 2026  
> **Project:** System: T-0  
> **Focus:** RPG-inspired goal rewards, persistent coins and UI interaction fixes  
> **Status:** Core changes applied in Cursor; Android validation is partially complete. High-priority selection UI and remaining tests are pending.

<p align="center">

# ⚔️ SYSTEM: T-0
### DAY 31 · QUESTS → COINS → PROGRESSION

*Making everyday goals feel more rewarding.*

</p>

---

## ✨ Today's highlights

| Area | Work | Status |
|---|---|---|
| Shop navigation | Matched the Shop bottom bar to the glassmorphic navigation used elsewhere | ✅ User-confirmed fixed |
| Profile quick menu | Fixed outside-tap dismissal for the three-dot dropdown | ✅ User-confirmed fixed |
| Coin ledger | Added a separate local reward store and reward history | 🧩 Applied; testing in progress |
| Goal completion | Connected first completion to coin rewards | 🧩 Applied; partial Android checks passed |
| Priority rewards | High = 10 coins; Normal / Low = 5 coins | ⚠️ High selector UI still missing |
| High-priority cap | Maximum 3 active High goals per day | ⏳ Not yet verified |

## 🪙 Reward rules

The first version uses a deliberately simple priority-based model:

| Goal priority | Reward |
|---|---:|
| 🔥 High | **10 coins** |
| ⭐ Normal | **5 coins** |
| 🌱 Low | **5 coins** |

**Reward safeguards planned in the implementation:**
- A goal can earn coins only on its first completion.
- Unticking, reticking or deleting a rewarded goal must not remove or duplicate coins.
- A reward keeps the amount assigned at the time it was earned.
- Previously completed goals should not receive retroactive rewards.
- The balance and reward history are stored locally with AsyncStorage.

### Reward flow

```mermaid
flowchart TD
    A[User completes a goal] --> B{Has this goal already been rewarded?}
    B -- Yes --> C[No additional coins]
    B -- No --> D[Read goal priority]
    D --> E{Priority}
    E -- High --> F[Add 10 coins]
    E -- Normal or Low --> G[Add 5 coins]
    F --> H[Save reward history locally]
    G --> H
    H --> I[Update shared coin balance]
```

## 🧪 Android testing checkpoint

The developer has reported these checks as passed:

- [x] Normal goal completion adds 5 coins.
- [x] Unticking and reticking the same goal does not pay again.
- [x] Rapid checkbox taps do not create duplicate rewards.
- [x] Deleting a completed goal does not remove earned coins.
- [x] Completing a goal from Calendar updates the shared balance shown across Goals and Profile.

**Still to check:**

- [ ] Select High priority and verify a 10-coin reward.
- [ ] Create 3 active High goals and verify a fourth is blocked.
- [ ] Fully close and reopen the app; verify the coin balance persists.
- [ ] Confirm old completed goals do not receive retroactive coins.

### Current blocker: selecting High priority

The current Add Goal panel does not yet expose a visible priority selector. New goals therefore remain Normal by default, and the High reward cannot be exercised through the UI.

**Next UI adjustment:** add compact capsule choices inside the Add Goal panel:

```text
[ High · 10 coins ] [ Normal · 5 coins ] [ Low · 5 coins ]
```

Normal remains the default. The existing limit of 3 active High-priority goals per day must be enforced when creating or changing a goal's priority.

## 🔒 Product principles

- Local-first: goals, coins and reward history stay on the device.
- No login, backend, cloud database, analytics or cloud sync.
- Keep the reward model understandable before adding streak bonuses or complex economies.
- Preserve working Calendar, Goals, Profile and progression behaviour.
- Record untested work as pending instead of calling it complete.

## 🔜 Next session

1. Add the priority capsule selector to Add Goal.
2. Test High rewards and the three-active-High-goal limit.
3. Test coin persistence after a full app restart.
4. Recheck the no-retroactive-reward rule.
5. Once coin rewards are stable, plan XP and level progression before connecting Shop purchases.

---

<p align="center">

**DAY 31 · BUILD SMALL. TEST HONESTLY. LEVEL UP.**

*System: T-0 — your real-life quest begins.*

</p>
