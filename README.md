<h1 align="center">Odak 🎯</h1>

<p align="center"><strong>A mobile focus timer and personal productivity tracker</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/React%20Native-0.81-20232A?logo=react&amp;logoColor=61DAFB" alt="React Native 0.81" />
  <img src="https://img.shields.io/badge/Expo-SDK%2054-303030?logo=expo&amp;logoColor=white" alt="Expo SDK 54" />
  <img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&amp;logoColor=white" alt="TypeScript 5.9" />
  <img src="https://img.shields.io/badge/Zustand-5-795548" alt="Zustand 5" />
  <img src="https://img.shields.io/badge/Storage-AsyncStorage-5865F2" alt="AsyncStorage" />
  <img src="https://img.shields.io/badge/Notifications-Notifee-64748B" alt="Notifee" />
</p>

Odak (Focus) is a Turkish-language mobile application for managing study and focus sessions, setting daily goals, and tracking productivity over time. It combines a stopwatch-style timer, locally stored session history, streak tracking, and daily and weekly summaries in a dark, minimal interface.

[Features](#features) · [Architecture](#architecture) · [Getting started](#getting-started) · [Limitations](#current-limitations)

## Screenshots

<div align="center">
  <img src="app_photo/1.jpeg" width="30%" valign="top" alt="Screenshot 1" />
  &nbsp;&nbsp;&nbsp;
  <img src="app_photo/2.jpeg" width="30%" valign="top" alt="Screenshot 2" />
  &nbsp;&nbsp;&nbsp;
  <img src="app_photo/3.jpeg" width="30%" valign="top" alt="Screenshot 3" />
</div>

## Features

| Feature | Description |
| --- | --- |
| Focus timer | Start, pause, resume, and finish stopwatch-style focus sessions with an animated circular timer. |
| Session history | Save completed sessions locally with start time, end time, duration, and an editable title. |
| Daily goals | Set a custom target in minutes or hours, or choose a preset from one to five hours. The default target is 180 minutes. |
| Streak tracking | Track current and longest streaks. A session lasting at least 10 minutes qualifies for a streak update. |
| Daily summary | Review total focus time, goal progress, average and longest session, and session history. |
| Weekly analytics | Explore the last seven days of activity through a bar chart, totals, daily averages, and goal completion. |
| Productivity insights | Generate Turkish feedback using rule-based comparisons of recorded focus durations. |
| Local persistence | Store session history, settings, and the active timer timestamp on the device with AsyncStorage. |
| Native timer notification | Notifee integration attempts to display an ongoing Android timer notification in compatible native builds. |

## Application flow

```text
Set daily goal
      |
      v
Start focus session --> Pause / Resume
      |                       |
      v                       |
Finish session <--------------+
      |
      v
Save duration and session history
      |
      +--> Update streak (eligible sessions)
      +--> Update daily summary
      +--> Update weekly analytics
```

### Main screens

| Screen | Route | Purpose |
| --- | --- | --- |
| Home | `/` | Focus timer, session controls, daily progress and streak overview. |
| Daily | `/daily` | Daily totals, goal settings, session statistics and editable history. |
| Weekly | `/weekly` | Seven-day activity chart, goal completion, best and least active days, and rule-based feedback. |

## Architecture

Odak is a client-side mobile application. Expo Router provides navigation, Zustand manages session and settings state, and AsyncStorage persists local data. Timer behavior is implemented in a dedicated React hook. No remote backend, database server, account system, or cloud synchronization is included in this repository.

```text
Expo Router screens
  |
  +-- Focus timer (useTimer)
  |     +-- Timestamp-based elapsed time
  |     +-- Active session timestamp (AsyncStorage)
  |     +-- Notifee native notification integration
  |
  +-- Zustand stores
  |     +-- sessionStore: session records and daily totals
  |     +-- settingsStore: goals and streak settings
  |     +-- AsyncStorage persistence
  |
  +-- Analytics utilities
        +-- Streak calculation
        +-- Weekly comparison feedback
        +-- Daily and weekly summaries in UI
```

### Timer and persistence

- The timer derives elapsed time from a start timestamp rather than simply counting interval ticks.
- The active-session start timestamp is saved locally and can be loaded when the timer is mounted again.
- Completed sessions and settings are serialized as JSON in AsyncStorage.
- Native Android notification code uses an ongoing chronometer and foreground-service integration. Notifee is conditionally loaded and skipped in Expo Go by the existing implementation.

### Streak and analytics logic

A completed session of at least 600 seconds is eligible for a streak update. The first eligible session starts a streak, a consecutive day increments it, and an eligible session after a missed day starts a new streak. Additional eligible sessions on the same date do not increase the streak count.

The weekly activity chart aggregates session durations over the most recent seven date buckets. The application also calculates weekly totals, averages, and progress toward seven times the daily goal. Insight messages are generated by local rules, not an AI or remote analytics service.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Mobile | React Native 0.81.5, React 19.1, Expo SDK 54 |
| Language | TypeScript 5.9 |
| Navigation | Expo Router 6 |
| State | Zustand 5 |
| Local storage | AsyncStorage 2.2 |
| Charts | React Native Gifted Charts |
| Animations | React Native Reanimated |
| Native notifications | Notifee 9 |
| UI | React Native SVG, Linear Gradient, Expo Vector Icons |
| Build configuration | Expo Application Services (EAS) |

## Getting started

### Requirements

- A supported Node.js version for Expo SDK 54 (Node.js 20.19 or newer is a suitable starting point).
- npm.
- For native builds: Android Studio and Android SDK, or Xcode on macOS for iOS.

### Install and start

```bash
git clone https://github.com/beytullahatasoy/odak.git
cd odak
npm ci
npx expo start
```

Expo Go can be used to explore compatible functionality; native dependencies may require a custom build. In particular, Notifee notifications are not available in Expo Go. Full device behavior should be checked using a native build.

### Native builds

```bash
# Android (with the local Android development environment configured)
npx expo run:android

# iOS (on macOS with Xcode configured)
npx expo run:ios
```

An `eas.json` file is included with development, preview and production build profiles. The Android preview profile specifies APK output. Native build prerequisites and permissions must be configured appropriately; the presence of a build profile does not guarantee a successful build or store publication.

See the [Expo development build documentation](https://docs.expo.dev/develop/development-builds/introduction/) and [Notifee Expo documentation](https://notifee.app/react-native/docs/installation#expo) for more information.

## Project structure

```text
odak/
├── app/
│   ├── (tabs)/
│   │   ├── index.tsx       # Focus timer and overview
│   │   ├── daily.tsx       # Daily summary and session history
│   │   ├── weekly.tsx      # Weekly analytics
│   │   └── _layout.tsx     # Tab navigation
│   └── _layout.tsx         # Application layout and initialization
├── app_photo/             # Original application screenshots
├── assets/                # Images, icons and fonts
├── components/            # Timer, goal sheet, session cards and shared UI
├── constants/             # Colors and theme
├── hooks/
│   └── useTimer.ts        # Timer state and native notification integration
├── store/
│   ├── sessionStore.ts    # Completed sessions and daily aggregates
│   └── settingsStore.ts   # Goals and streak settings
├── utils/
│   ├── storage.ts         # Local persistence
│   ├── streakLogic.ts     # Streak update rules
│   └── insights.ts        # Rule-based weekly comparison
├── docs/                  # Project documentation and sprint plan
├── app.json               # Expo configuration
├── eas.json               # EAS build profiles
└── package.json           # Dependencies and scripts
```

## Current limitations

- Session data and settings are stored locally; there is no account-based backup or multi-device synchronization.
- AsyncStorage persistence is not encrypted storage.
- Native notification behavior requires a compatible build and platform permissions. Background execution and timer recovery across lifecycle changes have not been established by an automated test suite in this repository.
- The active-session timestamp does not separately persist paused state; a restored session may not reflect a previous pause.
- Daily totals and streak date keys use UTC-based ISO dates, so date boundaries may differ from the user's local calendar.
- Weekly insights use local rule-based calculations. The current UI also contains illustrative metrics that should not be interpreted as validated productivity measurements.

## Project documentation

- [Project and technical report](docs/report1.md)
- [Sprint plan](docs/report2.md)

The reports document the project's design and planning. This README describes the current source implementation rather than treating planned features as completed.
