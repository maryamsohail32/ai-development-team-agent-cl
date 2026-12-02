# How It Works, Step by Step
Written by Maryam Sohail Ahmed in my own words.

1. **Idea in.** The chat page (`frontend/src/app/page.tsx`) sends the
   user's idea to the backend through `api/team/chat`.
2. **Run starts.** The backend saves a run in Postgres
   (`backend/core/database/postgres.py`).
3. **Planning.** The graph (`backend/modules/ai_team/graph.py`) calls
   the Planner first, which makes a task list.
4. **Coding.** The Developer writes files using `tools.py`.
5. **Review.** The Reviewer reads the code. Problems go back to the
   Developer, which is why the flow is a graph with a loop, not a
   straight line.
6. **Result out.** The frontend checks the run status
   (`api/team/runs/[id]`), shows the files, and offers a zip download
   (`api/team/runs/[id]/download`).
