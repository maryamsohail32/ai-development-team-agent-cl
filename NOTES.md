# My Study Notes - AI Development Team Agent
Notes by Maryam Sohail Ahmed, Python for AI course (Ashri Tech, NASTP)

## What this project does
The user describes a Python program in plain words, and a small team of
AI agents builds it: a Planner decides the tasks, a Developer writes
the code, and a Reviewer checks it. Progress is shown live, and the
finished project can be downloaded as a zip.

## Folder map
- `frontend/` - Next.js app with the chat page. Its API routes are in
  `frontend/src/app/api/team/` (chat, run status, download).
- `backend/` - FastAPI app in Python.
  - `backend/main.py` - server entry point
  - `backend/modules/ai_team/graph.py` - the agent flow (LangGraph)
  - `backend/modules/ai_team/service.py` - runs the team
  - `backend/modules/ai_team/tools.py` - tools for the agents
  - `backend/modules/ai_team/router.py`, `schema.py` - API and shapes
  - `backend/core/` - Postgres database and MCP helpers

## The agent flow
1. User sends an idea from the chat.
2. Planner turns it into small tasks.
3. Developer writes the files.
4. Reviewer checks and can send work back for revision.
5. Files appear in the run view, ready to download.

## What I took from it
- The "team" is ordinary code calling an LLM in a set order, each
  call with one clear role.
- The graph is where the control lives, including the review loop.
