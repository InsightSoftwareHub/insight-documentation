# Insight Player (Android) v1.2.0 — User Guide

**Package ID:** `com.insightsoftware.insightplayer` · **Android:** 8.0+ (API 26–35) · **License:** Freeware

## Overview
Insight Player (Android) is an offline-first audio and video player featuring 8D spatial audio controls and a Jetpack Compose interface.

## Installation (Signed Release APK)
1. Download `InsightPlayer-v1.2.0-8D-English-Art.apk` from the [official release](https://github.com/InsightSoftwareHub/insight-android-releases/releases/tag/insight-player-v1.2.0).
2. Verify SHA-256:
   - `InsightPlayer-v1.2.0-8D-English-Art.apk`: `8451EF039FDFF393E9ABCDB4774849F067579CBAD782D905777276EF7B760F1A`
3. Open the APK on your Android device and allow installation from your browser/file manager when prompted.
   *(Google Play distribution is currently Coming Soon.)*

## Usage & Permissions
- Grant local media storage access (`READ_MEDIA_AUDIO` / `READ_MEDIA_VIDEO`) so the player can scan your device library offline.
- Use the player screen to toggle 8D spatial audio effects, background playback notifications, and picture-in-picture video mode.

## Updating & Uninstalling
- **Update:** Install a newer signed APK with the same `com.insightsoftware.insightplayer` signature to upgrade in place while keeping local settings.
- **Uninstall:** Long-press the app icon → *App info* → *Uninstall*.

## Support
- Email: [info@insight-ye.com](mailto:info@insight-ye.com)

## Requirements and troubleshooting
- Minimum Android version is Android 8.0 (API 26). The published APK targets API 35; this is distinct from current Google Play submission eligibility.
- If installation reports a signature conflict, stop and contact support. Do not uninstall an existing version or discard its data merely to bypass an incompatible signing certificate.
- If no media appears, review the application's media permissions in Android settings and confirm supported local files are present.
- Never disable Google Play Protect to install this application.

## Privacy and distribution
Media permissions support access to the local audio/video library. The APK also declares foreground media playback, notifications, wake lock, audio settings and Bluetooth-related permissions; a complete Google Play Data Safety declaration still requires a code/SDK and data-flow review. Local playback does not by itself establish that no data is collected.

## Release history
- 1.2.0 (versionCode 3): official signed GitHub APK.
- The handover records clean installation, a 1.1.0 to 1.2.0 upgrade and launch on an Android device. The unchanged 1.2.0 checksum and release certificate were independently rechecked on 2026-12-10.
