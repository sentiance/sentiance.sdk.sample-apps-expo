# Sentiance SDK — Expo Sample Application

This sample application demonstrates how to integrate the [Sentiance React Native SDK](https://github.com/sentiance/react-native-sentiance) in an [Expo](https://expo.dev) mobile application.

![](images/overview.png)

## What's covered

- Asynchronous SDK initialization
- SDK user creation with [user linking](https://docs.sentiance.com/important-topics/sdk/appendix/user-linking) via authentication codes
- Location and motion permission management
- Real-time SDK status monitoring (init state, detection status)
- SDK reset flow

The key integration points are:

- `src/app/index.tsx` — the launch route, which awaits `SentianceCore.ensureInitialized()` before showing the app and surfaces initialization failures with a retry.
- `handleCreateUser` in `src/app/home.tsx` — Sentiance user creation.

## Asynchronous initialization

The SDK is initialized asynchronously, keeping app startup responsive.
In an Expo app there is no native initialization code to write. The `@sentiance-react-native/core` config plugin (listed under `plugins` in `app.json`) takes care of it for you.
The JavaScript layer never triggers initialization itself; it only awaits the result.

## iOS: Swift Package Manager

The Sentiance iOS SDK is distributed as a Swift package, which requires dynamic frameworks. This app enables them through [`expo-build-properties`](https://docs.expo.dev/versions/latest/sdk/build-properties/) in `app.json`:

```json
["expo-build-properties", { "ios": { "useFrameworks": "dynamic" } }]
```

That is all Expo SDK 58 and later need. On Expo SDK 54 to 57, see [iOS: Swift Package Manager](https://github.com/sentiance/react-native-sentiance/tree/main/packages/core#ios-swift-package-manager) for the additional settings.

## Prerequisites

1. Request a developer account by [contacting Sentiance](mailto:support@sentiance.com).
2. Set up a backend to provide authentication codes to the application. See the [sample API server](https://github.com/sentiance/sample-apps-api).

## Setup

1. Use a Node.js version that React Native 0.88 supports (22.13 or later, 24.3 or later, or 26 and up), and install [pnpm](https://pnpm.io) (v10.24.0 or later):
   ```bash
   npm install -g pnpm
   ```

2. Install dependencies:
   ```bash
   pnpm i
   ```

3. Update `src/constants.ts`:
   - Set `BASE_URL` to the URL of your backend that provides authentication codes.
   - Optionally set `PLATFORM_URL` if you use a non-default Sentiance platform URL.

4. Generate native projects:
   ```bash
   pnpm expo prebuild
   ```

5. Run the app:
   ```bash
   # Android
   pnpm expo run:android

   # iOS
   pnpm expo run:ios
   ```

## More info

- [Sentiance SDK documentation](https://docs.sentiance.com/)
- [Sentiance React Native SDK](https://github.com/sentiance/react-native-sentiance)
