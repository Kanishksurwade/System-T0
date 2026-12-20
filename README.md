# System: T-0

> A gamified personal productivity app that turns everyday goals into an RPG-inspired journey.

System: T-0 is an active Expo / React Native mobile-app project combining daily planning, quests, character customisation, progression, rewards and a distinctive visual identity.

## Project status

**Stage:** Active prototype. The app source and complete asset library are maintained locally; this repository contains project documentation and development logs.

Development logs distinguish implemented, user-tested, planned and unverified work. A visible navigation item does not necessarily mean its full feature is implemented.

## Product map

| Area | Intended experience |
|---|---|
| Profile & character | Player identity, character selection and customisation |
| Goals / quests | Daily tasks that contribute to progress |
| Calendar | Date-based planning, task completion and history |
| Progression | Levels, streaks, XP and rewards |
| Health & stamina | Game-inspired progress indicators |
| Widgets & Shop | At-a-glance information and item catalogue |
| Settings & Premium | Preferences and future premium access |

## Technology & workflow

| Tool | Role |
|---|---|
| Expo / React Native / JavaScript | Mobile app runtime and UI |
| AsyncStorage | Local persistence for Calendar tasks |
| Expo Go | Physical-device preview and testing |
| Cursor | Local code editor; changes are applied manually |
| Claude | Focused code generation |
| ChatGPT | Planning, technical guidance and code review |
| Photopea / Canva | Asset preparation and visual design |

Check the local `package.json` before relying on exact dependency versions.

## Development workflow

```mermaid
flowchart LR
    A[Inspect current code] --> B[Agree on focused change]
    B --> C[Claude writes code]
    C --> D[Apply in Cursor]
    D --> E[Run Expo]
    E --> F[Test on device]
    F --> G[Record verified result]
```

## Repository structure

```text
System-T0/
├── README.md
└── Devlogs/
    ├── Day1_Log.md ... Day29_Log.md
    └── Day25_Flowcharts.drawio
```

The app source and full assets are not stored in this documentation repository.

## Development log

| Day | Focus | Outcome |
|---|---|---|
| [Day 1](Devlogs/Day1_Log.md) | Product concept | Initial idea and direction |
| [Day 2](Devlogs/Day2_Log.md) | Product and UI planning | Early feature and interface planning |
| [Day 3](Devlogs/Day3_Log.md) | AI tooling | Coding workflow experiments |
| [Day 4](Devlogs/Day4_Log.md) | Visual design | Initial visual design work |
| [Day 5](Devlogs/Day5_Log.md) | App foundation | Expo setup and device preview |
| [Day 6](Devlogs/Day6_Log.md) | Asset preparation | Character and icon assets |
| [Day 7](Devlogs/Day7_Log.md) | Profile UI | Profile refinement and setup troubleshooting |
| [Day 8–10](Devlogs/Day8_Log.md) | Retrospectives | Historical notes |
| [Day 11](Devlogs/Day11_Log.md) | Profile & character assets | Name, gender selection and character options |
| [Day 12](Devlogs/Day12_Log.md) | Character-layer planning | Asset inspection and customisation planning |
| [Day 13](Devlogs/Day13_Log.md) | Character asset preparation | Face and hair assets |
| [Day 14](Devlogs/Day14_Log.md) | Asset diagnosis | Face alignment investigation |
| [Day 15](Devlogs/Day15_Log.md) | Customisation redesign | Pre-composed character artwork |
| [Day 16](Devlogs/Day16_Log.md) | Profile milestone | Profile UI and character catalogue |
| [Day 17](Devlogs/Day17_Log.md) | Calendar milestone | Task management and persistence |
| [Day 18](Devlogs/Day18_Log.md) | Widgets planning | Widget concepts and implementation direction |
| [Day 19–20](Devlogs/Day19_Log.md) | Rest days | No app development recorded |
| [Day 21](Devlogs/Day21_Log.md) | Widget Store | First Widget Store visual and Android checks |
| [Day 22](Devlogs/Day22_Log.md) | Streak Guardian | Mascot mood direction and shared-progress plan |
| [Day 23](Devlogs/Day23_Log.md) | Widget / progress work | See daily implementation record |
| [Day 24](Devlogs/Day24_Log.md) | Shop | Shop implementation record |
| [Day 25](Devlogs/Day25_Log.md) | Shop & Premium | UI refinement and flowcharts |
| [Day 26](Devlogs/Day26_Log.md) | Goals | First Goals implementation |
| [Day 27](Devlogs/Day27_Log.md) | Goals polish | Timer, popup and battle-scene refinement |
| [Day 28](Devlogs/Day28_Log.md) | Profile quick menu | Settings, Help & Feedback, Rate App, and visual polish |
| **[Day 29](Devlogs/Day29_Log.md)** | **UI consistency & repair** | **Shop cleanup, shared headers, Profile refinements and Android visual review; Shop navigation polish remains** |

## Current milestones

- **Profile:** functional profile and character experience.
- **Calendar:** current task-management scope implemented and user-tested.
- **Goals:** initial implementation and timer/popup polish recorded.
- **Widgets and Shop:** implementation and scope documented in their daily logs.
- **Progression:** shared task-to-reward integration still requires validation.
- **Premium:** UI prototype; live subscription/payment integration is not claimed.
- **Settings:** existing Settings destination is accessible from the Profile quick menu; preferences remain subject to feature completion.
- **UI consistency:** Day 29 refinements applied; the Shop bottom navigation still needs a final visual alignment pass.

## Project principles

- **Simple to use:** essential actions should be obvious.
- **Incremental development:** prefer focused changes over broad rewrites.
- **Preserve working features:** regression-test existing screens.
- **Device-first validation:** syntax checks alone do not prove a feature works.
- **Accurate documentation:** separate tested features from prototypes and plans.
- **Sustainable workflow:** keep project decisions outside individual AI chats.

---

*System: T-0 is a work in progress. Product scope, visuals and technical architecture may evolve as implementation continues.*
