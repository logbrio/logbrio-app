# ADR-003: Expo / React Native over Capacitor for mobile

## Status: Accepted

## Date: May 2026

## Context

LogBrio is mobile-first. The primary user — a chronic disease patient logging vitals between dialysis sessions, or a caregiver checking in from a waiting room — will live in the mobile app, not the web app. Web exists, but mobile is where engagement happens.

We need:

- A real native experience: notifications, biometric unlock, background tasks, camera for lab-result capture, possibly HealthKit / Health Connect integration.
- Smooth lists and animations — vitals history is data-dense and we cannot afford a janky scroll.
- Code reuse with the Next.js web app, since the team is small and shared business logic in `/packages/core` is part of the operating model.
- A build / submit pipeline that one developer can operate without a dedicated mobile engineer.

## Decision

Use **React Native + Expo** for mobile, with **EAS Build** for native builds and submission to the App Store and Play Store. Expo Router handles navigation and aligns mental models with Next.js routing on the web side.

## Alternatives Considered

- **Capacitor (with the Next.js web app).** Wrap the existing web app in a native shell. Fastest path to "an app in the store," but the result is a WebView. Performance on data-heavy lists, native gesture feel, and access to native modules (HealthKit, background fetch, biometrics) all degrade compared to React Native. For an app users will open daily for years, the gap matters.
- **Flutter.** Excellent performance and tooling, but Dart is a separate language and ecosystem. We would lose all code reuse with the Next.js web app and hire for / context-switch into a second stack. Wrong tradeoff for a team this size.
- **Native iOS (Swift) + native Android (Kotlin).** Best fidelity, twice the engineering load. Not viable in Phase 0–2.
- **Bare React Native (no Expo).** More flexibility, far more operational overhead — managing Xcode/Gradle, signing, OTA updates, and CI ourselves. Expo solves all of this and the historical reasons to "eject" no longer apply for most apps.

## Consequences

**Benefits**
- Shared TypeScript + React mental model with Next.js. Business logic, types, and validation live in `/packages/core` and run unmodified on both platforms.
- EAS Build removes the worst parts of mobile development: native toolchain management, code signing, and store submission.
- Expo modules cover the native capabilities we need (notifications, secure store, biometrics, camera, file system, background tasks) without writing native code.
- OTA updates via EAS Update let us ship JS-only fixes without going through store review.

**Tradeoffs**
- Native modules outside Expo's surface require config plugins or moving to a custom dev client. Manageable, but a step up in complexity when it happens.
- App size is larger than a pure native app. Acceptable.
- We are tied to React Native's release cadence and any breaking changes in Expo SDK upgrades. Mitigated by Expo's well-managed upgrade path.
- Web and mobile share logic but **not** UI components. Attempting to share UI via React Native Web is a recurring tar pit; we explicitly do not go down that road.

**Revisit when:** we need a native capability that Expo cannot reach without significant native work, or when performance on a critical screen forces us to drop to a native module.
