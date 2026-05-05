# AXIOM — Architecture Overview

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        AXIOM Application                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────┐   │
│  │Dashboard │  │ Rewire   │  │Emergency │  │  Breathing   │   │
│  │ Feature  │  │ Feature  │  │ Feature  │  │  Feature     │   │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └──────┬───────┘   │
│       │              │              │               │           │
│  ┌────┴──────────────┴──────────────┴───────────────┴──────┐   │
│  │                   Riverpod Providers                     │   │
│  │              (Reactive State Management)                 │   │
│  └────┬──────────────┬──────────────┬───────────────┬──────┘   │
│       │              │              │               │           │
│  ┌────┴─────┐  ┌─────┴────┐  ┌─────┴────┐  ┌──────┴───────┐  │
│  │   Hive   │  │ Supabase │  │RevenueCat│  │ Preferences  │  │
│  │ (Local)  │  │ (Cloud)  │  │  (IAP)   │  │  (Settings)  │  │
│  └──────────┘  └──────────┘  └──────────┘  └──────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Feature Modules

### Dashboard
- **Hero Widget**: Animated crystal/energy orb with GLSL fragment shader
- **Dopamine Score**: Real-time recovery metric calculation
- **Streak Counter**: Day counter with weekly heatmap
- **Quick Actions**: Check-in, missions, breathing shortcuts

### Brain Rewire Map
5 scientifically-mapped neural recovery phases:
1. **Withdrawal** (Days 1-14) — Initial dopamine crash
2. **Flatline** (Days 15-45) — Low motivation period
3. **Rewiring** (Days 46-90) — Neural pathway restructuring
4. **Strengthening** (Days 91-150) — Receptor density recovery
5. **Restoration** (Day 150+) — Baseline dopamine sensitivity restored

### Emergency Mode
Triggered during high-urge moments:
- Pattern interrupt techniques
- Guided breathing (Box, 4-7-8)
- Grounding exercises (5-4-3-2-1 sensory)
- Motivational recovery data

### Daily Missions
Research-backed micro-actions categorized by recovery phase:
- Physical (cold exposure, exercise, sunlight)
- Social (helping others, connection)
- Cognitive (journaling, meditation)
- Progressive difficulty scaling

## Data Flow

```
User Action → Provider Notifier → Repository → Hive (local)
                                             → Supabase (optional sync)
```

## Navigation

GoRouter declarative routing with auth-gated paths:

```
/                    → Dashboard (home)
/rewire              → Brain Rewire Map
/stats               → Statistics & Analytics
/missions            → Daily Missions
/breathing           → Breathing Exercises
/emergency           → Emergency Mode
/checkin             → Daily Check-in
/settings            → App Settings
/onboarding          → First-run Flow
/auth                → Login/Register
/premium             → Subscription Wall
```

## Build & Release

| Command | Purpose |
|---|---|
| `flutter run` | Debug build |
| `flutter build appbundle` | Production AAB for Play Store |
| `flutter test` | Run test suite |

---

**Luna Maze** · [lunamaze.dev@gmail.com](mailto:lunamaze.dev@gmail.com)
