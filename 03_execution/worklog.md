# Worklog

## 2026-06-14

- Project scaffold created
- Read global governance docs and initialized the project under the standard Codex layout
- Cloned the official `open-webui/open-webui` repository into `source-open-webui` for inspection
- Reviewed `README.md`, `pyproject.toml`, `package.json`, `docker-compose.yaml`, `.env.example`, troubleshooting notes, and the retrieval/citation implementation paths
- Verified local environment constraints: Python is `3.9.6`, Node is `22.11.0`, Docker Desktop was installed but the daemon was not running initially, and Ollama was not installed on the host
- Started `ghcr.io/open-webui/open-webui:ollama` on port `3001` because port `3000` was already occupied
- Created a local admin account in the running demo and configured document embeddings to use Ollama with `nomic-embed-text`
- Pulled `qwen2.5:0.5b` for chat and `nomic-embed-text` for embeddings inside the container
- Created `04_assets/rag-demo.pdf` as a local test document
- Uploaded the PDF through the Open WebUI API, confirmed processing completed, and verified that chat responses returned a `sources` payload tied to the uploaded file
- Observed that the tiny local chat model can prove the retrieval/citation path while still answering unreliably, so model quality and plumbing quality need to be judged separately

### Reflection

- What went wrong:
  - The native source-install path was blocked immediately by the repo's Python `3.11+` requirement while this machine only had Python `3.9.6`.
  - Plain sandboxed `curl` checks to localhost failed even though the container was healthy, which could have caused a false diagnosis.
  - The smallest local model was good enough to prove the pipeline but not good enough to represent the final user experience.
- What repeated:
  - Large open-source AI projects repeatedly front-load environment friction before the core product value is proven.
  - Docker, ports, model availability, and embedding configuration are still the fastest failure points to isolate first.
- What became reusable:
  - For large AI apps, the most reliable health-check order is docs -> environment check -> Docker quickstart -> API-level end-to-end validation -> UI polish.
- What should be upgraded into a global rule:
  - When evaluating a large open-source AI product for a short timebox, prove one end-to-end capability chain first before deciding whether to reproduce the whole project.
