# ⚔️ System: T-0

> **Turn your real-life goals into an RPG-inspired journey.**

System: T-0 is a gamified productivity app built around daily quests, planning, character customisation, progress and rewards. The project follows a **local-first, privacy-focused** approach.

<p align="center">

![Development](https://img.shields.io/badge/Status-Active%20Development-8B5CF6?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Expo%20%2F%20React%20Native-2563EB?style=for-the-badge)
![Privacy](https://img.shields.io/badge/Data-Local--First-16A34A?style=for-the-badge)
![Release](https://img.shields.io/badge/Goal-Open%20Source-111827?style=for-the-badge)

</p>

<p align="center">

**Plan quests · Complete goals · Earn rewards · Level up**

</p>

---

## 🌌 The idea

Make everyday progress feel like an RPG:

```mermaid
flowchart LR
    A[📝 Plan goals] --> B[⚔️ Complete quests]
    B --> C[🪙 Earn rewards]
    C --> D[📈 Track progress]
    D --> E[✨ Grow stronger]
    E --> A
```

## 🧩 Main app areas

| Area | Purpose |
|---|---|
| 👤 Profile & Character | Player profile and character customisation |
| ⚔️ Goals | Turn everyday tasks into quests |
| 📅 Calendar | Plan and review goals by date |
| 📊 Daily Progress | Track Health and Stamina |
| 🪙 Rewards | Earn coins from completed goals |
| 🛒 Shop | Browse character and item customisation |
| 🧩 Widgets | In-app progress widget previews |
| ⚙️ Settings | App preferences and information |

## 🪙 Reward system

| Priority | Coins |
|---|---:|
| 🔥 High | **10** |
| ⭐ Normal | **5** |
| 🌱 Low | **2** |

The reward system is designed to pay once per goal. Re-ticking a completed goal should not create another payout, and earned coins should not disappear when a completed goal is deleted.

## ❤️ Daily Health & ⚡ Stamina

Daily progress is designed around two scores:

| Score | What it measures |
|---|---|
| ❤️ Health | Share of planned goals completed |
| ⚡ Stamina | Share of planned effort completed |

Effort weights are High = 3, Normal = 2 and Low = 1.

```mermaid
flowchart TD
    A[Today's planned goals] --> B[Track goal completion]
    B --> C[Calculate Health]
    B --> D[Calculate Stamina]
    C --> E[Daily progress view]
    D --> E
```

**Development note:** the daily tracking code has been added, but live Health and Stamina updates still need Android verification. The current 0 display is an open issue, not a confirmed working result.

## 🔐 Privacy comes first

- Local-first data storage.
- No login or account required.
- No Firebase, Supabase or cloud database.
- No cloud sync or analytics tracking.
- Keep user data on the device.
- Avoid collecting information that the app does not need.

## 🛠️ Built with

| Tool / technology | Role |
|---|---|
| Expo + React Native | App framework |
| JavaScript / TypeScript | App code |
| AsyncStorage | Local data persistence |
| Cursor | Local code editing |
| Claude | Coding agent |
| ChatGPT | Planning, review and documentation |

The repository currently contains project documentation and development logs. The complete app source and asset library are still maintained locally and are **not yet published in this repository**.

## 🗺️ Development journey

| Stage | Focus | Log |
|---|---|---|
| Days 1–7 | Concept, planning and app foundation | [Day 1](Devlogs/Day1_Log.md) |
| Days 8–10 | Early retrospectives | [Day 8](Devlogs/Day8_Log.md) |
| Days 11–18 | Profile, character assets and Calendar | [Day 11](Devlogs/Day11_Log.md) · [Day 17](Devlogs/Day17_Log.md) |
| Days 19–20 | Development notes | [Day 19](Devlogs/Day19_Log.md) |
| Days 21–25 | Widgets, Streak Guardian, Shop and Premium UI | [Day 21](Devlogs/Day21_Log.md) · [Day 25](Devlogs/Day25_Log.md) |
| Days 26–27 | Goals, timer and visual polish | [Day 26](Devlogs/Day26_Log.md) · [Day 27](Devlogs/Day27_Log.md) |
| Days 28–29 | Settings entry point and UI consistency | [Day 28](Devlogs/Day28_Log.md) · [Day 29](Devlogs/Day29_Log.md) |
| 30 | Coin ledger and reward implementation | [Day 30](Devlogs/Day30_Log.md) |
| **31** | **Daily Health, Stamina and reward corrections** | **[Day 31](Devlogs/Day31_Log.md)** |

## 🚧 Current project status

### Implemented or applied
- [x] Profile quick menu and Settings entry point
- [x] Shop navigation visual consistency fix
- [x] Profile dropdown outside-tap dismissal fix
- [x] Local coin reward store and goal priority flow
- [x] Daily Health and Stamina tracking code added
- [x] One-hour goal deletion protection reviewed
- [x] Day 31 development log

### Needs verification or completion
- [ ] Fix and verify live Health and Stamina updates on Android
- [ ] Test daily scores across app restart and date rollover
- [ ] Finish remaining core app functionality
- [ ] Complete and test Shop ownership / equip behaviour
- [ ] Finish required visual assets and original GIFs
- [ ] Check Expo web/PWA compatibility before promising browser support
- [ ] Review source code and assets for secrets and licensing before publishing
- [ ] Publish the app source as an open-source GitHub project

## 🔄 How we build

```mermaid
flowchart TD
    A[Inspect current code] --> B[Choose one focused task]
    B --> C[Make a minimal change]
    C --> D[Apply in Cursor]
    D --> E[Test on Android]
    E --> F{Works as expected?}
    F -- No --> A
    F -- Yes --> G[Document the result]
```

We prefer complete file replacements when code changes are needed, small focused tasks, and honest testing notes. A syntax check is never described as a successful phone test.

## 🎯 Next milestone

**Finish the core app, verify the important systems, prepare the assets, and publish the source on GitHub.**

Play Store and App Store release preparation are not current goals. Browser/PWA support is a separate compatibility check.

---

<p align="center">

### ⚔️ SYSTEM: T-0
**Make your goals quests. Make progress visible.**

*Built one focused step at a time.*

</p>
