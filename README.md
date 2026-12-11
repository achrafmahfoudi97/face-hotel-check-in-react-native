# Hotel and Rental Guest Check-In on React Native TypeScript

Verify guests against their ID document at hotel, hostel and short-term rental check-in.

A React Native (TypeScript) starter for hotel and rental guest check-in, built around the FaceOnLive SDK.

## Files

```
face-hotel-check-in-react-native/
├── README.md
├── .gitignore
├── App.tsx
├── src/verifyApi.ts
└── package.json
```

## Prerequisites

- Node.js LTS
- React Native CLI or Expo tooling
- An Android or iOS test device
- The FaceOnLive React Native module

## Why this starter

- Guest ID document scanning and MRZ reading
- Selfie match against the document photo
- Digital check-in without front-desk queues
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-ReactNative), written in TypeScript
- Includes starter TypeScript source files for the app

## Handling data safely

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## Setup

1. Download the SDK files from [Face-Recognition-SDK-ReactNative releases](https://github.com/FaceOnLive/Face-Recognition-SDK-ReactNative/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [Face-Recognition-SDK-ReactNative](https://github.com/FaceOnLive/Face-Recognition-SDK-ReactNative).
4. Open the project in VS Code and run it on a test device.

Tip: Test on a real device or a development build, since camera access is unreliable in some simulators.

## Use case notes

Guest check-in combines document reading with a selfie match. Show the scanned document details before the match so a misread is caught before the guest reaches the desk.

## Related SDKs

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

Released as-is for learning and integration testing. Version history for the engine lives in [Face-Recognition-SDK-ReactNative](https://github.com/FaceOnLive/Face-Recognition-SDK-ReactNative).
