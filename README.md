# SpeedSage – Real-Time Speed Tracker App

SpeedSage is a professional mobile application built with **React Native** that allows users to track their real-time speed, record driving sessions, view detailed statistics, and manage session history with a clean and intuitive user interface.

The app focuses on **accuracy, performance, and usability**, while working reliably in both online and offline scenarios.

[![Google Play Store](https://img.shields.io/badge/Google%20Play-Download-blue?logo=google-play)](https://play.google.com/store/apps/details?id=xcodes.website.screenlight)

## 📱 Application Screenshots

<p align="center">
  <img src="Screenshots/en/en-1.png" alt="Speed Screen" width="130" />
  <img src="Screenshots/en/en-2.png" alt="History Screen" width="130" />
  <img src="Screenshots/en/en-3.png" alt="Session Details Screen" width="130" />
  <img src="Screenshots/en/en-4.png" alt="Settings Screen" width="130" />
  <img src="Screenshots/en/en-5.png" alt="Splash Screen" width="130" />
</p>

---

## ✨ Features

- 🚀 **Real-Time Speed Tracking**

  - Live speed display using device GPS
  - Smooth animated speedometer gauge
  - Instant updates with GPS quality feedback

- 📊 **Live Speed Charts**

  - Real-time speed visualization during recording
  - Dynamic charts that reflect speed changes over time

- 🕒 **Session Recording**

  - Start and stop speed tracking sessions
  - Automatic calculation of:
    - Minimum speed
    - Maximum speed
    - Average speed
    - Session duration

- 🗂 **Session History**

  - Automatically saved sessions
  - Organized history list (latest first)
  - Detailed session view with statistics and charts

- 🌍 **GPS-Based Tracking**

  - Continuous GPS sampling during sessions
  - Accurate distance and movement calculations
  - Graceful handling of weak or lost GPS signals

- 🌐 **Multi-Language Support**

  - English & Arabic
  - Full RTL support for Arabic
  - Language persistence across app restarts

- ⚙️ **Settings Screen**

  - Language selection
  - App sharing options

- 📶 **Offline Support**

  - App works without internet
  - Speed tracking remains functional
  - Stored data accessible offline

- 🧠 **Smart Permission Handling**
  - Inline GPS and location permission management
  - Clear user feedback for missing or disabled permissions

---

## 📁 Project Structure

The project follows a modular architecture for high maintainability and scalability:

```text
src
├── assets          # Static assets (images, icons, fonts)
├── components      # Reusable UI components (Common, Charts, Speedometer)
├── config          # Application configuration (Themes, Language settings)
├── context         # Global state management via React Context
├── hooks           # Custom React hooks for logic reuse
├── i18n            # Localization files and configuration
├── navigation      # Root and Stack navigation definitions
├── screens         # Feature-based screens (Speed, History, Settings, Splash)
│   ├── history     # Session history list and detailed session view
│   ├── settings    # Language and app preferences
│   ├── speed       # Main tracking dashboard and recording logic
│   └── splash      # Animated entry screen
├── services        # Core logic (SQLite Database, GPS Service, Session Logic)
├── types           # Type definitions for session data
└── utils           # Helper functions (Date formatting, Geo-calculations)
```

---

## 📱 Screens Overview

- **Splash Screen**

  - Animated app launch screen

- **Speed Screen**

  - Live speedometer
  - Recording controls
  - Speed statistics and charts

- **History Screen**

  - List of recorded sessions
  - Summary statistics
  - Load-more pagination

- **Session Details Screen**

  - Full session statistics
  - Speed chart visualization
  - Session metadata

- **Settings Screen**
  - Language switching
  - App sharing options

---

## 🌟 Key Features

- **Real-Time Speedometer:** Highly responsive gauge (0-240 km/h) with smooth SVG animations.
- **Live Performance Charting:** Real-time visualization of your speed fluctuations during active sessions.
- **Intelligent Session Recording:** Automatically tracks minimum, maximum, and average speeds, along with duration and GPS samples.
- **Comprehensive History:** A detailed log of all previous sessions with overall statistics and "load more" pagination.
- **Visual Session Insights:** Detailed view for every session featuring downsampled charts for performance and clarity.
- **Full Session Sharing:** Generate and share high-resolution screenshots of your session details directly to social platforms.
- **Smart Permissions Management:** Inline GPS and Location service validation with real-time status indicators.
- **Multilingual & RTL Support:** Fully localized in English and Arabic with persistent layout settings.
- **Offline Resilience:** Full functionality for viewing history and settings even without an internet connection.

## 🛠️ Technology Stack

- **Framework:** [React Native](https://reactnative.dev/) (v0.83.1)
- **Navigation:** [React Navigation](https://reactnavigation.org/) (Native Stack)
- **Data Visualization:** [React Native Chart Kit](https://github.com/indiespirit/react-native-chart-kit)
- **Storage:** [SQLite](https://github.com/margelo/react-native-quick-sqlite) (Local session persistence)
- **Geolocation:** [@react-native-community/geolocation](https://github.com/react-native-geolocation/react-native-geolocation)
- **Graphics:** [React Native SVG](https://github.com/software-mansion/react-native-svg)
- **Sharing:** [React Native View Shot](https://github.com/gre/react-native-view-shot) & Native Share API
- **Internationalization:** [i18next](https://www.i18next.com/)

---

## 🎯 Design Principles

- Clean and minimal UI
- Performance-first architecture
- Offline-first data handling
- Clear user feedback and states
- Scalable and maintainable project structure

---

## 📦 Data Handling

- All sessions are stored locally on the device
- No cloud sync or user accounts
- User data remains private and fully offline

---

## 🚧 Current Status

| Feature               | Status         |
| --------------------- | -------------- |
| Speed Tracking        | ✅ Completed   |
| Session History       | ✅ Completed   |
| Statistics & Charts   | ✅ Completed   |
| Multi-language (i18n) | ✅ Completed   |
| Offline Support       | ✅ Completed   |
| Route Map Display     | ⏳ In Progress |
