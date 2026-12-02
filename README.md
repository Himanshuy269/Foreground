# Foreground Service Demo App

An Android application built with **Kotlin** and **Jetpack Compose** demonstrating how to implement and manage a Foreground Service on Android 14+ (API Level 34+).

## Features

- **Foreground Service**: Runs a persistent background service (`RunningService`) displaying an active notification.
- **Jetpack Compose UI**: Clean UI with start and stop controls.
- **Android 14+ (API 34+) Compliance**:
  - `android:foregroundServiceType="dataSync"` declared in `AndroidManifest.xml`.
  - Required foreground service permissions (`FOREGROUND_SERVICE` and `FOREGROUND_SERVICE_DATA_SYNC`).
  - Runtime notification permission handling (`POST_NOTIFICATIONS`).
- **Notification Channels**: Properly configured in `RunningApp` (`Application` class).

## Tech Stack

- **Language**: Kotlin
- **UI Framework**: Jetpack Compose + Material 3
- **Minimum SDK**: 29 (Android 10)
- **Target SDK**: 36
- **Compile SDK**: 37

## Project Structure

```
ForegroundService/
├── app/
│   ├── src/main/
│   │   ├── java/com/example/foregroundservice/
│   │   │   ├── MainActivity.kt        # Main screen UI & notification permission request
│   │   │   ├── RunningApp.kt          # App class setting up Notification Channel
│   │   │   └── RunningService.kt      # Foreground Service managing START/STOP actions
│   │   └── AndroidManifest.xml        # Service & permission manifest declarations
│   └── build.gradle.kts
└── README.md
```

## Getting Started

1. **Clone the Repository**:
   ```bash
   git clone <your-repository-url>
   cd ForegroundService
   ```

2. **Open in Android Studio**:
   Open Android Studio and choose **Open an Existing Project**, then select the project directory.

3. **Build & Run**:
   Sync project with Gradle files and launch on an Android emulator or physical device.
