## Install TREAN AI on Android

<a href="https://github.com/Srujan3208/Treanai/releases/download/latest/app-debug.apk"><strong>⬇ Download TREAN AI APK</strong></a>

Or open the [latest Android release](https://github.com/Srujan3208/Treanai/releases/latest) on your Android phone, download `app-debug.apk`, tap it, and follow Android's install prompt. If Android asks, allow your browser to install apps from this source.

**Build status:** The APK is generated automatically by GitHub Actions when Android app source changes are pushed to `main`. The direct APK link becomes available after the first successful build and release. Until then, use the [Android build workflow](https://github.com/Srujan3208/Treanai/actions/workflows/android-apk.yml) to check build status.

The Android app is written in Kotlin and loads the existing TREAN AI website. It keeps the current website and Supabase backend; it does not create a separate backend or duplicate user data. An internet connection is required.

---

# Trean AI — Video Knowledge Assistant

Trean AI is a video knowledge assistant that turns transcript content into searchable context and helps users ask questions grounded in that material.

## Problem it addresses

Useful information is often spread across long videos. Finding a specific explanation can require watching or searching through the content manually. Trean AI explores a workflow for turning transcript text into searchable context for question answering.

## Main features

- Add a video link and its transcript.
- Split transcript text into smaller, manageable chunks.
- Index transcript content locally in the browser.
- Retrieve relevant chunks using keyword / TF-IDF-style relevance.
- Ask questions using the retrieved transcript context.
- Generate answers through the language-model integration configured by the application.
- Keep the knowledge base in browser-local storage rather than a hosted database.

## How it works

```text
Video URL + pasted transcript
          ↓
Transcript chunking
          ↓
Local indexing / relevance retrieval
          ↓
Question from user
          ↓
Relevant transcript context
          ↓
Configured language model
          ↓
Grounded response
```

## Technology

| Technology | Role |
|---|---|
| HTML, CSS and JavaScript | Browser interface and client-side workflow |
| Browser storage | Local knowledge-base persistence |
| TF-IDF / keyword relevance | Transcript context retrieval |
| Configured LLM integration | Language-model response generation |

## Use the application

Open the [Trean AI live application](https://trean-ai.vercel.app/) in a modern browser.

AI responses require the application's model integration to be configured in its deployment environment. Keep provider credentials in secure server-side environment variables and access them through a backend/API route. Never place private API keys in browser JavaScript, public configuration files, or the Git repository.

For local development, use the repository's actual application entry point and development scripts; do not assume that `playback.html` is the entry point.

## Project links

- **Live application:** [Trean AI](https://trean-ai.vercel.app/)
- **Source code:** [Trean AI on GitHub](https://github.com/Srujan3208/Treanai)
- **Portfolio project page:** [View the project](https://srujan-portfolio-dun.vercel.app/projects/modelaitrain/)

## Important limitations

- Users supply the transcript; this README does not claim automatic YouTube transcript extraction.
- The knowledge base is local to the browser and is not a multi-user cloud database.
- Response quality depends on transcript quality and retrieval relevance.
- Model API availability depends on valid server-side configuration and provider access.

## Future improvements

- Better semantic retrieval and embeddings.
- Support for multiple documents and transcript sources.
- Source snippets and timestamps in answers.
- Export, import and manage knowledge collections.

## Author

**Srujan** · [GitHub](https://github.com/Srujan3208)
