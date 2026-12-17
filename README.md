# multimodal-vision-qa

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/multimodal-vision-qa/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/multimodal-vision-qa/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Invoice text-block parser exposed via **FastAPI** (`vision/api.py`) that scans OCR-style `{"text": ...}` line items for invoice identifiers (`INV-`) and currency amounts (`$`, `USD`, `EUR`).

## Highlights

- **Focused Python codebase** — structured around `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Automated verification** — includes local checks and GitHub Actions CI.
- **HTTP API** — exposes `2` documented route(s) including `GET /health`.

---

## Architecture

```mermaid
flowchart LR
    CLI[Client / HTTP] --> API[FastAPI / App Entrypoint]
    API --> SVC[Core Logic & Storage]
```

## Project layout

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
docker-compose.yml
pyproject.toml
requirements.txt
tests/ (test_vision.py)
vision/ (__init__.py, api.py, engine.py)
```

## Quick start

```bash
pip install -r requirements.txt
uvicorn vision.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## API endpoints

- `GET /health`
- `POST /api/v1/parse-document`

## Testing

```bash
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
