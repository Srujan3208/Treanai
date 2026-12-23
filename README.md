# TREAN AI

**Your AI-powered learning and knowledge workspace.**

<p align="center">
  <img src="https://raw.githubusercontent.com/Srujan3208/Treanai/5992157e89597863829327e52fd0a49e3d2a75bb/docs/product/trean-ai-product-overview.svg" alt="TREAN AI product overview showing learning dashboard, video learning, AI chat and knowledge library" width="100%" />
</p>

<p align="center"><em>Product overview illustration — feature representation, not a screenshot of the live application.</em></p>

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

## Product visuals

The illustration below summarizes the main product areas documented in this repository: the learning dashboard, video-based learning workflow, AI conversations and personal knowledge library.

<p align="center">
  <img src="https://raw.githubusercontent.com/Srujan3208/Treanai/5992157e89597863829327e52fd0a49e3d2a75bb/docs/product/trean-ai-product-overview.svg" alt="TREAN AI product feature overview" width="100%" />
</p>

<p align="center">
  <a href="https://raw.githubusercontent.com/Srujan3208/Treanai/5992157e89597863829327e52fd0a49e3d2a75bb/docs/product/trean-ai-product-overview.svg">Open full-size product overview</a>
</p>

## Main TREAN AI system architecture

TREAN AI is organized as a web application, an authenticated backend, asynchronous learning-content processing, and an AI retrieval-and-generation layer. The web client is the user-facing workspace; Supabase provides identity, persistent data and server-side functions; model providers supply language and embedding inference.

### High-level architecture

The complete system architecture is provided as a standalone diagram image. The image is hosted from the repository's raw content endpoint so GitHub can load it directly instead of displaying Mermaid source code.

<p align="center">
  <img src="https://raw.githubusercontent.com/Srujan3208/Treanai/5992157e89597863829327e52fd0a49e3d2a75bb/docs/architecture/trean-ai-system-architecture.svg" alt="TREAN AI complete software architecture" width="100%" />
</p>

<p align="center">
  <a href="https://raw.githubusercontent.com/Srujan3208/Treanai/release/trean-ai-recovery-routes/docs/architecture/trean-ai-system-architecture.svg">Open full-size architecture diagram</a>
</p>

### 1. Frontend and presentation layer

- **Framework:** Next.js 15, React 19 and TypeScript.
- **Responsibilities:** Landing experience, account screens, learning dashboard, chat workspace, video intake, summaries, knowledge base, learning sources, history, profile and settings.
- **Client integration:** Supabase JavaScript client for authentication and authorized data access.
- **Chat presentation:** Markdown, code highlighting, mathematical notation and rich response rendering.

### 2. Identity and application data layer

- **Authentication:** Supabase Auth manages user sign-in, sessions and account identity.
- **Database:** Supabase PostgreSQL stores application records such as learning sources, chat sessions, messages, summaries, knowledge items, tasks and related metadata.
- **Authorization:** User-scoped access and database policies protect personal records. Edge Functions that require a user session validate the caller's authorization.
- **File storage:** Supabase Storage holds supported user-uploaded chat or learning files where the relevant workflow uses it.

### 3. Backend services and Edge Functions

Supabase Edge Functions form the server-side application layer. The deployed service set includes:

| Function | Responsibility |
|---|---|
| `trean-chat` | Main chat request handling, model selection, response generation and fallback handling |
| `trean-agent-orchestrator` | Coordinates agent-style and multi-step AI workflows |
| `process-video` | Coordinates video intake and learning-content processing |
| `youtube-metadata` | Retrieves available YouTube metadata |
| `learn-content` | Processes learning material into learning outputs |
| `create-learning-task` | Creates background learning tasks |
| `learning-task-worker` | Executes queued learning tasks |
| `trean-embedding-service` | Generates embeddings for supported content and queries |
| `embedding-backfill` | Supports embedding backfill and migration operations |
| `trean-media` | Handles supported media-related operations |
| `backend-health` | Backend health diagnostics |
| `ai-provider-health` | Provider availability and generation probes |
| `ai-agent-test` | AI-agent test operations |
| `model-audit-worker` | Model and provider audit operations |

The function list describes deployed backend components; exact request contracts, triggers and enabled features depend on the corresponding function implementation and environment configuration.

### 4. Learning-content ingestion pipeline

The video-learning workflow is designed to move source material into reusable learning data:

```mermaid
flowchart LR
    A[Video URL / Learning Source] --> B[Metadata Retrieval]
    B --> C[Transcript Acquisition]
    C --> D[Content Normalization & Chunking]
    D --> E[Embedding Generation]
    E --> F[(Knowledge & Vector Records)]
    D --> G[Summary / Learning Outputs]
    G --> H[(Supabase Database)]
    F --> I[Searchable Learning Context]
    H --> I
```

1. A signed-in user submits a supported learning source.
2. The backend retrieves available source metadata and transcript content.
3. Content is normalized and divided into chunks suitable for retrieval.
4. The embedding service generates vector representations for supported chunks.
5. Learning outputs and source metadata are persisted for later use.
6. The user can revisit the source, its summaries and saved knowledge from the workspace.

Processing availability depends on the source, transcript availability, worker execution and configured providers. Not every video is guaranteed to have a usable transcript.

### 5. AI chat and retrieval-augmented generation

The chat layer combines the user's request with relevant application context and configured AI models.

```mermaid
sequenceDiagram
    actor User
    participant Web as Next.js Client
    participant Auth as Supabase Auth
    participant Chat as trean-chat
    participant RAG as Knowledge Retrieval
    participant DB as Postgres / Vector Data
    participant Model as LLM Provider

    User->>Web: Submit question
    Web->>Auth: Restore / validate session
    Web->>Chat: Authenticated chat request
    Chat->>RAG: Find relevant learning context
    RAG->>DB: Retrieve permitted context
    DB-->>RAG: Relevant chunks / records
    RAG-->>Chat: Context
    Chat->>Model: Prompt + context
    Model-->>Chat: Generated response
    Chat-->>Web: Response / stream when supported
    Web-->>User: Render answer
```

- **Context retrieval:** Relevant stored learning material can be retrieved to support source-aware answers.
- **Generation:** The backend selects from configured language-model providers according to its routing and fallback logic.
- **Persistence:** Conversation sessions and messages are stored for signed-in users according to the application's data model.
- **Resilience:** Provider fallback and health-check components help the backend respond to provider availability changes. Actual provider availability depends on valid configuration, quota and service health.

### 6. Model and embedding provider layer

TREAN AI uses a provider abstraction in the backend rather than embedding provider credentials in the browser or Android package. The configured provider integrations have included Groq, OpenRouter, Google Gemini, NVIDIA NIM, Cloudflare and other compatible endpoints such as FreeModel.

- **Language models** generate chat answers and learning explanations.
- **Embedding models** convert content and questions into vectors for semantic retrieval.
- **Health checks and routing** determine which configured providers are eligible for a request.
- **Secrets** belong in server-side environment configuration, never in public client code or the APK.

The provider list is not a guarantee that every provider is currently enabled, funded or healthy. The active model and fallback order are determined by live backend configuration.

### 7. Deployment and runtime

- **Web hosting:** Vercel serves the Next.js application.
- **Backend platform:** Supabase hosts PostgreSQL, Auth, Storage and Edge Functions.
- **Optional edge gateway:** Cloudflare Worker infrastructure has been prepared for an edge-proxy role; it should be treated as optional until its public endpoint and authenticated streaming path are verified.
- **Android:** The Kotlin app is a WebView shell that opens the production web application. It reuses the same website and backend rather than deploying a second API or database.

### Main request paths

| User action | Main path |
|---|---|
| Sign in | Android / Browser → Next.js → Supabase Auth |
| Send a chat message | Client → authenticated `trean-chat` → retrieval and model provider → response |
| Add a video | Client → video processing functions → metadata / transcript / chunks / embeddings → database |
| Open saved knowledge | Client → authorized Supabase data access → knowledge item |
| Ask about saved knowledge | Client → chat with selected knowledge context → retrieval / model → answer |

## Android application architecture

The Android application is a Kotlin shell around the production TREAN AI web experience. It loads the existing site in Android WebView and reuses the main system architecture above.

```mermaid
flowchart TB
    A[Android User] --> K[TREAN AI Kotlin App]
    K --> W[Android WebView]
    W --> V[https://trean-ai.vercel.app]
    V --> S[Existing Supabase Auth & APIs]
    S --> B[Existing Edge Functions]
    B --> D[(Existing Database / Storage)]
    B --> M[Configured AI Providers]
```

The Android package does not contain a separate chat backend, database or provider API keys. The website remains the source of truth for the product experience.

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

