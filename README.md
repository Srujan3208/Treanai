# Modelaitrain — Playback

A single-file chat app that builds a local knowledge base from YouTube video transcripts you paste in, then answers questions and generates app/website code grounded in what it's learned.

## How it works
- Paste a video's link + transcript in the sidebar — it's automatically chunked and indexed.
- Ask a question or ask it to build something — it retrieves the most relevant chunks across all indexed videos (keyword/TF-IDF relevance) and uses them as context for a Claude API call.
- Everything is stored locally in the browser; no external database needed.

## Usage
Open `playback.html` directly in a browser (works fully client-side, uses the Anthropic API for chat).

## TREAN AI Android app (Kotlin)

**[Download and install TREAN AI APK](https://github.com/Srujan3208/Treanai/releases/download/android-latest/TREAN-AI.apk)**

[View all Android releases](https://github.com/Srujan3208/Treanai/releases)

The Android application is written in Kotlin and opens the production TREAN AI website inside a secure Android WebView. It keeps the existing website UI and uses the same Supabase authentication, Edge Functions, database, AI providers and chat history. No second backend is created.

### Install on Android
1. Open the **Download and install TREAN AI APK** link on your Android phone.
2. Download `TREAN-AI.apk`.
3. Open the downloaded file and tap **Install**.
4. If Android prompts you, allow your browser to install apps from this source.
5. Launch **TREAN AI**.

The app requires an internet connection. Website updates are served from the live website.

### Android source and build
The Kotlin project is in `android/`. GitHub Actions builds and verifies the APK, then publishes the direct APK and SHA-256 checksum to the Android Releases page.
