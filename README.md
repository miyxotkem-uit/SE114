<!-- HEADER BANNER -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:4527A0,100:00BCD4&height=200&section=header&text=📞%20CallingApp&fontSize=55&fontColor=ffffff&desc=Real-Time%20Group%20Chat%20and%20Voice-Video%20Calling%20for%20Android&descAlignY=75" width="100%" alt="CallingApp banner" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Course-SE114-0A66C2?style=for-the-badge" alt="Course SE114" />
  <img src="https://img.shields.io/badge/UIT-VNU--HCM-003B73?style=for-the-badge" alt="UIT" />
  <img src="https://img.shields.io/badge/Android-API%2032%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android API 32+" />
  <img src="https://img.shields.io/badge/Java-17-007396?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 17" />
  <img src="https://img.shields.io/badge/Calls-Agora%20RTC-099DFD?style=for-the-badge&logo=webrtc&logoColor=white" alt="Agora" />
  <img src="https://img.shields.io/badge/Backend-Firebase%20%2B%20Express-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase + Express" />
</p>

<p align="center">
  <b>A community app with servers, channels, rich chat, posts and group voice/video calls with screen sharing.</b>
</p>

---

## 📑 Table of Contents

- [📖 Overview](#-overview)
- [✨ Key Features](#-key-features)
- [🏛️ System Architecture](#️-system-architecture)
- [🛠️ Technology Stack](#️-technology-stack)
- [📂 Project Structure](#-project-structure)
- [🚀 Getting Started](#-getting-started)
- [🧪 Testing](#-testing)
- [📄 Documentation](#-documentation)
- [⚠️ Known Limitations](#️-known-limitations)
- [👨‍💻 Team](#-team)
- [🙏 Acknowledgements](#-acknowledgements)
- [📜 License](#-license)

---

## 📖 Overview

**CallingApp** is a real-time group communication app for Android. Users create servers, organise them into chat and post channels, message each other with replies, mentions and media, and jump into group voice/video calls. The Android client uses **Firebase** for data, auth and push, **Agora RTC** for calls and **Cloudinary** for media, with a small **Node.js/Express** backend that issues Agora tokens and signs Cloudinary uploads.

| | |
| :--- | :--- |
| **Course** | SE114 — Introduction to Mobile App Development (Nhập môn Ứng dụng Di động) |
| **University** | University of Information Technology (UIT), VNU-HCM |
| **Type** | Team course project (4 members) |
| **Timeline** | February – June 2026 |
| **Status** | ✅ Completed |

---

## ✨ Key Features

### 🗂️ Servers & Channels
- Create servers, add members and manage settings (`CreateServerDialog`, `AddServerMemberDialog`, `ServerFragment`).
- Chat channels and post (feed) channels inside each server; join via bottom sheet or QR code.

### 💬 Chat
- Real-time messaging with offline cache in Room (`AppDatabase`, `MessageDao`, `CachedMessage`).
- Replies, @mentions with autocomplete (`MentionAdapter`), reactions, pinned messages, in-chat search and message reminders (`ReminderReceiver`).
- Chat info tabs for members, shared files, shared links and media grid (`ChatInfoPagerAdapter`, `SharedFilesFragment`, `MediaGridFragment`).
- Voice messages with waveform playback (`AudioPlayerManager`); in-app image, video and document viewers.

### 📞 Voice & Video Calls
- Group calls on Agora RTC (`VoiceCallRepository`, `CallActivity`, `VoiceCallFragment`) kept alive by `CallForegroundService`.
- Incoming-call screen (`IncomingCallActivity`), mute, camera toggle/switch, **virtual background** and **screen sharing** (`MyScreenShareService`).

### 🧑‍🤝‍🧑 Social
- Friends, profiles and profile editing (`friend` feature).
- Posts with comments in post channels (`post` feature).
- Home with direct messages and a notifications tab (`home` feature).

### 🔔 Notifications & Personalisation
- Push notifications via FCM (`MyFirebaseMessagingService`, `NotificationActionReceiver`), network status monitor (`NetworkMonitor`).
- Light/dark theme and custom chat wallpapers (`ThemeHelper`).

---

## 🏛️ System Architecture

**MVVM + Repository**, organised **by feature**, in a **multi-module Gradle** build.

```mermaid
flowchart LR
    subgraph Android["Android app (Java, MVVM)"]
        UI["Fragments / Activities"] --> VM["ViewModels"] --> R["Repositories"]
    end
    R --> FB[("Firebase<br/>Firestore · Realtime DB · Auth · FCM")]
    R --> ROOM[("Room cache")]
    R -- "Retrofit" --> BE["calling-app-backend<br/>Node.js / Express"]
    BE --> AG["Agora token"]
    BE --> CL["Cloudinary"]
    R -- "RTC SDK" --> AGR["Agora RTC"]
```

1. **`app`:** UI, ViewModels and repositories per feature — `auth`, `call`, `chat`, `friend`, `home`, `post`, `server` — plus shared `core` (services, viewers, utils).
2. **`core/model`:** shared domain models (`User`, `Server`, `ChatChannel`, `Message`, `Post`, …).
3. **`core/network`:** `ApiClient` and `BackendService` (Retrofit) for the Express backend.
4. **`core/di`:** Hilt modules wiring dependencies.
5. **`calling-app-backend`:** Express server with `agora` and `cloudinary` modules, protected by a Firebase auth middleware.

---

## 🛠️ Technology Stack

| Component | Technology | Notes |
| :--- | :--- | :--- |
| **Language** | `Java 17` | All Android modules |
| **Android SDK** | `minSdk 32` · `targetSdk 36` | Gradle Kotlin DSL + version catalog |
| **DI** | `Dagger Hilt` | `core/di` |
| **Local cache** | `Room` | Offline messages |
| **Networking** | `Retrofit 2` + `Gson` | Calls to the backend |
| **Calls** | `Agora RTC 4.6.3` (full SDK + virtual background) | Voice, video, screen share |
| **Cloud** | `Firebase` Firestore · Realtime DB · Auth · FCM | Rules in `firestore.rules`, `database.rules.json` |
| **Media** | `Cloudinary` · `Glide` · `Lottie` | Uploads, image loading, animations |
| **Backend** | `Node.js` · `Express 5` · `firebase-admin` · `agora-access-token` | `calling-app-backend/` |
| **IDE** | `Android Studio` | — |

---

## 📂 Project Structure

```text
SE114/
├── app/                              # Android application module
│   ├── src/main/java/.../features/   # auth, call, chat, friend, home, post, server
│   ├── src/main/java/.../core/       # services, utils, viewers, di
│   └── google-services.json          # Firebase config (replace with yours)
├── core/
│   ├── model/                        # shared models
│   ├── network/                      # ApiClient, BackendService
│   └── di/                           # Hilt modules
├── calling-app-backend/              # Express backend
│   ├── modules/agora/                # token endpoints
│   ├── modules/cloudinary/           # upload endpoints
│   ├── middlewares/auth.js           # Firebase ID-token check
│   └── .env.example
├── firestore.rules · database.rules.json
└── gradle/libs.versions.toml         # version catalog
```

---

## 🚀 Getting Started

### Prerequisites
- **Android Studio** (recent stable) with **JDK 17**
- A device or emulator on **Android 12L (API 32)** or newer
- A **Firebase** project (Auth, Firestore, Realtime Database, Cloud Messaging)
- An **Agora** project (App ID + App Certificate) and a **Cloudinary** account
- **Node.js** 18+

### 1. Clone
```bash
git clone https://github.com/miyxotkem/SE114.git
cd SE114
```

### 2. Firebase
- Replace `app/google-services.json` with the one from your Firebase project.
- Deploy `firestore.rules` and `database.rules.json`.

### 3. Backend
```bash
cd calling-app-backend
cp .env.example .env    # PORT, AGORA_APP_ID, AGORA_APP_CERTIFICATE, CLOUDINARY_*
npm install
node index.js           # http://localhost:3000 by default
```
Routes: `/api/agora/*` and `/api/cloudinary/*` (also under `/api/v1/`). Place your Firebase service-account key at `calling-app-backend/serviceAccountKey.json` (read by `config/firebase.js`); requests must carry a Firebase ID token (`Authorization: Bearer …`).

### 4. Android app
Point the base URL in `core/network/.../ApiClient.java` at your backend, open the project root in Android Studio, let Gradle sync and press **Run**.

---

## 🧪 Testing

Only the default Android test scaffolding is present (`ExampleInstrumentedTest`). Features were tested manually on devices; use cases and test scenarios are in the project report.

---

## 📄 Documentation

| Document | Path |
| :--- | :--- |
| Firestore security rules | [`firestore.rules`](firestore.rules) |
| Realtime Database rules | [`database.rules.json`](database.rules.json) |
| Backend env template | [`calling-app-backend/.env.example`](calling-app-backend/.env.example) |
| Project report (Vietnamese) | Kept in the SE361 repo: [`Bao_cao_CallingApp_FINAL_v11.docx`](https://github.com/miyxotkem/SE361/blob/main/Bao_cao_CallingApp_FINAL_v11.docx) |

---

## ⚠️ Known Limitations

- Requires Android 12L (API 32) or newer.
- Calls depend on the backend being reachable to fetch Agora tokens.
- No automated tests beyond the template.

---

## 👨‍💻 Team

<table>
  <tr>
    <td align="center"><a href="https://github.com/nha-blip"><img src="https://github.com/nha-blip.png" width="90" alt="Võ Tấn Nhã" /><br /><b>Võ Tấn Nhã</b></a><br /><sub>Developer</sub></td>
    <td align="center"><a href="https://github.com/miyxotkem"><img src="https://github.com/miyxotkem.png" width="90" alt="Hồ Thịnh Phát" /><br /><b>Hồ Thịnh Phát</b></a><br /><sub>Developer</sub></td>
    <td align="center"><a href="https://github.com/PeterBrr"><img src="https://github.com/PeterBrr.png" width="90" alt="Đinh Quang Nhật" /><br /><b>Đinh Quang Nhật</b></a><br /><sub>Developer</sub></td>
    <td align="center"><a href="https://github.com/innguyen"><img src="https://github.com/innguyen.png" width="90" alt="Bùi Trần Trọng Nguyên" /><br /><b>Bùi Trần Trọng Nguyên</b></a><br /><sub>Developer</sub></td>
  </tr>
</table>

---

## 🙏 Acknowledgements

- **Nguyễn Tấn Toàn** — instructor of SE114, UIT.

---

## 📜 License

This is an academic project developed for **SE114** at UIT. No open-source license has been granted: all rights reserved by the authors. Please contact the team before reusing the code.

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:4527A0,100:00BCD4&height=100&section=footer" width="100%" alt="footer" />
</p>
