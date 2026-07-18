# Task Sources

`daily-planner` is source-agnostic. Read tasks from whichever of these are in play, and — in END
mode — write decisions back to the same source so the daily file never becomes the only record.
When it's unclear which sources the user uses, ask; don't assume a single one.

Each source below follows the same contract:
- **Pull** — how to list open/assigned tasks with their due dates.
- **Push** — how to write status back (done, rolled over, dropped).

---

## Local file — `tasks/todo.md`

The zero-dependency default; matches the repo's plan/todo workflow.

- **Pull:** Read `tasks/todo.md`. Treat unchecked `- [ ]` items as candidates. A trailing
  `(due YYYY-MM-DD)` or `@YYYY-MM-DD` marks a deadline.
- **Push:** Check off `- [x]` completed items; leave unfinished ones unchecked. Add newly
  discovered work back to the list.

## Conversational

No files, no accounts — the user just tells you what's on their plate.

- **Pull:** Ask "what's on your plate today, and what's due when?" Capture their answer as the
  candidate list.
- **Push:** Read the end-of-day plan back to them and confirm what shipped before rolling over.

## GitHub Issues (`gh` CLI)

- **Pull:**
  ```bash
  gh issue list --assignee @me --state open \
    --json number,title,milestone,labels,url --limit 100
  ```
  Use milestone due dates or a `due:` label as the deadline signal.
- **Push:**
  ```bash
  gh issue close <number> --comment "Shipped $(date +%F)"        # completed
  gh issue comment <number> --body "Rolled to $(date +%F +1)"    # carried over
  ```

## Jira

Prefer the official Jira MCP server if connected (search it via ToolSearch). Otherwise use the
REST API with a `JIRA_TOKEN`.

- **Pull:** JQL `assignee = currentUser() AND statusCategory != Done ORDER BY duedate ASC`.
  Read the `duedate` field as the deadline.
- **Push:** Transition finished issues to Done; add a comment noting rolled-over work.

## Linear

Prefer the Linear MCP server if connected. Otherwise use the GraphQL API with a `LINEAR_API_KEY`.

- **Pull:** Query issues assigned to the current user where `state.type` is not `completed`/
  `canceled`, ordered by `dueDate`.
- **Push:** Update issue state to Done; move incomplete issues' target date forward.

## Calendar-aware capacity

Not a task source — a capacity input. Deadlines only mean something against the hours you truly have.

- Ask the user to paste today's meetings, or share a calendar export / connected calendar tool.
- Subtract meeting time (and a realistic context-switching buffer) from the workday to get
  **focus hours**. Time-box the plan against that number, not the full day.

---

## Adding a new source

The contract is all that matters: implement **pull** (list open tasks + due dates) and **push**
(write status back). Prefer a connected MCP server for that tool when one exists; fall back to the
tool's CLI or REST API with a token from the environment. Never hardcode credentials — read them
from env vars and let the user supply them.
