# Modelaitrain — Playback

A browser-based video knowledge assistant that turns pasted YouTube transcripts into a local searchable knowledge base. Ask questions across indexed transcripts and generate code or app ideas grounded in retrieved context.

## Live demo

- **Application:** https://playback-dun.vercel.app/
- **Portfolio overview:** https://srujan-portfolio-dun.vercel.app/projects/modelaitrain/

## How it works

1. Paste a video link and its transcript.
2. The app chunks and indexes transcript text locally in the browser.
3. Ask questions; keyword/TF-IDF retrieval selects relevant chunks.
4. The selected context is sent to the configured Claude API for a response.

## Run locally

Open `playback.html` in a browser. Configure required API access before using model-backed features. Never commit API keys or other secrets.

## Notes

- The knowledge base is browser-local, not a hosted shared database.
- Answers depend on the quality and completeness of the supplied transcript.

## Author

[Srujan](https://github.com/Srujan3208)
