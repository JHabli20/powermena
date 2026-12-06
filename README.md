# Powermena

The working app for the creators, agents and team of one creator agency, in Arabic and English. I designed, built and ship it at Devign LLC.

**At a glance**

- **What it is:** a creator sees their month, level, reports and reward estimate. The owner sees what needs a decision today.
- **Who uses it:** creators, agents who look after them, and the agency owner and staff. Anyone 18 or older can create an account, then applies or accepts an invitation. The team confirms them before their own figures show.
- **Stack:** React Native with Expo, TypeScript, Laravel 12, MariaDB, Redis, Docker, and a React web console.
- **Languages:** Arabic (default, full right-to-left layout) and English.
- **Links:** [Website](https://powermena.com/) | [App Store](https://apps.apple.com/app/id6834997443) | [Google Play](https://play.google.com/store/apps/details?id=com.devignlb.powermena)

![Short demo of the app](hero/hero.gif)

<p>
<img src="screens/01-creator-home.png" width="23%" alt="screen 1">
<img src="screens/03-weekly-report.png" width="23%" alt="screen 2">
<img src="screens/04-owner-today.png" width="23%" alt="screen 3">
<img src="screens/05-owner-decide.png" width="23%" alt="screen 4">
</p>

Screenshots are from the public store listing. All data shown is demo data.

## What I built

- Creator home: diamonds so far, valid days, LIVE hours and progress to the next level.
- Rewards tab with an estimate in Egyptian pounds from the agency's own reward table. Payment happens outside the app.
- Levels and what each one asks for.
- Weekly and monthly performance reports with a suggested next step.
- Events and standings, announcements and polls, a rewards calculator and short guides.
- Messages with the team and agents, with report a message and block a person. Reported messages are kept apart for staff.
- A violations view that shows account restrictions and the steps to appeal inside TikTok.
- An assistant on the sign-in screen that answers general questions, with no account needed.
- Owner and agent screens: Today, Creators, Decide (recommendations, appeals and flagged items) and Agency.
- Sign-in with email, Apple, Google or TikTok, and account deletion in the app or on the website.
- The app is free, sells nothing and promises no result or amount.

## Key technical decisions

- **Arabic first.** Arabic is the default and the layout is fully right-to-left, with English alongside.
- **Per-agency reward rules.** Estimates come from the agency's own reward table. The numbers are display figures only.
- **Role-based access.** Creators, agents and staff see different data. Agents see the creators they look after.
- **Backstage data sync.** A server-side reader brings in the agency's TikTok figures read-only, so the app never writes anything back to TikTok.
- **Reports, not payouts.** The app shows figures and estimates. No money moves through it.
- **Own admin panel.** The team runs the roster, levels, events, announcements, reward rules and messages from a web console, so changes do not need a developer.
- **Account deletion and privacy.** Delete account is in the app and on the website, and the store listing states what the app does and does not do.
- **A dedicated server.** The app runs on its own server, separate from my other apps.

## How I ship safely

- **Store releases.** The app is in both stores. iOS goes through TestFlight first, and the Android build is signed and uploaded to Google Play separately.
- **Over-the-air updates with a rollback.** Every update is published to a testing channel first and promoted only after a go-ahead. Each release has the previous update ready to republish.
- **An off switch for the update screen**, so a bad update screen can be disabled without a new release.
- **Release checks.** Deployment, backend, console and mobile checks run by hand before each release. Backend tests use a throwaway database and never touch a live one.

## AI features

- **Optional AI coach and reports,** which a creator turns on only if they choose to.
- **Assistant on the sign-in screen** for general questions about TikTok LIVE and the agency.

The AI model provider varies by app.

## Links

| | |
|---|---|
| Website | https://powermena.com/ |
| App Store | https://apps.apple.com/app/id6834997443 (current iOS version 1.1) |
| Google Play | https://play.google.com/store/apps/details?id=com.devignlb.powermena |

## What I'd do next

- Add Android screenshots. The images here come from the iPhone store listing.
- Refresh the screenshots to match the latest design.

Not affiliated with TikTok or ByteDance.

## Contact

[Jad Habli on LinkedIn](https://www.linkedin.com/in/jad-habli/)

Case study only, source code is private.
