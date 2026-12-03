# Changelog

All notable changes to the Vis Flutter plugin. This project follows
Semantic Versioning; the plugin version matches the native SDK version it
wraps.

## [1.0.7] — 2026-12-03

- Wraps vis-sdk-android 1.0.7 and VisSDK (iOS) 1.0.7: improved reliability of device checks on iOS. No API changes.

## [1.0.6] — 2026-12-02

- Wraps vis-sdk-android 1.0.6 and VisSDK (iOS) 1.0.6: improved document confirmation layout on iOS. No API changes.

## [1.0.5] — 2026-12-02

- Wraps vis-sdk-android 1.0.5 and VisSDK (iOS) 1.0.5: new verification flow (the document is scanned first and each photo is confirmed; the date of birth opens in a pop-up; updated liveness screen). No API changes.
- iOS: Swift Package Manager only; CocoaPods is no longer supported.

## [1.0.4] — 2026-11-27

- Wraps vis-sdk-android 1.0.4 and VisSDK (iOS) 1.0.4: improved session cancellation. No API changes.

## [1.0.3] — 2026-11-20

- Wraps vis-sdk-android 1.0.3 and VisSDK (iOS) 1.0.3: the selfie clip is centred on the on-screen circle on every device, fewer "frame gap" failures on slow phones (a clip with a gap is recorded again), and smaller clips (iPhone ~16 MB → ~3 MB, Android ~2.5–3 MB). No API changes.

## [1.0.2] — 2026-11-19

- Android: `minSdk` lowered from 26 to 24 (Android 7.0); wraps vis-sdk-android 1.0.2.
- iOS: wraps VisSDK 1.0.2 (no changes on iOS).

## [1.0.1] — 2026-11-18

- Documentation wording.

## [1.0.0] — 2026-11-18

First public release.

- `Vis.configure`, `Vis.verify` and `Vis.events`, mirroring the native Vis
  Android and iOS SDKs 1.0.0.
- Typed results: `VerifyApproved`, `VerifyRejected` (`RejectReason`),
  `VerifyReview`, `VerifyTimeout`, `VerifyCancelled`, `VerifyFailed`
  (`VisError` with `VisErrorCode`, parsed `CaptureRejection`).
- Typed analytics events (`VisEvent`), unknown future events kept as
  `UnknownVisEvent`.
- Theme colours, corner radius and fonts (Flutter font assets) passed to
  the native screens.
- Works with a plain `FlutterActivity`; no changes to `MainActivity`.
- iOS through Swift Package Manager or CocoaPods.
