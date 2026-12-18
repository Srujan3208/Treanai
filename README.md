# TREAN AI

**Your AI workspace, available on Android.**

TREAN AI is an Android application built with **Kotlin**. It brings the existing TREAN AI web experience to Android while continuing to use the same production website and backend.

## What is TREAN AI?

**TREAN AI is a personal AI-powered learning and knowledge workspace.** Its purpose is to help people turn educational content they watch into knowledge they can understand, question, revisit and organize.

Instead of treating a video as something you watch once and forget, TREAN AI connects learning sources, AI conversations, summaries and saved concepts in one workspace. The product is built around its guiding idea:

> **Learn · Connect · Remember**

### The problem TREAN AI addresses

Useful explanations are spread across long videos, playlists and other learning resources. Finding a specific concept again, understanding a difficult section, keeping useful notes and connecting ideas across sources can take time.

TREAN AI brings these learning activities together. It helps users move from a learning source to an explanation, from an explanation to a saved concept, and from a saved concept to future questions.

### Core product capabilities

- **Learn from video:** Add a YouTube video URL and start a learning workflow. TREAN AI retrieves available video metadata and transcript content for processing.
- **Understand the material:** Use AI chat to ask questions, request explanations and explore the material. When a video context is selected, the conversation can be grounded in that learning source.
- **Create useful summaries:** Review generated summaries and revisit the important ideas without searching through the full source again.
- **Build a personal knowledge base:** Extracted learning concepts and processed content can be organized into a searchable library.
- **Ask about saved knowledge:** Open a saved knowledge item in chat and ask TREAN AI to explain it, give examples or answer follow-up questions.
- **Keep learning organized:** Access learning sources, summaries, knowledge items, chat history, profile and settings from one workspace.
- **Continue over time:** Signed-in users can return to their saved conversations and learning material, subject to the application's existing account and data access rules.

### How TREAN AI works

1. **Add a source** — provide a learning video URL.
2. **Prepare the learning material** — the processing workflow retrieves available metadata and transcript content, then prepares content for summaries and knowledge retrieval.
3. **Explore with AI** — ask questions in chat and investigate concepts from the source.
4. **Save what matters** — keep summaries and extracted concepts in your knowledge library.
5. **Return and build on it** — search saved material, revisit conversations and ask further questions.

### Who it is for

TREAN AI is designed for students, self-learners, developers and anyone who learns through educational videos and wants a more organized way to understand and retain useful information. It is a learning workspace, not a replacement for the original video, course or educator.

## About the Android app

The Android app is a lightweight native shell around the live TREAN AI website. It does not replace the website with a second implementation, and it does not create a separate backend.

- **App name:** TREAN AI
- **Package ID:** `ai.trean.mobile`
- **Language:** Kotlin
- **Minimum Android version:** Android 7.0 (API 24)
- **Website:** https://trean-ai.vercel.app
- **Backend:** Existing Supabase project and Edge Functions

## Features

- Opens the existing TREAN AI experience without redesigning its web interface.
- Uses the existing sign-in and authentication flow.
- Continues to use the existing Supabase database, Edge Functions and AI-provider routing.
- Preserves server-side chat history and application behaviour.
- Supports Android back navigation.
- Supports website file selection through Android's file picker.
- Supports microphone access when the website requests audio capture and the user grants permission.
- Uses the TREAN AI launcher identity and app name.

The app requires an internet connection. Since the live website remains the source of truth, website updates can appear in the Android app without publishing a new APK, provided the app's native wrapper does not need to change.

## Architecture

```text
TREAN AI Android App (Kotlin)
             |
             v
       Android WebView
             |
             v
 https://trean-ai.vercel.app
             |
             v
       Existing APIs
             |
             v
 Supabase Edge Functions
             |
       +-----+------+
       |            |
       v            v
  Supabase DB   AI Providers
```

The Android app does not embed Supabase service-role credentials, AI-provider keys or other server secrets. Authentication and backend requests continue through the existing website and backend architecture.

## Install on Android

1. Open the APK download link at the bottom of this README.
2. Download the file named **TREAN-AI.apk**.
3. Open the downloaded file from your phone's Downloads folder.
4. Tap **Install**.
5. If Android displays an installation permission prompt, allow your browser or file manager to install apps, then return to the installer.
6. Launch **TREAN AI** from your app drawer.

Only install APKs from the official TREAN AI GitHub release.

## Build the APK

The Android project is located in the `android/` directory.

### Build locally

1. Install Android Studio and Android SDK Platform 35.
2. Open the `android/` directory as an existing Android Studio project.
3. Allow Gradle sync to complete.
4. Run **Build → Build Bundle(s) / APK(s) → Build APK(s)**.

The Gradle debug output is normally generated at:

`android/app/build/outputs/apk/debug/app-debug.apk`

For distribution, use the named APK asset attached to the GitHub release rather than renaming an arbitrary build output.

### Automated cloud build

GitHub Actions builds the Android project on a hosted runner. The workflow:

1. Checks out the Android source.
2. Configures the JDK and Android SDK.
3. Builds the APK with Gradle.
4. Verifies the APK signature.
5. Generates a SHA-256 checksum.
6. Publishes the APK and checksum as release assets.

Workflow file: `.github/workflows/trean-android-apk.yml`

## Security and privacy

- Network traffic uses HTTPS; cleartext traffic is disabled.
- No Supabase service-role key or AI-provider secret is packaged in the APK.
- WebView file access is restricted.
- File selection is handled by Android's system picker.
- Microphone permission is requested only when the website asks for audio capture.
- External websites are opened outside the app; TREAN AI and its required Supabase services remain available in the app.

## Troubleshooting

**Android shows “App not installed”**
- Confirm the download completed successfully.
- Make sure the APK is compatible with your Android version.
- If an existing installation was signed with a different certificate, Android may require uninstalling the old version before installing the new one. Uninstalling can remove app-local data.

**The app opens but shows a connection error**
- Check your internet connection.
- Open https://trean-ai.vercel.app in your browser to check whether the website is reachable.
- Try again after the website is available.

**The app icon does not update**
- Confirm that the latest APK build completed and that you installed the newest release.
- Android launchers may cache icons; restarting the launcher or phone can refresh the displayed icon.

## Project structure

```text
android/
  app/
    src/main/
      AndroidManifest.xml
      java/ai/trean/mobile/
        MainActivity.kt
      res/
  build.gradle.kts
  settings.gradle.kts

.github/
  workflows/
    trean-android-apk.yml
```

## Official project links

- Website: https://trean-ai.vercel.app
- Source repository: https://github.com/Srujan3208/Treanai
- Android build workflow: https://github.com/Srujan3208/Treanai/actions/workflows/trean-android-apk.yml
- Releases and checksums: https://github.com/Srujan3208/Treanai/releases/tag/android-latest

---

## Download TREAN AI for Android

**[⬇️ DOWNLOAD TREAN-AI.apk](https://github.com/Srujan3208/Treanai/releases/download/android-latest/TREAN-AI.apk)**

