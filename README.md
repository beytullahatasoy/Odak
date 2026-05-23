# Odak 🎯

Odak (Focus) is a modern, user-friendly mobile application designed to help users track their focus sessions, set daily goals, and boost their productivity. It is built using React Native and Expo.

## 📱 Screenshots

<div align="center">
  <img src="app_photo/1.jpeg" width="30%" valign="top" alt="Screenshot 1" />
  &nbsp;&nbsp;&nbsp;
  <img src="app_photo/2.jpeg" width="30%" valign="top" alt="Screenshot 2" />
  &nbsp;&nbsp;&nbsp;
  <img src="app_photo/3.jpeg" width="30%" valign="top" alt="Screenshot 3" />
</div>

## 🚀 Features

- **Timer & Focus Sessions:** Start, stop, and track your focus sessions. You can add custom titles for each session.
- **Daily Goals:** Set a daily focus goal (e.g., 180 minutes) and see your progress in real-time.
- **Streak Tracking:** Build your streak by studying consistently every day. Keep your motivation high by tracking your current and longest streaks.
- **Detailed Statistics:** Analyze your study hours in detail through charts on a daily and weekly basis.
- **Local Storage:** All your data is securely stored on your device using AsyncStorage.
- **Background Notifications:** Get notified about your sessions and goals.
- **Modern UI:** Enhanced user experience with smooth animations, gradient colors, and sleek icons.

## 🛠 Tech Stack

The following modern technologies and libraries were used to build this project:

- **Framework:** React Native, Expo, Expo Router
- **State Management:** Zustand
- **Storage:** `@react-native-async-storage/async-storage`
- **Charts & Data Visualization:** `react-native-gifted-charts`
- **Notifications:** `@notifee/react-native`
- **Animations:** `react-native-reanimated`
- **Design & UI:** `react-native-linear-gradient`, `@expo/vector-icons`
- **Language:** TypeScript

## 📂 Project Structure

```text
Odak/
├── app/                  # Expo Router pages (App screens)
│   ├── (tabs)/           # Tab navigators (Home, Daily, Weekly)
│   └── _layout.tsx       # Main layout template
├── app photo/            # Application screenshots
├── assets/               # Images, fonts, and icons
├── components/           # Reusable UI components (e.g., Timer, Charts)
├── constants/            # Constants (Color palettes, themes, settings)
├── hooks/                # Custom React Hooks
├── store/                # Zustand state management (sessionStore, settingsStore)
├── utils/                # Helper functions and AsyncStorage operations
├── app.json              # Expo configuration file
└── package.json          # Project dependencies and scripts
```

## ⚙️ Installation & Running Locally

Follow these steps to run the project on your local machine:

### Prerequisites

- Node.js (Latest LTS version recommended)
- npm, yarn, or pnpm
- Expo CLI
- Xcode for iOS (Mac users), Android Studio for Android emulator, or the "Expo Go" app for physical device testing.

### Steps

1. **Clone or download the repository:**

   ```bash
   git clone <repo-url>
   cd Odak
   ```

2. **Install dependencies:**

   ```bash
   npm install
   # or
   yarn install
   ```

3. **Start the application:**

   ```bash
   npx expo start
   ```

4. **Running:**
   - Scan the QR code that appears in the terminal with the **Expo Go** app on your phone to test the app on your device.
   - Press `i` for the iOS emulator, or `a` for the Android emulator in the terminal.

## 🤝 Contributing

If you want to contribute to the project, please open an _Issue_ to discuss the changes you want to make before submitting a _Pull Request_.

## 📝 License

This project is licensed under the [MIT License](LICENSE). See the license file for more information.
