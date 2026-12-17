# TREAN AI

## Android app — Kotlin

**[⬇ Download TREAN AI for Android](https://github.com/Srujan3208/Treanai/releases/download/android-latest/TREAN-AI.apk)**

The download is the installable Android package named **TREAN-AI.apk** (not the intermediate Gradle file `app-debug.apk`).

### Install directly on your Android phone
1. Tap the download link above.
2. Wait for `TREAN-AI.apk` to finish downloading.
3. Open it from Downloads and tap **Install**.
4. If Android asks, allow your browser to install unknown apps, then return and tap Install again.
5. Open **TREAN AI** from your app drawer.

[View Android release and checksum](https://github.com/Srujan3208/Treanai/releases/tag/android-latest)

### What the app does
- Native Android shell written in Kotlin.
- Uses the existing TREAN AI website at https://trean-ai.vercel.app.
- Preserves the existing website interface and Supabase backend, including authentication, Edge Functions, database, AI routing and chat history.
- No separate database or duplicated AI backend is introduced.
- Requires an internet connection.

### App identity
- App label: **TREAN AI**
- Android package: `ai.trean.mobile`
- Minimum Android: Android 7.0 (API 24)
- Launcher icon: TREAN AI brain mark.

### Build and release
GitHub Actions builds the APK in the cloud, verifies its APK signature and SHA-256 checksum, and publishes the named `TREAN-AI.apk` release asset. The Gradle output `app-debug.apk` is an intermediate build filename; users should download the release asset above.

Android source is in `android/`.
