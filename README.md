<div align="center">

# 💊 MedCare

**An Android medication reminder for elderly users: schedule doses, get alarms that ring even on the lock screen, and track weekly adherence and pill stock.**

![Kotlin](https://img.shields.io/badge/kotlin-%237F52FF.svg?style=flat&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=flat&logo=jetpackcompose&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)

</div>

> Visual Programming final project (Semester 3) at **Universitas Ciputra Surabaya** · Sep 2025 – Jan 2026 · Team of 3
>
> Backend API: **[MedCare_Backend](https://github.com/WesleyGoey/MedCare_Backend)**

## Overview

Older adults who take several medicines a day easily miss a dose or run out of pills. MedCare lets them register their medicines, set reminder times, and confirm each dose from an alarm. The app then shows how consistent they were this week and warns them before a medicine runs out.

## Features

- **Home**: today's schedule, the next dose, and low-stock warnings ("Only 3 pills left")
- **Medicines**: add, edit, and delete medicines with type, dosage, stock, minimum stock, and notes
- **Reminders**: one schedule can have several times a day, starting from a chosen date
- **Alarms**: exact alarms that work in Doze mode, a full-screen alarm over the lock screen with the alarm sound, a notification with a **Taken** action, and automatic rescheduling after the phone restarts
- **Dose history**: mark as taken, undo, or skip; weekly compliance (Mon–Sun) and recent activity
- **Account**: register, log in, edit profile, alarm and notification settings

## Tech Stack

| | |
| --- | --- |
| Language | Kotlin |
| UI | Jetpack Compose, Material 3, Navigation Compose |
| Architecture | MVVM with repositories and a manual DI container |
| Networking | Retrofit, OkHttp, Gson |
| Storage | SharedPreferences (session token) |
| Background | AlarmManager, BroadcastReceivers, notifications |
| Min / target SDK | 28 (Android 9) / 36 |

## Architecture

```text
app/src/main/java/com/wesley/medcare/
├── ui/
│   ├── view/        # Compose screens: Home, Medicine, Schedule, History, Profile, Login/Register
│   ├── viewmodel/   # State and business logic per feature
│   ├── route/       # Navigation graph
│   └── theme/       # Colors and typography
└── data/
    ├── service/     # Retrofit API interfaces
    ├── repository/  # Data access used by the ViewModels
    ├── dto/         # API request and response models
    ├── alarm/       # Alarm scheduling, notifications, boot and action receivers
    └── container/   # AppContainer: Retrofit setup and dependencies
```

## Getting Started

Requires Android Studio and a running [MedCare_Backend](https://github.com/WesleyGoey/MedCare_Backend).

1. Clone and open the project in Android Studio:
   ```bash
   git clone https://github.com/WesleyGoey/MedCare_Frontend.git
   ```
2. Point the app to your backend in `data/container/AppContainer.kt`:
   ```kotlin
   const val ROOT_URL = "http://10.0.2.2:3000" // Android emulator → backend on your computer
   ```
   On a physical device, use your computer's local IP address instead.
3. Sync Gradle and run the app on a device or emulator with Android 9 or newer.
4. Allow notifications (and exact alarms on Android 12+) so reminders can ring on time.

## Team

| Member | Contributions |
| --- | --- |
| [@WesleyGoey](https://github.com/WesleyGoey) | Medicine screens, ViewModels and repositories, navigation, DI container, alarm notifications, register and profile screens |
| [@nikiwoi](https://github.com/nikiwoi) | Schedule and reminder screens, API models |
| [@FnJy-82](https://github.com/FnJy-82) | History screen and its ViewModel |
