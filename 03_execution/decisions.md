# Decisions

## DEC-0001 - Initialize with the Codex standard project scaffold

- Date: 2026-06-14
- Reason: start the project inside the standard governance flow from day one

## DEC-0002 - Evaluate Open WebUI with a Docker-first path before attempting local source setup

- Date: 2026-06-14
- Reason: the official repo requires Python `3.11+`, has a broad frontend/backend dependency surface, and would spend the first pass on environment setup instead of proving the core product value.

## DEC-0003 - Use the smallest local Ollama models only to validate the PDF-plus-citations pipeline

- Date: 2026-06-14
- Reason: `qwen2.5:0.5b` plus `nomic-embed-text` can run on limited local Docker memory and prove the retrieval stack, but they are not a trustworthy benchmark for answer quality.

## DEC-0004 - Treat a lightweight PDF RAG workbench as the likely build target if the goal stays within 1-2 days

- Date: 2026-06-14
- Reason: Open WebUI is a strong reference product, but its full scope is too wide for a short reproduction sprint when the immediate value is "upload PDF and answer with cited sources."
