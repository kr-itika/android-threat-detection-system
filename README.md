# ABDTS | Android Threat Detection System

**An Android security project I'm building to understand what an installed app can actually access and do — not just what its name or icon suggests.**

Most of us install apps without looking much beyond the permissions popup. I wanted to explore whether we can get a more useful picture by looking at permissions, sensitive Android privileges and app-usage signals together. That's the idea behind **ABDTS**.

## 🎥 See the app

[![ABDTS demo](https://img.youtube.com/vi/crgyvET1K-I/0.jpg)](https://www.youtube.com/watch?v=crgyvET1K-I)

_Click the thumbnail to watch the demo._

## What I'm working on

- **Installed app discovery** — finding apps on the device and preparing them for analysis.
- **Permission analysis** — looking at the permissions an app declares and the permissions it has been granted.
- **Sensitive privileges** — checking security-relevant access such as Accessibility, Device Admin, overlay and notification access.
- **Usage signals** — exploring what Android makes available about app usage and how that information can add context.
- **Risk assessment** — bringing different signals together to make app-level assessment more meaningful.

The goal is to go beyond a simple count of permissions. A permission being declared, granted, or actually available at runtime are not always the same thing — and ABDTS is being designed with those differences in mind.

## Tech stack

| Layer | Technologies |
|---|---|
| App interface | Flutter, Dart |
| Native Android | Java |
| Platform integration | Android SDK, MethodChannel |
| App information | Android PackageManager and system-level APIs |

I'm keeping the native Android side in **Java** and using Flutter for the app interface.

## A little about the research side

Alongside the Android application, I'm exploring data-driven approaches to app-risk assessment. This is a separate research track; the experimental work is not being presented as a finished or production-integrated malware detector.

I'm keeping the detailed feature definitions, implementation logic, datasets and unpublished results out of this public repository while the research work is ongoing.

## Project status

ABDTS is an active B.Tech project and an evolving prototype. Some parts are implemented, while others are still being tested and refined. I'll share more technical details as the work progresses and the related research is ready to be published.

If you're working in Android development, mobile security or applied ML, I'd genuinely be interested in hearing your thoughts.

---

**Built with curiosity, lots of debugging, and a growing interest in Android security.**
