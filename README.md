<p align="center">
  <img src="assets/banner.svg" alt="Powermena" width="100%">
</p>

<p align="center">
  <a href="https://powermena.com/"><img src="https://img.shields.io/badge/Website-powermena.com-E11D48?style=for-the-badge" alt="Website"></a>
  <a href="https://apps.apple.com/app/id6834997443"><img src="https://img.shields.io/badge/App_Store-v1.1-111827?style=for-the-badge&logo=apple&logoColor=white" alt="App Store"></a>
  <a href="https://play.google.com/store/apps/details?id=com.devignlb.powermena"><img src="https://img.shields.io/badge/Google_Play-live-3DDC84?style=for-the-badge&logo=googleplay&logoColor=white" alt="Google Play"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React Native">
  <img src="https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white" alt="Expo">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Laravel_12-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Laravel 12">
  <img src="https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white" alt="MariaDB">
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
</p>

The working app for the creators, agents and owner of one TikTok LIVE creator agency, in Arabic and English. A creator sees their month, level, reports and reward estimate. The owner sees what needs a decision today. I designed it, built it and ship it at Devign LLC.

> [!NOTE]
> The source is private because it is client work. This page covers what the product does and how I build and release it.

<table align="center">
  <tr>
    <td align="center"><b>iOS + Android</b><br>both live</td>
    <td align="center"><b>Arabic first</b><br>full right-to-left</td>
    <td align="center"><b>3 kinds of user</b><br>creator, agent, owner</td>
    <td align="center"><b>Free</b><br>promises no result</td>
  </tr>
</table>

<p align="center">
  <img src="hero/hero.gif" width="260" alt="Short walkthrough of the app">
</p>

<p align="center">
  <img src="screens/01-creator-home.webp" width="23%" alt="Creator home with progress to the next level">
  <img src="screens/03-weekly-report.webp" width="23%" alt="Weekly performance report">
  <img src="screens/04-owner-today.webp" width="23%" alt="Owner view: Today">
  <img src="screens/05-owner-decide.webp" width="23%" alt="Owner view: Decide">
</p>

<p align="center"><sub>Screens from the public store listing. All data is demo data.</sub></p>

## What it does

- Creator home with diamonds so far, valid days, LIVE hours and progress to the next level.
- A rewards tab with an estimate in Egyptian pounds from the agency's own reward table. Payment happens outside the app.
- Levels and what each one asks for, weekly and monthly performance reports, and a suggested next step.
- Events and standings, announcements, polls, a rewards calculator and short guides.
- Messages with the team and agents. A creator can report a message or block a person, and reported messages are kept apart for staff.
- A violations view that shows account restrictions and the steps to appeal inside TikTok.
- An assistant on the sign-in screen that answers general questions with no account needed.
- Owner and agent screens: Today, Creators, Decide (recommendations, appeals and flagged items) and Agency.
- Sign-in with email, Apple, Google or TikTok.

## How it is built

```mermaid
flowchart LR
  T["TikTok figures<br/>read-only"] --> S["Backstage sync<br/>server-side reader"]
  S --> API
  APP["Mobile app<br/>creators, agents, owner"] --> API
  WEB["Web console<br/>roster, levels, rules, events, messages"] --> API
  API["Laravel 12 API<br/>role-based access"]
  API --> DB[("MariaDB")]
  API --> R[("Redis")]
  API --> AI["Opt-in AI coach and reports"]

  classDef client fill:#DBEAFE,stroke:#3B82F6,color:#0B1220
  classDef core fill:#DCFCE7,stroke:#22C55E,color:#0B1220
  classDef data fill:#FEF3C7,stroke:#D97706,color:#0B1220
  classDef ai fill:#F3E8FF,stroke:#A855F7,color:#0B1220
  classDef ext fill:#F1F5F9,stroke:#64748B,color:#0B1220
  class APP,WEB client
  class API,S core
  class DB,R data
  class AI ai
  class T ext
```

- **Arabic first.** Arabic is the default and the layout is fully right-to-left, with English alongside.
- **Per-agency reward rules.** Estimates come from the agency's own reward table, and the numbers are display figures only.
- **Role-based access.** Creators, agents and staff see different data, and agents only see the creators they look after.
- **Read-only data sync.** A server-side reader brings in the agency's TikTok figures, so the app never writes anything back to TikTok.
- **Reports, not payouts.** The app shows figures and estimates. No money moves through it.
- **An admin panel for the team.** The roster, levels, events, announcements, reward rules and messages are managed from a web console, so changes do not need a developer.
- **A dedicated server,** separate from my other apps.

## How I ship it

- The app is in both stores. iOS goes through TestFlight first, and the Android build is signed and uploaded to Google Play separately.
- Every over-the-air update goes to a testing channel first and is promoted only after a go-ahead. Each release has the previous update ready to republish.
- The update screen has an off switch, so a bad one can be disabled without a new release.
- Deployment, backend, console and mobile checks run before each release. Backend tests use a throwaway database and never touch a live one.

## AI features

Both are optional. A creator turns on the AI coach and reports only if they choose to, and the sign-in assistant answers general questions about TikTok LIVE and the agency.

<p align="center">
  <sub>Built by <a href="https://www.linkedin.com/in/jad-habli/">Jad Habli</a> · <a href="https://github.com/JHabli20">More work</a></sub>
</p>
