<div align="center">

# Routune

**Your Schedule. Your Sound. Automatically.**

An Android routine scheduler with automatic audio control based on your class schedule.

[![Latest release](https://img.shields.io/github/v/release/Nafis-CSE/Routune-Android?style=flat-square&label=release)](https://github.com/Nafis-CSE/Routune-Android/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Nafis-CSE/Routune-Android/total?style=flat-square)](https://github.com/Nafis-CSE/Routune-Android/releases)
![Platform](https://img.shields.io/badge/platform-Android%208.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)
![Offline](https://img.shields.io/badge/offline-no%20account%20needed-001E82?style=flat-square)

[Download APK](../../releases/latest) · [Report a bug](../../issues) · [All releases](../../releases)

</div>

---

## Screenshots

| Home | Weekly Timetable |
|:---:|:---:|
| <img src="screenshots/home.png" width="260" alt="Home screen of Routune"> | <img src="screenshots/timetable.png" width="260" alt="Weekly Timetable screen of Routune"> |
| **Today's Classes** | **More** |
| <img src="screenshots/today-classes.png" width="260" alt="Today's Classes screen of Routune"> | <img src="screenshots/more.png" width="260" alt="More menu of Routune"> |

## Features

- **Weekly routine management** - create, edit and review routines for every day of the week.
- **Subject and teacher management** - keep subjects and teachers in one place and reuse them in routines.
- **Automatic audio control** - when a class starts, Routune mutes ring, notification, alarm and media sound. When the class ends, it restores your previous sound mode and volumes.
- **Class dashboard notifications** - get a notification before and during a class.
- **Weekly timetable** - view all classes in one list or filter by day.
- **Today's Classes** - see only today's classes at a glance.
- **Text-based routine import** - import a routine by pasting text, with an optional built-in prompt for an external AI app.
- **Themes** - choose Light, Dark or System (follow device).

## Download

1. Open the [latest release](../../releases/latest).
2. Download the file `Routune-v<version>.apk`.
3. On your Android device, tap the file to install it. If Android asks, allow
   "Install unknown apps" for your browser or file manager.
4. Open **Routune** from the app drawer.

> The APK is signed with the release key. Updates must be installed over the same
> app (`com.smartclass.app`). Uninstalling the app removes all local data.

### Verify the download (optional)

Each release includes a `.sha256` file. To check the APK:

```bash
sha256sum -c Routune-v0.1.0.apk.sha256
```

Expected SHA-256 for `Routune-v0.1.0.apk`:

```text
d62422f508c57517a6e6c18b737881463e720fd0b067a6ab5c0e686e7502067c
```

## Setup

Routune works best after a short setup:

| Step | Where | Why |
|---|---|---|
| Allow notifications | More -> Audio Automation -> Notifications | Class dashboard notifications |
| Allow **Alarms & reminders** (exact alarms) | More -> Audio Automation -> Open exact alarm settings | Audio mutes and restores on time |
| Choose a theme | More -> Theme & Display | Light, Dark or follow system |

If exact alarms are not allowed, you can enable **Use inexact alarms**. Inexact
alarms can be delayed by the system, so audio may stay muted after a class ends.

## How to import a routine from text

Routune has no online service and no built-in AI. The import works with any AI
chat app you already use:

1. Open **Add Routine** (from Home or the Routines tab), then tap **Import Using AI**.
2. Copy the built-in prompt.
3. Paste the prompt and a photo or text of your timetable into your AI chat app.
4. If the timetable has more than one section (for example A/B), the prompt asks
   the AI to ask you which section you want.
5. Copy the AI's answer and paste it into Routune.
6. Check the preview, then save.

## Requirements

- Android 8.0 (API 24) or newer
- No account and no internet connection needed
- Package name: `com.smartclass.app`

## Limitations (v0.1.0)

- The UI is in English only.
- The text import does not call an AI service from the app. You need a separate AI chat app to convert a timetable image or PDF into text.
- A timetable with several sections (A/B, A1/B1, ...) is imported one section at a time. Routune does not merge sections.
- Audio automation needs the alarm permission and works best with exact alarms. Some phone makers block apps from changing sound settings in the background; check your battery settings if audio does not change.
- There is no cloud sync or backup. Data stays on the device only.
- This is the first public release (`0.1.0`). Expect changes in later versions.

## About this repository

This repository is for **APK distribution only**. It contains the README, release
notes and screenshots. It does not contain the app source code.

Found a problem? Please open an [issue](../../issues) and include your phone
model, Android version and the steps to reproduce it.

---

<div align="center">

Made with care for students who do not want to be interrupted in class.

</div>
