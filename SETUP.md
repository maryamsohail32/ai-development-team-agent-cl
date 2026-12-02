# How to Run This Project Locally
Notes by Maryam Sohail Ahmed

## Backend (FastAPI, Python)
1. Terminal in the `backend/` folder.
2. Copy `.env.example` to `.env` and add your own API keys.
3. Install with `uv sync` (see `pyproject.toml` and `uv.lock`).
4. Run: `uv run uvicorn main:app --reload`
5. API: http://127.0.0.1:8000 - docs: http://127.0.0.1:8000/docs

## Frontend (Next.js)
1. Second terminal in the `frontend/` folder.
2. Copy `.env.example` to `.env.local` and set the backend URL.
3. `npm install`, then `npm run dev`
4. Open http://localhost:3000

## Try it
Give it a small idea first, like a marks sheet calculator, and follow
one full run from planning to download.
