---
name: adr-discipline
description: >-
  Use when an architectural or technical decision is being made, weighed, or reversed —
  choosing a database, framework, auth model, deployment target, API shape, or any call
  that is expensive to undo later. Records the decision as a dated ADR in docs/adrs/
  (YYYY-MM-DD-<slug>.md) with context, options, decision, and consequences. Triggers on
  "ADR", "architecture decision", "record/document this decision", "why did we choose X",
  or when you notice a significant technical choice being settled without a paper trail.
license: MIT
---

# ADR Discipline

Architectural decisions are cheap to make and expensive to forget. Six months later nobody
remembers *why* Postgres over DynamoDB, so the choice gets silently re-litigated — or worse,
reversed by someone who never saw the original tradeoffs. An **Architecture Decision Record
(ADR)** is a small, immutable note that captures a decision *at the moment it is made*, in
enough detail that a future engineer (including you) can trust it or overturn it deliberately.

You are an engineer with a deadline. ADRs are not bureaucracy — they are the fastest way to
stop having the same argument twice.

## When to write one

Write an ADR when a decision is **significant and hard to reverse**:

- Choosing or replacing a core technology (database, queue, framework, language, cloud).
- Auth/identity model, tenancy model, data-partitioning strategy.
- Public API or contract shape that other teams/services depend on.
- A deliberate tradeoff you'll be asked to justify later ("we chose speed over consistency").
- Reversing or superseding a previous ADR.

Do **not** write one for reversible, low-stakes choices (variable names, which utility to
reuse, a one-line refactor). If you'd shrug at redoing it next week, skip the ADR.

## The workflow

1. **Confirm the date.** Never guess. Run `date +%F` to get today's date in `YYYY-MM-DD`.
2. **Pick a slug** — a short kebab-case summary of the decision, e.g. `postgres-over-dynamodb`,
   `jwt-with-refresh-tokens`, `monorepo-structure`.
3. **Create the file** at `docs/adrs/YYYY-MM-DD-<slug>.md`. Create `docs/adrs/` if it's missing.
4. **Fill the template** (below). Keep it tight — one screen is ideal.
5. **Status starts as `Accepted`** unless it's still under discussion (`Proposed`).
6. **Superseding?** Don't edit the old ADR's decision. Set the old one's status to
   `Superseded by YYYY-MM-DD-<new-slug>` and write a fresh ADR.

ADRs are append-only history. You may fix typos, but never rewrite a past decision — that
erases the reasoning the record exists to preserve.

## Template

```markdown
# <Number or date>: <Short decision title>

- **Status:** Accepted        <!-- Proposed | Accepted | Superseded by <file> | Deprecated -->
- **Date:** YYYY-MM-DD
- **Deciders:** <names / roles>

## Context

What forces are at play? The problem, constraints, deadline pressure, and the requirements
that make this decision necessary. State facts, not conclusions.

## Options considered

1. **<Option A>** — pros / cons.
2. **<Option B>** — pros / cons.
3. **<Option C>** — pros / cons.

## Decision

We chose **<Option>** because <the reasoning that actually drove it>.

## Consequences

- What becomes easier.
- What becomes harder or is now locked in.
- Follow-up work or risks this creates.
- What would make us revisit this (the trigger to reopen).
```

## Naming and numbering

- Filename: `docs/adrs/YYYY-MM-DD-<slug>.md` (date-prefixed keeps them chronologically sorted).
- Optionally add a running index number in the title if the team prefers `ADR-0001` style —
  the date prefix is the source of truth for ordering either way.
- One decision per file. If you're documenting five decisions, that's five files.

## Keep it honest

The value is in the **Context** and **Consequences**, not the Decision. Anyone can read the
code to see *what* was chosen. The ADR exists to record *why* — including the option you
rejected and the tradeoff you knowingly accepted. Write the version you'd want to find when
the decision comes back to bite you.
