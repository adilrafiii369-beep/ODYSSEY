# ODYSSEY — Android video player starter

A minimal Kotlin + Jetpack Compose + AndroidX Media3 starter app. It lets the user pick a local video with Android's document picker and play it using ExoPlayer's `PlayerView` controls.

## Open and build

1. Install Android Studio (a current stable version) on a computer.
2. Create/open this project folder in Android Studio.
3. Let Gradle sync. Install Android SDK Platform 36 if prompted.
4. Connect an Android phone with USB debugging enabled, or use an emulator.
5. Press **Run**.

A Gradle wrapper is not included in this starter archive; Android Studio can configure/download the matching Gradle distribution during project setup. Use JDK 17 or the JDK recommended by your installed Android Gradle Plugin.

## Current starter features

- Minimal dark ODYSSEY home screen
- Android system video picker (no broad storage permission)
- Media3 ExoPlayer playback
- Built-in play/pause, seek bar and playback controls
- Fit aspect ratio by default
- Releases the player when the activity UI is disposed

## Next development steps

- Replace the built-in controller with a custom ODYSSEY control overlay.
- Add video library browsing using MediaStore with scoped-storage-safe access.
- Add subtitle selection and external SRT support.
- Add audio/video track selection and playback diagnostics.
- Add gesture controls, resume history, playlists and picture-in-picture.
- Test actual codecs, frame rates and HDR formats on each target device.

## Quality notes

The player requests normal Media3 playback and does not artificially upscale or promise unsupported formats. Actual 4K/HDR playback depends on the device's hardware decoder, Android version, codec profile/level, file bitrate, and display. A 1080p display can play a compatible 4K source but cannot show it at native 4K resolution.

Media3 version used: 1.11.1. See the official AndroidX release notes:
https://developer.android.com/jetpack/androidx/releases/media3

PlayerView guide:
https://developer.android.com/media/media3/ui/playerview
