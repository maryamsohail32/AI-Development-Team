# Class Project PRD and UI/UX Brief

**Student:** Maryam Sohail Ahmed  
**Course:** Python for AI  
**Projects:** AI Development Team Agent and Xander Bot  
**Date:** 15 December 2026

## 1. Product overview

This brief covers the two applications built during the Python for AI class. The main project, **AI Development Team Agent**, turns a plain-language software idea into a small project through a Planner, Developer and Reviewer agent workflow. The second project, **Xander Bot**, is a restaurant support chatbot that answers menu questions, checks order problems and explains offers.

Both projects use the same product idea: a user should not need to understand agents, prompts or APIs. The interface should ask for one clear input, show which agent is working, and return a result that can be checked.

## 2. Problem statement

Beginners often know what they want to build but do not know how to divide the work into planning, coding and review. A single chatbot answer can also hide mistakes because the user cannot see how the result was produced.

Restaurant customers have a smaller version of the same problem. They need quick answers about the menu, an order or a discount, but a general chatbot may invent prices or policies if it is not connected to tools and stored data.

The class projects solve these problems with specialised agents, tool use, visible progress and stored history.

## 3. Target users

| User | Need |
|---|---|
| Beginner developer or student | Describe an idea in simple words and receive organised project files |
| Instructor or reviewer | See the agent flow, generated files and review result clearly |
| Restaurant customer | Ask about menu items, prices, order issues and offers in chat |
| Restaurant staff | View logged complaints and follow up on order problems |

## 4. Goals and non-goals

**Goals**

- Make multi-agent work visible instead of hiding it behind one answer.
- Keep each agent responsible for one clear job.
- Use tools and stored data for facts such as menu items and complaints.
- Let the user download or inspect the final result.
- Keep API keys in a local `.env` file, never in GitHub.

**Non-goals**

- Replacing a professional software team or restaurant management system.
- Publishing generated code without human review.
- Claiming that demo restaurant data is a live business menu.

## 5. Core features

### AI Development Team Agent

1. Plain-language project idea input.
2. Planner Agent breaks the idea into tasks.
3. Developer Agent creates the project files.
4. Reviewer Agent checks the files and requests fixes when needed.
5. Live progress view showing the active agent.
6. File preview and ZIP download of the finished project.
7. Run history stored in PostgreSQL.

### Xander Bot

1. Chat interface for restaurant questions.
2. Supervisor routes each message to the Menu, Complaint or Offer Agent.
3. Menu and price answers come from tool data.
4. Order problems are validated and logged as complaints.
5. Chat history and complaints are stored in SQLite.

## 6. User stories

- As a student, I want to describe my idea in plain words so that I do not need to write the full project structure myself.
- As a student, I want to see which agent is working so that I can understand the process.
- As a reviewer, I want the Reviewer Agent to check the files before download so that obvious mistakes are caught early.
- As a customer, I want menu prices from stored data so that the bot does not invent them.
- As a customer with an order problem, I want my complaint logged so that staff can follow up.
- As a user, I want a clear error message if the backend or LLM is unavailable so that I know what to fix.

## 7. Key user flows

### Flow A: Build a small project

1. User opens the app and writes a project idea.
2. User clicks **Build Project**.
3. Planner Agent creates the task list.
4. Developer Agent writes the files.
5. Reviewer Agent checks the result. If fixes are needed, work returns to the Developer.
6. User previews the files and downloads the ZIP.

### Flow B: Ask Xander Bot

1. Customer asks a menu, order or offer question.
2. Supervisor chooses the correct specialist agent.
3. The agent uses its tool and returns a grounded answer.
4. If the message is a complaint, the complaint is saved with the chat history.

## 8. UI/UX principles

- One main action per screen.
- Show the active agent with a label and progress state, not colour alone.
- Keep technical words short and explain the next step.
- Use readable contrast, large click targets and a layout that works on a laptop screen in class.
- Show errors beside the action that failed, with a simple recovery step.

## 9. Wireframe and layout notes

The wireframe in the PDF version shows a two-column layout. The left column contains the idea input and build button. The right column shows Planner, Developer and Reviewer progress, followed by generated files and the ZIP download. Xander Bot uses a simple chat column with message bubbles, quick prompts and a fixed input box at the bottom.

Layout notes:

- Header: project name, course label and backend status.
- Main area: input first, progress second, result third.
- Agent cards: name, current status and short task description.
- Result area: file list, preview and download button.
- Mobile view: columns stack vertically and the chat input stays visible.

## 10. Success criteria

- A user can submit an idea and follow all three agents without help.
- The Reviewer loop is visible when a fix is requested.
- The finished project can be previewed and downloaded as a ZIP.
- Xander Bot routes menu, complaint and offer messages to the correct agent.
- No `.env` file or API key is committed to GitHub.

## 11. Risks and open questions

- Generated code still needs human review before real use.
- LLM or network failure must show a clear fallback message.
- Demo menu and offer data should be labelled as sample data.
- A future version could add user accounts, project editing and deployment support.
