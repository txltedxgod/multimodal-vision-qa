# multimodal-vision-qa

[English](README.md) · [Українська](README.uk.md)

Парсер текстових блоків інвойсів на **FastAPI** (`vision/api.py`), що шукає ідентифікатори рахунків (`INV-`) та валютні суми (`$`, `USD`, `EUR`) у переданих OCR-фрагментах.

---

## Ендпоїнти

- `GET /health` — Перевірка стану сервісу
- `POST /api/v1/parse-document` — Витяг номерів інвойсів і сум із текстових блоків

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn vision.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Тестування та лінтинг

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
