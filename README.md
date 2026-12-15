# AI Development Team: Maryam's Study Copy

I am **Maryam Sohail Ahmed**, a BS AI student interested in applied AI systems that are evaluated honestly, including their limitations. This repository contains my copies of two agent projects from the **Python for AI** course at Ashri Tech, NASTP, taught by **Sir Owais Rehmani**.

The original class projects are Sir Owais Rehmani's work. This copy adds my documentation, setup notes and learning reflections so the design choices and failure points are clear during review.

## Assignment map

| Project | Folder | Main question it answers |
|---|---|---|
| XanderBot | [`xander-bot/`](xander-bot/) | How should a support chatbot route different customer intents to specialist agents and tools? |
| AI Development Team Agent | [`ai-development-team-agent/`](ai-development-team-agent/) | How can planner, developer and reviewer agents collaborate without one agent approving its own output? |

## XanderBot: what I studied

![XanderBot cover](assets/images/xander-bot-cover.png)

XanderBot separates customer support into a supervisor and three workers:

- `menu_agent` for menu and prices
- `complaint_agent` for order problems and complaint records
- `offer_agent` for discounts

The design point I would highlight in a viva is tool grounding. The model routes and communicates, but Python tools fetch the menu, validate order IDs, return offers and save complaints. SQLite stores messages and complaints, so the system has memory without needing a database server.

Limitations I noticed:

- The menu, offers and valid order IDs are demo data in code.
- There are no user accounts, so session ownership is not protected.
- The knowledge-base RAG code exists, but it is not connected to the agents yet.

Technical documentation: [`xander-bot/README.md`](xander-bot/README.md)

## AI Development Team Agent: what I studied

![AI Development Team Agent cover](assets/images/ai-development-team-cover.png)

This system turns a plain-language software idea into a small Python project through three roles:

1. **Planner:** creates tasks and acceptance criteria.
2. **Developer:** writes and revises files.
3. **Reviewer:** checks the result and requests changes when needed.

Progress is streamed to the Next.js interface, runs are stored in PostgreSQL, and the finished files can be downloaded as a zip. The important evaluation point is that review is based on reading the code. The system does not execute or test the generated program, so approval should not be treated as proof that the code runs.

Technical documentation: [`ai-development-team-agent/README.md`](ai-development-team-agent/README.md)

## Environment and secrets

Backend and frontend configuration are separated. Start from the provided examples:

```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env.local
```

Rules I followed:

- Real API keys stay in local `.env` files and are never committed.
- `AUTHENTICATED_KEY` in the backend must match `BACKEND_API_KEY` in the frontend.
- Optional services such as Tavily and Langfuse should only be configured when their keys are available.
- Database URLs and provider keys are environment-specific and should not be copied between students.

## My documentation

- [`NOTES.md`](NOTES.md): project notes and folder map
- [`SETUP.md`](SETUP.md): setup instructions
- [`HOW-IT-WORKS.md`](HOW-IT-WORKS.md): step-by-step agent flow

## Stack

Python, FastAPI, LangGraph, Next.js, TypeScript, SQLite, PostgreSQL, Groq, Ollama, Context7 MCP, Tavily and Langfuse.

---

Maintained by **Maryam Sohail Ahmed**: https://github.com/maryamsohail32
Original class projects by **Sir Owais Rehmani (MOwais20)**.


## Class Project High-Level Design (HLD)

![Class Project HLD](Maryam_Class_Project_HLD.png)

The diagram shows the AI Development Team Agent built in the Python for AI class: the user describes a program in the Next.js frontend, the FastAPI backend invokes the LangGraph Supervisor, and the Planner, Developer and Reviewer sub-agents use the Groq LLM and tools to create and check the code. Projects, tasks and run history are stored in PostgreSQL. The second class project, Xander Bot, follows the same pattern with Menu, Complaint and Offer agents, tools and an SQLite database.

Environment variables and API keys are kept in a local `.env` file and are not pushed to GitHub. Use `.env.example` as the template.

## Class Project Low-Level Design (LLD)

![Class Project LLD](Maryam_Class_Project_LLD.png)

This is the low-level design of the AI Development Team Agent from the Python for AI class. It shows the internal modules and classes, API endpoints, tool schemas, ChatRequest model and PostgreSQL Run table, and step-by-step execution flow through Supervisor, Planner, Developer and Reviewer agents with a fix loop. Xander Bot is included as the second class project.

Security note: `.env` files and API keys are never committed. Copy `.env.example` to `.env` locally and add your own keys.

## Product Requirements and UI/UX Brief

The PRD and UI/UX brief for the class projects is available here: [Maryam_Class_Project_PRD_UIUX.md](Maryam_Class_Project_PRD_UIUX.md) and as a [PDF](Maryam_Class_Project_PRD_UIUX.pdf).

Summary: AI Development Team Agent helps a beginner turn a plain-language idea into project files through Planner, Developer and Reviewer agents, with visible progress, file preview and ZIP download. Xander Bot routes restaurant menu, complaint and offer messages to specialist agents that use tools and stored data. The brief covers the problem, target users, user stories, key flows and wireframe layout notes.

Security note: `.env` files and API keys are never committed.
