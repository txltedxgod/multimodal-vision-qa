# multimodal-vision-qa

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/multimodal-vision-qa/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/multimodal-vision-qa/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Парсер текстових блоків інвойсів на **FastAPI** (`vision/api.py`), що шукає ідентифікатори рахунків (`INV-`) та валютні суми (`$`, `USD`, `EUR`) у переданих OCR-фрагментах.

## Ключові особливості

- **Чітка структура на Python** — основні компоненти зосереджені в `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.
- **HTTP API** — надає `2` маршрутів, зокрема `GET /health`.

---

## Архітектура

```mermaid
flowchart LR
    CLI[Клієнт / HTTP] --> API[FastAPI / Точка входу]
    API --> SVC[Основна логіка та сховище]
```

## Структура проєкту

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
docker-compose.yml
pyproject.toml
requirements.txt
tests/ (test_vision.py)
vision/ (__init__.py, api.py, engine.py)
```

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn vision.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Ендпоїнти API

- `GET /health`
- `POST /api/v1/parse-document`

## Тестування

```bash
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
