# How to Run the Main Project Locally
Notes by Maryam Sohail Ahmed

The main project is inside `ai-development-team-agent/`.

## Backend (FastAPI, Python)
1. Terminal in `ai-development-team-agent/backend/`.
2. Copy `.env.example` to `.env` and add your own API keys.
3. Install with `uv sync`.
4. Run: `uv run uvicorn main:app --reload`
5. API: http://127.0.0.1:8000 - docs: http://127.0.0.1:8000/docs

## Frontend (Next.js)
1. Second terminal in `ai-development-team-agent/frontend/`.
2. Copy `.env.example` to `.env.local` and set the backend URL.
3. `npm install`, then `npm run dev`
4. Open http://localhost:3000

## Try it
Start with a small program idea and follow one run end to end.
