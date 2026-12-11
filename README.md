<p align="center">
  <img src="assets/banner.svg" width="100%" alt="CallingApp — group chat and voice/video calls for Android" />
</p>

<p align="center">
  <a href="#overview">Overview</a> &nbsp;·&nbsp;
  <a href="#highlights">Highlights</a> &nbsp;·&nbsp;
  <a href="#architecture">Architecture</a> &nbsp;·&nbsp;
  <a href="#getting-started">Getting started</a> &nbsp;·&nbsp;
  <a href="#documentation">Docs</a> &nbsp;·&nbsp;
  <a href="#team">Team</a>
</p>

<br />

## Overview

CallingApp is a real-time group communication app for Android. People create servers, split them into chat and post channels, message each other with replies, mentions and media, and jump into group voice or video calls with screen sharing. The app runs on **Firebase** for data, sign-in and push, **Agora RTC** for calls and **Cloudinary** for media, with a small **Express** backend that issues call tokens and signs uploads.

| Course | Lecturer | Team | Timeline | Status |
| :-- | :-- | :-- | :-- | :-- |
| SE114 · Introduction to Mobile App Development (Nhập môn ứng dụng di động) · UIT, VNU-HCM | M.Sc. Nguyễn Tấn Toàn | 4 members | Feb – Jun 2026 | Completed |

## Highlights

<table>
  <tr>
    <td width="33%" valign="top">
      <b>Servers & channels</b><br />
      <sub>Create servers, invite members, organise chat and post channels and join through an invite sheet.</sub>
    </td>
    <td width="33%" valign="top">
      <b>Rich chat</b><br />
      <sub>Replies, @mentions, reactions, pins, in-chat search, voice messages, reminders and an offline Room cache.</sub>
    </td>
    <td width="33%" valign="top">
      <b>Group calls</b><br />
      <sub>Agora voice/video with mute, camera switch, virtual background and screen sharing.</sub>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <b>Social feed</b><br />
      <sub>Friends, profiles, posts and comments inside each server's post channels.</sub>
    </td>
    <td valign="top">
      <b>Push notifications</b><br />
      <sub>FCM for messages and incoming calls, with quick actions from the notification.</sub>
    </td>
    <td valign="top">
      <b>Personal touch</b><br />
      <sub>Light and dark themes plus custom chat wallpapers.</sub>
    </td>
  </tr>
</table>

## Architecture

```mermaid
flowchart LR
    subgraph App["Android app · MVVM"]
        UI["Fragments"] --> VM["ViewModels"] --> R["Repositories"]
    end
    R --> FB[("Firebase<br/>Firestore · Realtime DB · Auth · FCM")]
    R --> RM[("Room cache")]
    R -- "Retrofit" --> BE["Express backend"]
    BE --> X["Agora tokens · Cloudinary signing"]
    R -- "RTC SDK" --> AG["Agora RTC"]
```

The app is organised **by feature** — `auth`, `call`, `chat`, `friend`, `home`, `post`, `server` — each with its own UI, ViewModel and repository, in a multi-module Gradle build: `app`, `core/model`, `core/network` and `core/di` (Hilt). The backend checks Firebase ID tokens before handing out Agora tokens or Cloudinary signatures.

<details open>
<summary><b>Tech stack</b></summary>
<br />

| Layer | Technology |
| :-- | :-- |
| App | Java 17 · Android `minSdk 32` / `targetSdk 36` · Gradle Kotlin DSL |
| Architecture | MVVM · Dagger Hilt · Room |
| Networking | Retrofit 2 · Gson |
| Calls | Agora RTC 4.6.3 + virtual background |
| Cloud | Firebase Firestore · Realtime DB · Auth · FCM |
| Media | Cloudinary · Glide · Lottie |
| Backend | Node.js · Express 5 · firebase-admin · agora-access-token |

</details>

<details open>
<summary><b>Project structure</b></summary>
<br />

```text
SE114/
├── app/                         Android app: features/ (auth, call, chat, …) and core/
├── core/
│   ├── model/                   shared models
│   ├── network/                 ApiClient, BackendService
│   └── di/                      Hilt modules
├── calling-app-backend/         Express: modules/agora, modules/cloudinary, middlewares/auth.js
├── firestore.rules · database.rules.json
└── gradle/libs.versions.toml
```

</details>

## Getting started

You need **Android Studio** with **JDK 17**, a device on **Android 12L (API 32)+**, **Node.js 18+**, plus a **Firebase** project, an **Agora** project and a **Cloudinary** account.

**1 · Clone**

```bash
git clone https://github.com/miyxotkem/SE114.git
cd SE114
```

**2 · Firebase** — replace `app/google-services.json` with your project's file and deploy `firestore.rules` and `database.rules.json`.

**3 · Backend**

```bash
cd calling-app-backend
cp .env.example .env          # PORT, AGORA_APP_ID, AGORA_APP_CERTIFICATE, CLOUDINARY_*
npm install
node index.js                 # http://localhost:3000
```

Put your Firebase service-account key at `calling-app-backend/serviceAccountKey.json`.

**4 · App** — the app calls `http://10.0.2.2:3000/` by default (your computer, as seen from the Android emulator). On a real device, change that default in `ApiClient.getBaseUrl()` (`core/network`). Then open the project in Android Studio and press **Run**.

### Tests

Only the default instrumented-test scaffold is present; features were tested by hand on real devices. Use cases and test scenarios are in the project report.

## Documentation

- **[Project report](https://github.com/miyxotkem/SE361/blob/main/Bao_cao_CallingApp_FINAL_v11.docx)** — use cases, design and testing *(Vietnamese; stored in the SE361 repo)*
- **[Firestore rules](firestore.rules)** · **[Realtime Database rules](database.rules.json)**
- **[Backend env template](calling-app-backend/.env.example)**

## Team

<table>
  <tr>
    <td align="center" width="120"><a href="https://github.com/nha-blip"><img src="https://github.com/nha-blip.png" width="72" alt="" /><br /><sub><b>Võ Tấn Nhã</b></sub></a></td>
    <td align="center" width="120"><a href="https://github.com/miyxotkem"><img src="https://github.com/miyxotkem.png" width="72" alt="" /><br /><sub><b>Hồ Thịnh Phát</b></sub></a></td>
    <td align="center" width="120"><a href="https://github.com/PeterBrr"><img src="https://github.com/PeterBrr.png" width="72" alt="" /><br /><sub><b>Đinh Quang Nhật</b></sub></a></td>
    <td align="center" width="120"><a href="https://github.com/innguyen"><img src="https://github.com/innguyen.png" width="72" alt="" /><br /><sub><b>Bùi Trần Trọng Nguyên</b></sub></a></td>
  </tr>
</table>

<sub>Built for SE114 at the University of Information Technology, VNU-HCM. Academic project — no open-source license is granted; all rights reserved by the authors.</sub>
