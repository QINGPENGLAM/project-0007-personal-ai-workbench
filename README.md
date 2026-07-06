# project-0007-personal-ai-workbench

## Goal

- Evaluate whether `open-webui/open-webui` is worth reproducing as a "personal AI workbench"
- Target the first useful experience: connect one model, upload a PDF, answer with source snippets/citations
- Keep the first pass within a 1-2 day timebox

## Current State

- Official Open WebUI repo inspected across README, install paths, dependency files, and RAG/citation implementation
- Docker-based demo is running locally at `http://127.0.0.1:3001`
- PDF upload, processing, and citation-bearing answer flow has been validated through the local API
- The smallest local model proves the retrieval plumbing, but answer quality is weak enough that it should not be treated as the final UX benchmark

## Next Step

- Decide whether to continue with the official Docker-based showcase or extract a lighter custom PDF RAG workbench
- If continuing with Open WebUI, script a repeatable demo startup path
- If simplifying, build a focused MVP around PDF upload, question answering, and visible source snippets
