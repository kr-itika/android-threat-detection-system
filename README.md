# ABDTS — Android Behaviour & Threat Detection System

**Exploring a more context-aware approach to Android application security.**

ABDTS is an Android security project that investigates how application characteristics, permission exposure, sensitive system privileges, and usage-related signals can be brought together to support more informed app-risk assessment.

Rather than treating a permission list as the whole security story, the project explores a broader view of an app's security-relevant behaviour and capabilities.

## Project Demonstration

[![ABDTS project demonstration](https://img.youtube.com/vi/crgyvET1K-I/0.jpg)](https://www.youtube.com/watch?v=crgyvET1K-I)

*Watch the current application demonstration.*

## What the project explores

- **Application discovery** — identifying installed applications for security analysis.
- **Permission intelligence** — examining permission declarations and their security relevance.
- **Sensitive privilege awareness** — considering powerful Android capabilities that require attention beyond ordinary permissions.
- **Usage-related signals** — exploring how available application-usage information may contribute context to an assessment.
- **Risk assessment research** — investigating ways to combine multiple signals into a more meaningful assessment.

These are project capabilities and research directions at different stages of development; this page does not imply that every research component is deployed in the current application.

## Engineering approach

ABDTS brings together:

- Flutter for the application interface
- Java for native Android implementation
- Android SDK APIs for application and system-level observations
- A modular approach to collecting and interpreting security-relevant signals

The project is being developed with attention to the differences between declared permissions, granted permissions, special privileges, and unavailable system observations.

## Research status

The machine-learning and evaluation work is being treated as a separate research track. It is exploratory and is **not represented here as a validated, production-integrated malware classifier**.

Detailed implementation methods, feature definitions, datasets, experimental results, and research materials are intentionally not published in this repository while the associated research work is in progress.

## Current project status

ABDTS is an evolving prototype. The public repository is intended to communicate the project's problem space, engineering direction, and demonstration—not to serve as a complete technical specification or source release.

For recruiters and collaborators: I would be happy to discuss the engineering decisions, Android platform challenges, and research motivation behind the project in a technical conversation.

---

*Selected technical and research details are being reserved until the related research work is ready for publication.*
