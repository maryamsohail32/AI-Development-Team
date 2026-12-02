# My Study Notes - AI Development Team
Notes by Maryam Sohail Ahmed, Python for AI course (Ashri Tech, NASTP)

## What is in this repo
- `ai-development-team-agent/` - the main project: describe a Python
  program and a team of AI agents (Planner, Developer, Reviewer) plans
  it, writes the code and reviews it, with live progress and a zip
  download at the end.
- `xander-bot/` - a second bot project in the same repo.

## Folder map (main project)
- `ai-development-team-agent/frontend/` - Next.js chat app.
- `ai-development-team-agent/backend/` - FastAPI in Python.
  - `modules/ai_team/graph.py` - the agent flow (LangGraph)
  - `modules/ai_team/service.py` - runs the team
  - `modules/ai_team/tools.py` - tools for the agents
  - `core/` - Postgres database and MCP helpers

## The agent flow
1. User sends an idea from the chat.
2. Planner turns it into small tasks.
3. Developer writes the files.
4. Reviewer checks and can send work back for revision.
5. Files are shown and can be downloaded as a zip.

## What I took from it
- Clear roles beat one big prompt: each agent has one job.
- The graph decides the order, including the loop back from review
  to development.
