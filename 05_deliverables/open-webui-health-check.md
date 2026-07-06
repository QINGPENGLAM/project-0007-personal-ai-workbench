# Open WebUI Health Check

## Context

- Reference project: `https://github.com/open-webui/open-webui`
- Desired first effect: connect one model, upload a PDF, answer with source snippets
- Timebox: 1-2 days

## Verdict

- Worth trying for a beginner:
  - Yes, if the goal is to run and learn from the official product with Docker first.
  - No, if the goal is to re-build most of Open WebUI from scratch in 1-2 days.
- Practical difficulty:
  - Docker demo only: about `2.5/5`
  - Local source reproduction/customization: about `4/5`

## What To Prepare

- Docker Desktop
- A real PDF sample
- Either:
  - an OpenAI-compatible API key for the easiest good-quality demo, or
  - Ollama plus local models for a fully local demo
- Enough memory to run at least one chat model and one embedding model

## Most Likely Blockers

- Python version mismatch:
  - the repo expects Python `3.11+`; this machine only had `3.9.6`
- Docker friction:
  - Docker Desktop may be installed while the daemon is still not running
- Port conflicts:
  - port `3000` was already occupied here, so the demo moved to `3001`
- Model setup:
  - you need both a chat model and an embedding model for PDF retrieval
- Memory limits:
  - Docker only exposed about `3.8 GiB` to the container on this machine, which forced the use of very small local models
- Quality confusion:
  - a tiny local model can make the app look "bad" even when the retrieval and citation pipeline is actually working
- Verification path:
  - sandboxed localhost checks can fail even while the local app is healthy, so API verification may need an elevated localhost request

## Shortest Validated Demo Path

1. Start the official bundled image:
   - `ghcr.io/open-webui/open-webui:ollama`
2. Open the app on `http://127.0.0.1:3001`
3. Create a local account
4. Pull one tiny chat model and one embedding model
   - chat: `qwen2.5:0.5b`
   - embedding: `nomic-embed-text`
5. In Admin -> Settings -> Documents, set:
   - Embedding Engine: `Ollama`
   - Embedding Model: `nomic-embed-text`
6. Upload a PDF
7. Ask a question and verify that the response returns source data

## What Was Actually Verified In This Pass

- The official Open WebUI Docker app runs locally on `http://127.0.0.1:3001`
- PDF upload completed successfully
- File processing completed successfully
- A synchronous chat request against the uploaded PDF returned a `sources` payload tied to the uploaded file
- The tiny local model answered imperfectly, which means:
  - retrieval and citation plumbing worked
  - final UX quality still depends heavily on the chosen chat model

## Recommendation

- If the goal is to show a working product quickly, continue from the official Docker demo or connect a stronger API-backed model.
- If the goal is to build "your own personal AI workbench" inside a 1-2 day sprint, extract the core experience instead of cloning the whole product:
  - upload PDF
  - chunk and embed
  - ask questions
  - show source snippets next to the answer
