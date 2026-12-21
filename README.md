<div align="center">

# 🏠 LifeHub

### Your whole life, one app

Schedule, finance, fitness, wellbeing and an AI assistant —
on the web and as a native Android app.

[![Stars](https://img.shields.io/github/stars/didohm/LifeHubApp?style=flat-square&color=6E40C9)](https://github.com/didohm/LifeHubApp/stargazers)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?style=flat-square&logo=capacitor&logoColor=white)

</div>

## ✨ Features

- **Schedule & finance** — appointments, medications, bills, tasks, birthdays, documents
- **Fitness** — walking sessions with GPS tracking (offline SQLite), workout programs, background tracking on Android
- **Wellbeing** — daily azkar (Adhkar) with streak tracking, health reminders
- **AI assistant** — in-app assistant behind a secure server-side proxy, with an offline fallback engine so it always answers
- **Native Android** — packaged with Capacitor, local notifications included

## 🔐 Security by design

The AI assistant never calls the model provider from the browser. The client
sends its Firebase ID token to a same-origin proxy, which verifies the token
server-side and forwards the prompt with a server-only key. API keys live in
runtime environment variables only and are never committed.

## 🛠️ Tech Stack

TanStack Start · React · TypeScript · Vite · Firebase · Capacitor (Android/iOS) · shadcn/ui

## 🏁 Getting Started

```bash
git clone https://github.com/didohm/LifeHubApp.git
cd LifeHubApp
cp .env.example .env   # Firebase config + server-only assistant key
npm install
npm run dev
```

Android build:

```bash
npm run sync:android
npm run apk:release
```

## 👤 Author

**Boumedien Himich** — AI Full-Stack Developer · [Portfolio](https://dido.framer.ai) · [GitHub](https://github.com/didohm)

*Focus. Discipline. Execution.*
