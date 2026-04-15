# React Native + Expo + Expo Router

## What they are

**React Native** is a framework for building native iOS and Android applications using React and JavaScript/TypeScript. Unlike web-based hybrid approaches, React Native renders actual native UI components — not a web view. The result is a genuinely native app experience with access to platform APIs, sharing the same component model and state management patterns as a React web app.

**Expo** is a platform built on top of React Native that dramatically lowers the operational cost of building and shipping React Native apps. In managed workflow mode, Expo handles the native build toolchain (no Xcode or Android Studio configuration required for most features), provides a curated SDK of common device capabilities (camera, notifications, biometrics, etc.), and offers:

- **EAS Build** — cloud build service that produces production `.ipa` and `.apk` files without a Mac or a configured native environment.
- **EAS Update (OTA)** — push JavaScript bundle updates to users instantly, without an App Store review cycle. Critical for a product iterating rapidly.
- **Expo Go** — development client for testing on a physical device over the network during development.

**Expo Router** is a file-based navigation library built on top of React Navigation, designed specifically for Expo apps. It works identically in concept to TanStack Router (file system = route structure), giving the web and mobile apps a consistent mental model for routing. It also supports universal links and deep linking out of the box.

## Useful links

- [React Native documentation](https://reactnative.dev)
- [Expo documentation](https://docs.expo.dev)
- [EAS Build documentation](https://docs.expo.dev/build/introduction/)
- [EAS Update (OTA) documentation](https://docs.expo.dev/eas-update/introduction/)
- [Expo Router documentation](https://expo.github.io/router/docs)
- [Expo SDK API reference](https://docs.expo.dev/versions/latest/)

## How it applies to PushBackLog

The PushBackLog mobile app (post-MVP) will be built with React Native + Expo. It is designed as a first-class consumer of the same backend API and Socket.io realtime layer as the web app — not a simplified companion app.

**Why Expo managed workflow**: PushBackLog's team does not need to maintain native build environments. EAS Build and EAS Update allow the full app delivery lifecycle to be managed from CI without a dedicated mobile engineer or Mac hardware.

**Expo Router** mirrors the web routing structure as closely as possible, which reduces cognitive overhead between the two codebases. Deep links from GitHub webhook notifications (e.g. "PR raised for run X") can navigate directly into the relevant run detail screen.

**Shared code strategy**: Business logic, API client code, and TypeScript types are kept in shared packages (monorepo) consumed by both the web and mobile apps. UI components are platform-specific — React Native components for mobile, DOM components for web. State management and data-fetching hooks are shared.

**Not in MVP scope** — the full mobile app surface is planned post-MVP but the API and realtime layer are being designed mobile-first from day one.
