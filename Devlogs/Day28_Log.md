# Day 28 — Profile Quick Menu

> **Date:** 16 December 2026  
> **Project:** System: T-0  
> **Focus:** Profile overflow menu, quick account actions, and visual polish  
> **Status:** Implemented; Android screenshots and user-reported interactions reviewed

<p align="center">

### SYSTEM: T-0 · PROFILE QUICK ACTIONS

**A compact menu for the actions users reach for most.**

</p>

---

## ✨ The menu

| ⚙️ Settings | ⓘ Help & Feedback | ☆ Rate App |
|:---:|:---:|:---:|
| Opens existing Settings screen | “Coming soon” message | “Coming soon” message |

**Visual direction:** compact anchored card · opaque light-purple tint · dark icons and labels · normal-weight typography · subtle border and shadow.

## 🔀 Interaction flow

```mermaid
flowchart TD
    A([Profile]) --> B[Tap three-dot button]
    B --> C[Quick menu opens]
    C --> D[Settings]
    C --> E[Help & Feedback]
    C --> F[Rate App]
    D --> G[Existing Settings screen]
    E --> H[Coming soon dialog]
    F --> I[Coming soon dialog]
    H --> J([Back to Profile])
    I --> J
```

## 🧭 Menu behaviour

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: Tap three dots
    Open --> Closed: Tap three dots again
    Open --> Closed: Select menu option
    Open --> Closed: Tap outside / Android Back
    Closed --> Settings: Choose Settings
    Settings --> Closed: Return to Profile
```

## 🧩 Implementation scope

| File | Responsibility |
|---|---|
| `src/components/MoreMenu.js` | Reusable compact menu, styling and option actions |
| `src/screens/ProfileScreen.js` | Opens menu and connects existing Settings navigation |

**Untouched:** `Header.js`, `SettingsScreen.js`, `AppShell.js`, and unrelated screens. No new dependency was added.

## 📲 Android review

The developer supplied Android screenshots showing:
- [x] Compact three-option menu on the Profile screen.
- [x] Opaque menu surface with subtle theme colour and dark icons/text.
- [x] Settings opens the existing Settings screen.
- [x] Help & Feedback displays “Coming soon.”
- [x] Rate App displays “Coming soon.”

> **Test boundary:** These are screenshot-backed, user-reported checks. Automated tests were not run by this documentation update. Independently re-check outside-tap dismissal, Android Back dismissal, and taps on the Profile screen after the menu closes before calling the interaction regression suite complete.

## 🎯 Day 28 result

The Profile three-dot action now provides three focused shortcuts without adding another navigation system. The existing Settings screen is reused, while Help & Feedback and Rate App remain clearly marked as future integrations.

---

<p align="center">

**SYSTEM: T-0** · DAY 28 COMPLETE

*Small interaction. Cleaner experience.*

</p>
