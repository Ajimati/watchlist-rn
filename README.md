# React Native — Entrance watchlist alert

Flags anyone on a small watchlist at an entrance. Written in TypeScript, targeting React Native.

Each capture is checked against a short list; a hit alerts security rather than blocking the door.

I used the FaceOnLive SDK for detection and matching. The engine settings are in its own docs.

## Setup

1. Run `npm install`.
2. Link the `face-recognition-sdk` module. Its README covers the native steps.
3. Start the app with `npx react-native run-android` or `run-ios`.

## Files

- `App.tsx`
- `package.json`

## Gotchas

Activation is a one-time call per launch. Cache the result instead of activating on every screen.

## See also

See https://github.com/faceonlive/idv-agent for a ready-made identity-verification agent when a single use case isn't enough.

This is example code, not production. Tune the thresholds before shipping.
