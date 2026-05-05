# AXIOM — Dopamine Recovery Tracker

> *Your brain is healing. Track dopamine recovery, build streaks, and feel alive.*

**AXIOM** is a premium, local-first dopamine recovery tracker designed for users committed to breaking destructive screen habits. Built with Flutter, AXIOM makes the invisible process of neural recovery visible through science-backed tracking, gamification, and emergency intervention tools.

[![Platform](https://img.shields.io/badge/Platform-Android-green?style=flat-square&logo=android)](https://play.google.com)
[![Built With](https://img.shields.io/badge/Built%20With-Flutter-blue?style=flat-square&logo=flutter)](https://flutter.dev)
[![Privacy](https://img.shields.io/badge/Privacy-Local%20First-orange?style=flat-square&logo=shield)]()

---

## 📱 Screenshots

*Coming soon — currently in closed testing.*

---

## 🧠 Core Concept

Most recovery apps treat users like patients. AXIOM treats you like an athlete in training.

Your brain has been running on artificial dopamine spikes. When you stop, your D2 receptors begin repairing themselves. AXIOM tracks this invisible process and makes it visible — no guilt, no lectures, no twelve-step programs. Just a clean, private, beautifully designed space where you track what matters and watch yourself change.

---

## ✨ Features

### Brain Rewire Map
Watch your neural recovery unfold across **5 scientifically-mapped phases** — from raw withdrawal through full receptor restoration. Not a guessing game — you see exactly where you are.

### Dopamine Score
A living metric that reflects your brain's recovery state. It rises as your receptors heal, drops when you relapse. Honest numbers, not empty encouragement.

### Daily Missions
Cold showers. Morning sunlight. Helping someone. Small, research-backed actions that accelerate receptor healing and rebuild discipline without willpower burnout.

### Streak Tracking
Clean day counter, weekly heatmap, personal records. Not to shame you — to show you the compound effect of consistency.

### Emergency Mode
For the 2 AM moments when urges peak. Instant access to breathing exercises, grounding techniques, and pattern interrupts that actually work.

### Breathing Exercises
Box breathing, 4-7-8, and guided sessions designed to activate your parasympathetic nervous system and dissolve cravings in real-time.

### Daily Check-ins
Track your mood, energy, and urge levels. Over time, you'll see the patterns that trigger relapse — and watch them weaken.

### Gamification
XP, streak multipliers, and achievement badges that make recovery feel less like punishment and more like progression.

---

## 🏗️ Architecture

### Tech Stack

| Component | Technology |
|---|---|
| **Framework** | Flutter (Dart SDK ^3.11.3) |
| **State Management** | flutter_riverpod ^3.3.1 |
| **Navigation** | go_router ^17.2.0 |
| **Local Database** | hive_ce ^2.10.1 |
| **Authentication** | supabase_flutter ^2.12.2 |
| **Payments** | purchases_flutter (RevenueCat) ^8.1.1 |
| **Typography** | google_fonts ^8.0.2 (Inter) |
| **Animations** | flutter_animate ^4.5.2 |
| **Notifications** | flutter_local_notifications ^21.0.0 |
| **Audio** | just_audio ^0.9.43 |

### Project Structure

```
lib/
├── main.dart                    # App entry point
├── hive_registrar.g.dart        # Generated Hive adapters
├── app/                         # App-level config (theme, router)
├── core/                        # Shared utilities & constants
├── data/                        # Data layer (models, repositories)
├── features/                    # Feature modules
│   ├── dashboard/               # Main dashboard & dopamine score
│   ├── breathing/               # Breathing exercises
│   ├── checkin/                 # Daily check-ins
│   ├── emergency/               # Emergency mode
│   ├── missions/                # Daily missions
│   ├── onboarding/              # First-run onboarding
│   ├── rewire/                  # Brain rewire map
│   ├── settings/                # App settings
│   └── stats/                   # Statistics & analytics
├── shared/                      # Shared widgets & components
└── l10n/                        # Localization
```

### Design System

| Token | Value |
|---|---|
| **Primary Font** | Inter (Google Fonts) |
| **Color Mode** | Dark theme (default) |
| **Corner Radius** | 16px (cards), 12px (buttons) |
| **Animation Framework** | Spring physics + flutter_animate |
| **Shader Effects** | Custom GLSL fragment shaders (crystal, energy orb) |

---

## 💰 Pricing Model

| Plan | India (₹) | Global ($) |
|---|---|---|
| **Free** | ₹0 | $0 — 90% of features, forever |
| **Monthly** | ₹99/mo | $1.99/mo |
| **Yearly** | ₹499/yr | $9.99/yr (58% savings) |
| **Lifetime** | ₹799 | $14.99 (Founding Member price) |

---

## 🎯 Target Audience

- **Demographics:** 18-30, primarily male
- **Geography:** India (primary), Global
- **Communities:** r/NoFap (1M+ members), r/pornfree, recovery communities
- **Platform:** Android (95%+ market share in target demo)

---

## 🔒 Privacy

AXIOM follows a **local-first** architecture:

- ✅ All recovery data stored on-device using Hive encrypted storage
- ✅ No analytics SDKs or tracking pixels
- ✅ Optional cloud sync (Supabase) — user-controlled
- ✅ No ads, ever
- ✅ No data sold or shared with third parties
- ✅ Full offline functionality

See [PRIVACY_POLICY.md](./PRIVACY_POLICY.md) for the complete policy.

---

## 📊 Status

| Milestone | Status |
|---|---|
| Core app development | ✅ Complete |
| Dashboard v5 | ✅ Complete |
| Brain Rewire Map | ✅ Complete |
| Emergency Mode | ✅ Complete |
| Breathing Exercises | ✅ Complete |
| Daily Missions | ✅ Complete |
| Gamification (XP/Badges) | ✅ Complete |
| Auth & Premium Gating | ✅ Complete |
| Play Store Submission | ✅ Submitted |
| Closed Testing | 🔄 In Progress |
| Public Launch | ⏳ Pending |

---

## 📄 License

All rights reserved © 2026 Luna Maze.

---

**Luna Maze** · [lunamaze.dev@gmail.com](mailto:lunamaze.dev@gmail.com)
