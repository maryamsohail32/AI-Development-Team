# How It Works, Step by Step
Written by Maryam Sohail Ahmed in my own words.

1. **Idea in.** The user types a program idea in the frontend chat,
   which sends it to the backend.
2. **Run starts.** The backend saves a run in the Postgres database.
3. **Planning.** The Planner agent makes a task list from the idea.
4. **Coding.** The Developer agent writes the files with its tools.
5. **Review.** The Reviewer checks the code; problems go back to the
   Developer for a revision.
6. **Result out.** The frontend shows live progress and the files,
   and the user downloads the project as a zip.

Both projects in this repo use the same supervisor idea: split the
work between agents, each with one clear job.
