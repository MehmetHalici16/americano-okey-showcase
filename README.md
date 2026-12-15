# 🃏 Americano YazBoz — Score Tracking App (Showcase)

**TR:** **Americano YazBoz**, Americano Okey oyunu için geliştirilmiş, çevrimdışı veritabanı destekli modern bir mobil skor takip (yazboz) uygulamasıdır.

**EN:** **Americano YazBoz** is a modern mobile score-tracking ("YazBoz") application built for **Americano Okey**, featuring offline SQLite persistence, structured round tables, and game history tracking.

> 🔒 **Private Source Code Notice:** Kaynak kodlar ticari/özel nedenlerle gizlidir; teknik mülakat aşamasında paylaşılabilir. / Source code is private and available for review upon request during technical interviews.

---

## ✨ Key Features

- **Game Setup & Management:** Create and manage new Americano Okey sessions (`new-game`) and active game views (`game/[id]`).
- **Round-by-Round Score Entry:** Dedicated `ScoreEntryModal` and structured `ScoreTable` for fast, error-free round scoring.
- **Offline SQLite Persistence:** Reliable local storage of players, rounds, and completed games using **Expo SQLite**.
- **Game History & Cards:** Browse past matches via `history` and `GameCard` components, with clean `EmptyState` handling.
- **Winner Celebration:** Animated victory state (`WinnerAnimation`) when a match concludes.
- **Notifications & Version Checks:** Local reminder notifications and automatic app update prompts (`UpdateModal` + version check service).

---

## 🛠️ Tech Stack

- **Framework & Runtime:** Expo (SDK 54), React 19, React Native 0.81
- **Navigation:** Expo Router (file-based routing)
- **State Management:** Zustand
- **Local Database:** Expo SQLite
- **Styling & Icons:** NativeWind (Tailwind CSS for React Native), Lucide React Native
- **Platform Services:** Expo Notifications, EAS Build

---

## 🏗️ High-Level Architecture

```mermaid
flowchart TB
    Router["Expo Router (app/: index, new-game, history, game/[id])"] --> UI["UI Components (ScoreTable, ScoreEntryModal, GameCard, WinnerAnimation)"]
    UI --> Store["Zustand Store (src/stores/useGameStore)"]
    Store --> DBService["Database Service (src/services/database)"]
    DBService --> SQLite[("Expo SQLite")]
    Router --> Services["App Services (notifications, versionCheck)"]
```

### 📁 Module Overview
- **`app/`**: Expo Router screens and layouts (`_layout`, `index`, `new-game`, `history`, `game/_layout`, `game/[id]`).
- **`src/components/`**: Reusable UI components (`GameCard`, `ScoreTable`, `ScoreEntryModal`, `FAB`, `EmptyState`, `UpdateModal`, `WinnerAnimation`).
- **`src/stores/`**: Centralized Zustand game state management (`useGameStore`).
- **`src/services/`**: Persistence and device integrations (`database`, `notifications`, `versionCheck`).
