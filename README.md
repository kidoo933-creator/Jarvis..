# CVEDeck Android

Cloud build wrapper for the upstream CVEDeck application.

- Upstream project: https://github.com/HACKER2025998/cvedeck
- Android application ID: `com.neonark.cvedeck`
- Build target: ARM64 Android APK.

## Get the APK

Open the **Actions** tab and select **Build CVEDeck Android APK**. The workflow runs on pushes to `main` and can also be started manually. When it succeeds, download the **CVEDeck-Android-APK** artifact from the workflow run, extract it, and install the APK on your Android phone.

## Compatibility

This workflow builds the original Tauri 2 application for Android rather than a reduced web-only mock-up. However, desktop-only integrations (including Docker-based Vulhub labs and OS-specific features) cannot be assumed to work on Android. A successful build is not the same as full feature parity; the APK needs device testing.

The first vulnerability database sync is large and may require substantial free storage, Wi-Fi, and time.

## Attribution and license

The upstream CVEDeck source is MIT licensed. The build checks out the original repository at build time and retains its original attribution and license files. Third-party data and tools remain subject to their own terms.
