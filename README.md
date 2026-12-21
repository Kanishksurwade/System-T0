# System: T-0

> **A gamified personal productivity app that turns real-life goals into an RPG-inspired journey.**

System: T-0 combines daily quests, calendar planning, character customisation, progression, rewards and a fantasy-inspired visual identity. The project is being built incrementally with a **local-first, privacy-focused** approach.

<p align="center">

![Status](https://img.shields.io/badge/Status-Active%20Development-8B5CF6?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20Expo-2563EB?style=for-the-badge)
![Data](https://img.shields.io/badge/Data-Local--First-16A34A?style=for-the-badge)

</p>

---

## 🧭 The vision

Turn everyday productivity into a personal RPG loop:

```mermaid
flowchart LR
    A[Plan goals] --> B[Complete quests]
    B --> C[Earn coins & progress]
    C --> D[Customise your character]
    D --> E[Return stronger tomorrow]
```

## 🗺️ Product areas

| Area | What it is for |
|---|---|
| 👤 Profile & Character | Player identity, character selection and customisation |
| ⚔️ Goals | Daily goals presented as quests |
| 📅 Calendar | Date-based planning, completion and history |
| 📈 Progression | Levels, streaks and rewards |
| 🧩 Widgets | At-a-glance progress and app features |
| 🛒 Shop | Items and character customisation catalogue |
| ⚙️ Settings | App preferences and information |
| 💎 Premium | Future premium experience; payments are not yet implemented |

## 🪙 Reward economy — first version

The current reward design is intentionally easy to understand:

| Priority | Reward |
|---|---:|
| 🔥 High | **10 coins** |
| ⭐ Normal | **5 coins** |
| 🌱 Low | **5 coins** |

Core rules:
- A goal should pay only on its first completion.
- Unticking, reticking or deleting a rewarded goal must not duplicate or remove earned coins.
- The reward amount is fixed when first earned.
- Existing completed goals should not receive retroactive rewards.
- Coin balance and reward history are intended to persist locally.
- The planned cap is **3 active High-priority goals per day**.

**Current implementation checkpoint:** core reward changes have been applied and some Android checks have passed. The Add Goal panel still needs a visible priority selector before High rewards and the High-goal cap can be fully tested. See [Day 30](Devlogs/Day30_Log.md) for the exact checklist.

## 🧱 Technology & workflow

| Tool | Role |
|---|---|
| Expo / React Native / JavaScript | Mobile app |
| AsyncStorage | On-device persistence |
| Expo Go | Android preview and hands-on testing |
| Cursor | Local code editing |
| Claude | Focused implementation |
| ChatGPT | Planning, review and documentation |
| Canva / Photopea | Visual and asset preparation |

The repository is primarily a **development journal and project documentation hub**. The app source and full asset library are maintained locally and are not included here.

## 🔐 Product principles

- **Local-first:** user data stays on the device.
- **No account requirement:** use the app directly.
- **No cloud backend:** no Firebase, Supabase or cloud database.
- **No unnecessary tracking:** privacy and simplicity come first.
- **Small, safe changes:** inspect before editing; avoid broad rewrites.
- **Test on a real device:** do not label untested work as complete.
- **Honest progress logs:** separate implemented, tested, pending and planned features.

## 🛠️ Development workflow

```mermaid
flowchart TD
    A[Inspect current implementation] --> B[Agree on one focused task]
    B --> C[Generate minimal code changes]
    C --> D[Apply changes in Cursor]
    D --> E[Run the app]
    E --> F[Test on Android]
    F --> G[Document verified results]
```

## 📚 Development log

Follow the build journey day by day:

| Day | Focus | Log |
|---|---|---|
| 1–7 | Product concept, planning, design and app foundation | [Early development](Devlogs/Day1_Log.md) |
| 8–10 | Retrospectives | [Day 8](Devlogs/Day8_Log.md) |
| 11–18 | Profile, character assets and Calendar | [Day 11](Devlogs/Day11_Log.md) · [Day 17](Devlogs/Day17_Log.md) |
| 19–20 | Rest days | [Day 19](Devlogs/Day19_Log.md) |
| 21–25 | Widgets, Streak Guardian, Shop and Premium UI | [Day 21](Devlogs/Day21_Log.md) · [Day 25](Devlogs/Day25_Log.md) |
| 26–27 | Goals screen, timer and battle-scene polish | [Day 26](Devlogs/Day26_Log.md) · [Day 27](Devlogs/Day27_Log.md) |
| 28 | Profile quick menu and Settings entry point | [Day 28](Devlogs/Day28_Log.md) |
| 29 | Shared UI consistency and Profile refinements | [Day 29](Devlogs/Day29_Log.md) |
| **30** | **Coin ledger, priority-based rewards and Android validation** | **[Day 30 — Coin & Reward System](Devlogs/Day30_Log.md)** |

## 🚧 Current status & next steps

- [x] Profile quick menu and Settings entry point
- [x] Shop bottom navigation visual repair
- [x] Profile dropdown outside-tap dismissal repair
- [x] Initial local coin/reward implementation applied
- [ ] Add High / Normal / Low capsule selector to Add Goal
- [ ] Verify High reward (10 coins) and 3-active-High limit
- [ ] Verify coin balance after full app restart
- [ ] Complete reward-system regression checks
- [ ] Design XP and level progression
- [ ] Connect Shop items to coin balance and ownership
- [ ] Finish remaining assets, Settings functionality and release preparation

> **Status note:** UI fixes above are user-confirmed. Coin tests are only partially complete; see the Day 30 log. No automated test run or Play Store release is claimed.

---

<p align="center">

### ⚔️ SYSTEM: T-0
**Make your goals quests. Make progress visible.**

*Built one focused step at a time.*

</p>
