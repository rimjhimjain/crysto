# Crysto API

FastAPI service, managed with `uv` (Python 3.13).

## Setup

```bash
uv sync
cp .env.example .env
```

## Run

```bash
uv run uvicorn app.main:app --reload
```

Docs at http://localhost:8000/docs, health check at `GET /health`.

## Check

```bash
uv run ruff check . && uv run ruff format --check .
uv run mypy app tests
uv run pytest
```

## Layout

```
app/
  main.py        # app factory, router registration
  config.py      # pydantic-settings, reads .env
  health/        # one folder per feature: router.py (+ schemas.py, service.py as needed)
tests/
```
