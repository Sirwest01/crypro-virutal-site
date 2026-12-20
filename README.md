# Kestrel Markets

A crypto practice-trading site that uses virtual money. No real funds are involved.

## Stack
- Backend: FastAPI + SQLite (Python, managed with uv)
- Frontend: HTML, CSS and JavaScript, served by the backend

## Run it locally
    cd backend
    uv sync
    uv run fastapi dev main.py

Then open http://127.0.0.1:8000

## Notes
- Prices come from the CoinGecko free API.
- Set a real SECRET_KEY environment variable before putting the site online.
