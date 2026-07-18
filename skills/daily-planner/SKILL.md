---
name: daily-planner
description: >-
  Use to run an engineering workday under deadline pressure as a bookend ritual. START mode
  (morning): pull open tasks from whatever tracker(s) are in play, rank by deadline and effort,
  time-box them against the real hours available, and flag anything at risk of slipping. END
  mode (evening): review what actually shipped versus the plan, roll unfinished work forward to
  tomorrow, and capture lessons. Triggers on "plan my day", "daily planner", "what should I work
  on today", "start of day", "wrap up my day", "end of day review", "daily standup", "roll over
  my tasks".
license: MIT
---

# Daily Planner

A daily ritual for engineers with deadlines. It has two modes — **start** and **end** — and it
is source-agnostic: it plans from a local `tasks/todo.md`, from what you say in chat, from GitHub
Issues, from Jira or Linear, or any mix of those. See `references/task-sources.md` for how to pull
from each.

The point is not a prettier todo list. The point is an honest confrontation with **capacity**:
you have N hours today, these tasks have deadlines, and something has to give. The planner makes
the tradeoff visible in the morning and true in the evening.

## Deciding the mode

- If the user says "plan my day", "start", "what should I work on", or it's clearly the beginning
  of a work session → **START**.
- If the user says "wrap up", "end of day", "what did I finish", "roll over" → **END**.
- If ambiguous, ask which one. Default to START if there is no plan file for today yet, END if
  there already is one.

Today's plan lives at `tasks/daily/YYYY-MM-DD.md`. Always run `date +%F` to get the date — never
guess it. Create `tasks/daily/` if missing.

---

## START — morning plan

1. **Resolve today's date** with `date +%F`.
2. **Gather candidate tasks** from every source in play (see `references/task-sources.md`). Ask the
   user which sources to use if it isn't obvious; don't assume they only have one.
3. **Establish real capacity.** Ask for (or infer from any calendar the user shares) how many
   focused hours are actually available today after meetings. Deadlines are meaningless without
   capacity to compare them against.
4. **Rank** each task by a simple two-factor lens:
   - **Urgency** — how close is the deadline, and what's the blast radius if it slips?
   - **Effort** — rough time estimate. Ask when unknown; a guess beats a blank.
5. **Time-box into the day.** Fit the ranked tasks into available hours. Stop when the hours run
   out — that line is the whole value of the exercise.
6. **Flag risk explicitly.** If deadline-bearing work falls below the capacity line, say so:
   *"Task X is due Friday but doesn't fit today or tomorrow — cut scope, delegate, or move the
   date."* Surface over-commitment, don't hide it.
7. **Write the plan** to `tasks/daily/YYYY-MM-DD.md` using the START template below.

### START template

```markdown
# Daily Plan — YYYY-MM-DD

**Focus hours available:** ~Xh (after meetings)

## Today (fits capacity)
- [ ] <task> — ~<est> — due <date> — [source ref]
- [ ] <task> — ~<est> — due <date> — [source ref]

## Below the line (won't fit today)
- <task> — due <date> — **AT RISK** — <cut / delegate / move date?>

## Notes
- <blockers, dependencies, one thing that must happen today>
```

---

## END — evening review

1. **Open today's plan** (`tasks/daily/YYYY-MM-DD.md`).
2. **Reconcile against reality.** For each planned task: shipped, partial, or not started? Ask the
   user rather than assuming; check the tracker where you can (closed issues, merged PRs).
3. **Roll unfinished work forward.** Carry incomplete tasks into tomorrow's candidate list — and
   write them back to their source of truth so nothing lives only in the daily file (update
   `tasks/todo.md`, reopen/comment on the issue, etc. per `references/task-sources.md`).
4. **Capture lessons.** If anything went sideways — an estimate was 3× off, a dependency bit you,
   a recurring mistake surfaced — append it to `tasks/lessons.md` so the next plan is smarter.
5. **Write the review** into today's plan file (append the END section below) and close the day.

### END template (append to today's plan)

```markdown
## End of Day — YYYY-MM-DD

**Shipped:** <count> of <planned>
- [x] <task> — done
- [~] <task> — partial: <what's left> → rolled to tomorrow
- [ ] <task> — not started → rolled to tomorrow / dropped

**Rolled forward:** <tasks written back to their source>

**Lessons:** <what to do differently — also appended to tasks/lessons.md>
```

## Principles

- **Capacity is the constraint, not the todo list.** A plan that ignores available hours is a wish.
- **Deadlines drive order; effort drives fit.** Rank by urgency, pack by time.
- **Name the slip out loud.** The most valuable output is "this won't fit" while there's still
  time to react — not a cheerful list that quietly over-commits you.
- **The source of truth is the tracker, not the daily file.** Always write decisions back so the
  daily file stays a snapshot, never the only record.
