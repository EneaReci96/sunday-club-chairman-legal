# Privacy policy, Sunday Club Chairman

> A formatted version is on [this page](https://eneareci96.github.io/sunday-club-chairman-legal/privacy/#en).

Last updated: 24 December 2026. Version 1.2, for iPhone, iPad and Android

## 1. The 30-second version

Sunday Club Chairman is a **free**, **offline-first** game with **no ads** and **no in-app purchases**. There is no login, no account, no cross-app tracking, and no advertising identifiers.

Your careers stay on your device. Only two things ever leave your phone, and you should know which:

1. **Crash reports**, when the game breaks. They exist so it can be fixed.
2. **Anonymous usage data**, *only* if you switch it on in Settings. It is **off** by default.

Details below.

## 2. Personal data we collect

We do not collect:

- Name, email, phone number, address
- Advertising identifiers (IDFA, GAID)
- Browsing history, contacts, photos, location
- Audio or video recordings (the app never requests microphone permission)
- Health data

The app **requires no account** to work. There is no login.

What we do collect is described in section 4, and none of it identifies you.

## 3. Game data and local storage

The app stores on your device:

- The state of your careers (up to 3 parallel slots)
- Settings (language, audio, notifications, privacy)
- Narrative progress and match history

This data **never leaves your device**: there is no cloud save and no game server. Uninstalling the app makes the operating system delete it.

## 4. Third-party services and SDKs

### 4.1 Error diagnostics — Sentry (always on)

When the game crashes or hits an error, a report is sent to **Sentry**, on servers in the **European Union**.

| What is sent | What is not sent |
|---|---|
| The error type and where in the code it happened | Your name, your email, your full IP address |
| App version, device model, OS version | The content of your careers |
| A sample of performance data (roughly 1 launch in 10) to find what is slow | Advertising identifiers |
| Text you write yourself, **only** if you use the in-app feedback form | — |

Legal basis: legitimate interest (GDPR art. 6(1)(f)) in keeping the app working. Without these reports, a crash affecting many people would stay invisible.

### 4.2 Usage data — PostHog (off by default)

**It starts switched off.** You turn it on in *Settings → Privacy*, and off again whenever you like. While it is off the service is never even started: no events are sent, not even app launch.

If you turn it on, gameplay events — such as "career started", "match played", "week advanced" — are sent to **PostHog** (servers in the European Union), tied to a **random identifier generated on your device** that maps to no personal data and disappears if you uninstall the app.

Legal basis: your consent (GDPR art. 6(1)(a)), withdrawable at any time from the same switch.

### 4.3 Technical components

The app is built on **Expo** (React Native). These components send nothing outside the device:

| SDK | Purpose | Data sent out |
|---|---|---|
| `expo-audio` | Game audio | None |
| `expo-file-system` | Reading local assets | None |
| `expo-haptics` | Vibration feedback | None |
| `expo-notifications` | Local notifications (match reminders) | None — scheduled on the device, not through a push server |
| `expo-sqlite` / `async-storage` | Local saves | None |
| `react-native-skia` | Graphics rendering | None |

## 5. Notifications

The app can show **local** notifications (e.g. "It's match day!") scheduled directly on your device. No server sends us notifications, and we do not know which ones you see or tap.

You can disable them at any time in your operating system settings.

## 6. Cost and in-app purchases

The app is **free**. There are no in-app purchases, virtual currencies, loot boxes, subscriptions or micro-payments. We process no payment data because there are no payments.

## 7. Children

The app is not aimed at children: it is meant for players aged 13 and over. There is no gambling and no graphic violence; a few fictional sponsors are beers, wines or whiskies, and the story mentions old wars. Age ratings: **PEGI 3, ESRB Everyone 10+, App Store 13+**.

We do not knowingly collect identifying data from users of any age.

## 8. Your rights (GDPR)

You have the right of access, rectification, erasure, restriction, objection and portability over data concerning you. In practice:

- **Turn usage data off**: *Settings → Privacy*, one switch. Takes effect immediately.
- **Delete your saves**: uninstall the app.
- **Request deletion of crash reports**: write to [info@recitechnologies.it](mailto:info@recitechnologies.it). Because the reports contain no identifying data, tracing them requires the date and your device model.
- **Complain**: you may contact your national data protection authority (in Italy, garanteprivacy.it).

**Retention**: crash reports are kept for 90 days; usage events for 12 months.

## 9. Changes to this policy

Any substantial update will be published here with a new version and date, and earlier versions remain available. If a future version introduces new data collection, this policy will be updated **before** that collection starts.

### What changed since 1.1

Only the contact details and the publisher, which is now a registered business. The data collected is the same.

### What had changed since 1.0

Version 1.0 stated that no analytics or crash-reporting SDK was present. **That was not accurate**: Sentry and PostHog were already in the app. Version 1.1 said so, described what they collect, and at the same time usage telemetry was switched **off by default** so that it now requires your consent.

## 10. Game data and fair play

Player names, clubs, kingdoms and tournaments are **procedurally generated** from deterministic seeds, or invented as fantasy narrative. They **correspond to no real person, team or organisation**, and any resemblance is coincidental.

## 11. Contact

- **Data controller**: Enea Reci, trading as Reci Technologies (RECI ENEA, sole proprietorship, Italy), VAT number IT13546960017
- **Email**: [info@recitechnologies.it](mailto:info@recitechnologies.it)

Previous version: 1.1, 10 September 2026. The texts published before this one stay in the [document history](https://gist.github.com/EneaReci96/b807ee57223c3372308e617b29cc7f13/revisions).
