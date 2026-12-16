# multimodal-vision-qa

[English](README.md) · [Українська](README.uk.md)

Invoice text-block parser exposed via **FastAPI** (`vision/api.py`) that scans OCR-style `{"text": ...}` line items for invoice identifiers (`INV-`) and currency amounts (`$`, `USD`, `EUR`).

---

## Endpoints

- `GET /health` — Service health check
- `POST /api/v1/parse-document` — Extract invoice numbers and currency lines from text blocks

## Quick Start

```bash
pip install -r requirements.txt
uvicorn vision.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Testing & Linting

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
