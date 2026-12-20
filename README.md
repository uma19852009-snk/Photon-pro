# PHOTON PRO — Android camera starter

A native Kotlin Android Studio project with a professional DSLR-inspired dark interface.

## Included
- CameraX live viewfinder, rear/front camera switching
- High-quality still photo capture saved to `Pictures/PhotonPro`
- UHD/4K video quality request (device-dependent), audio when permission is granted
- Flash toggle, self timer (off / 3s / 10s)
- Zoom slider and exposure compensation slider
- Gallery launch and photo/video mode switch

## Build
1. Open this folder in Android Studio (Hedgehog or newer).
2. Allow Gradle to sync and install the Android SDK platform 35 if prompted.
3. Connect an Android device (camera hardware required) or use a camera-enabled emulator.
4. Run the `app` configuration.

## Important limitations / next steps
This is a runnable starter app, not a fully validated Play Store release. Camera capabilities vary by device.
- The app requests UHD video quality and CameraX falls back according to its quality selector if unsupported.
- The ISO, shutter-speed, manual focus, white-balance, night/portrait modes, and filter controls are identified in the UI concept but are not yet wired to device-specific Camera2 manual controls or image-processing pipelines. They require capability discovery and per-device testing.
- The grid control currently reports that the overlay is a UI toggle; a proper viewfinder overlay can be added.
- Test permissions, rotation, audio recording, and supported camera combinations on your target phones before release.


## Build an APK without Android Studio (GitHub Actions)
This project includes `.github/workflows/android-apk.yml`.
1. Create a GitHub account and a new empty repository.
2. Upload the contents of this project ZIP to the repository (not the ZIP file itself).
3. Open the repository's **Actions** tab and enable Actions if GitHub asks.
4. The workflow starts on a push to `main`. You can also choose **Build PHOTON PRO APK** and press **Run workflow**.
5. Open the completed workflow run, scroll to **Artifacts**, and download `PHOTON-PRO-debug-apk`.
6. Extract the artifact ZIP on your phone and tap `app-debug.apk` to install. You may need to allow installation from that browser or file manager.

This is a debug APK for personal testing, not a Play Store release-signed APK.
