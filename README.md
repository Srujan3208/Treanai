# Trean AI — Video Knowledge Assistant

Trean AI is a browser-based knowledge assistant that helps users build a focused knowledge base from video transcripts and ask questions grounded in that material.

## Problem it addresses

Useful information is often spread across long videos. Finding a specific explanation can require watching or searching through the content manually. Trean AI explores a workflow for turning transcript text into searchable context for question answering.

## Main features

- Add a video link and its transcript.
- Split transcript text into smaller, manageable chunks.
- Index transcript content locally in the browser.
- Retrieve relevant chunks using keyword / TF-IDF-style relevance.
- Ask questions using the retrieved transcript context.
- Generate answers through the language-model API configured by the application.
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
| Configured LLM API | Language-model response generation |

## Run locally

Open `playback.html` in a modern browser. Configure the model API access required by the application before using AI responses. Do not commit API keys or expose private credentials in client-side code.

## Project links

- **Source code:** [Trean AI on GitHub](https://github.com/Srujan3208/Treanai)
- **Portfolio project page:** [View the project](https://srujan-portfolio-dun.vercel.app/projects/modelaitrain/)

> The live application URL is intentionally omitted until the correct production deployment is verified.

## Important limitations

- Users supply the transcript; this README does not claim automatic YouTube transcript extraction.
- The knowledge base is local to the browser and is not a multi-user cloud database.
- Response quality depends on transcript quality and retrieval relevance.
- A production release should move secret-bearing model requests behind a secure backend.

## Future improvements

- Secure server-side model proxy.
- Better semantic retrieval and embeddings.
- Support for multiple documents and transcript sources.
- Source snippets and timestamps in answers.
- Export, import and manage knowledge collections.

## Author

**Srujan** · [GitHub](https://github.com/Srujan3208)
