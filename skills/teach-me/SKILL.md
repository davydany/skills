---
name: teach-me
description: >-
  Use when someone needs to learn a topic, course, or certification against a hard time limit —
  cramming for an exam, prepping for an interview, ramping onto unfamiliar tech before a
  deadline, or renewing a certification. Delivers a time-boxed, Pareto-filtered lesson in the
  formats they will actually engage with. Triggers on "teach me", "help me learn X", "I need to
  learn X by Friday", "cram for", "study for the <cert> exam", "get me up to speed on".
license: MIT
disable-model-invocation: true
argument-hint: <topic / course / certification> — e.g. "AWS SAA-C03", "Rust ownership", "k8s networking"
---

# Teach Me

Learning has no natural stopping point, so it expands to fill whatever time exists. Under a
deadline that means running out of hours having thoroughly covered the easy 40%. This skill
inverts the order: fix the time budget first, then cut the syllabus to fit it.

## The Budget Is the Spec

**The time budget is a constraint, not an aspiration.** Depth, module count, and media richness
are *outputs* of the budget, never the other way around.

Two clocks — do not confuse them:

- **The user's clock** — minutes they will spend studying. This is the budget. Default 60.
- **Your clock** — research and compilation. Overhead. Runs in parallel, does not count.

If the topic genuinely does not fit the budget, **say so before starting and name what gets
cut**: *"This cert has 6 domains. In 60 minutes we cover 3 well or all 6 badly — pick."* Never
quietly shrink coverage and present it as complete.

## When Not to Use

- **Durable mastery over weeks** — this optimizes for recall at a deadline, not retention.
  Build a spaced curriculum instead.
- **Proprietary or internal topics** with no public material — there is nothing to research.
  Point at the internal docs and summarize those directly.
- **The user already knows the syllabus** and just wants materials — skip to step 3.

## Process

### 1. Calibrate

One round of `AskUserQuestion`, all four at once:

- **Time budget** — minutes available for studying (default 60)
- **Deadline** — when is the exam/interview? Decides whether a second pass gets scheduled.
- **Delivery format** — ranked, multi-select: diagrams & visual maps · narrated walkthroughs &
  video · text, notes & lists · hands-on drills & exercises.
  This is a *delivery-format* preference, not a claim about learning styles. Ask because
  engagement matters, not because it changes how learning works.
- **Target depth** — orientation · working competence · exam-ready

### 2. Diagnose the gap

Find the real syllabus. For a certification, pull the **official exam guide's domains and their
percentage weightings**. For a general topic, propose a module list and ask which are already
known.

Then run a short **baseline quiz** (~10 questions) across the modules — `AskUserQuestion` one at
a time if the user prefers, otherwise all at once as a single fill-in. The purpose is triage:
spend the budget on what they get *wrong*.

**Never invent exam domains, weightings, or question formats.** If official material is not
findable, say so plainly and offer a best-effort syllabus labeled as unofficial.

### 3. Research — parallel subagents

Dispatch concurrently in one message. Each returns structured notes, not prose:

- **Syllabus agent** — official documentation first, reputable secondary sources second. Break
  into modules and submodules. For each module it must return a one-line **"why this is in the
  20%"** justification *and* a **cut-list** of what it deliberately left out. An unjustified
  syllabus is not a Pareto filter, it is just an outline.
- **Assessment agent** — how the topic is actually tested: question formats, publicly available
  practice questions, commonly-missed areas, scoring rules.
- **Media agent** — *only if video/audio ranked high.* Find strong material, pull transcripts,
  and return **timestamped deep links** (`?t=<seconds>`) to the exact segments worth watching,
  with a one-line note on what each covers. Do not download or re-cut clips unless the user
  explicitly asks and `yt-dlp`/`ffmpeg` are available.

### 4. Fit to budget

Allocate *before* writing anything. For a 60-minute budget:

| Block | Share | Purpose |
|---|---|---|
| Orientation map | 10% | The shape of the whole topic, so nothing lands context-free |
| Core modules | 55% | Weakest-first, weighted by exam/real-world importance |
| Retrieval practice | 25% | Mixed quiz across modules — the part that makes it stick |
| Cheat sheet review | 10% | Last thing read before the exam |

Drop modules the baseline quiz showed they already know. Round to 5-minute blocks. **Show the
allocation and get a nod before building** — this is the last cheap moment to re-scope.

### 5. Build

Each module follows **explain → show → retrieve**. Never explain without closing on a retrieval
check; recall under test is what converts an hour into something that survives to exam day.

## Output

A single self-contained HTML file, then offer to publish it as an Artifact (recommend it if
they're sharing or want it on their phone).

Required elements:

- Module map up front, with the time budget per module shown
- Per-module content in the ranked formats — diagrams for visual, embedded timestamped links
  for video, drills for hands-on
- A retrieval check closing **every** module
- A final mixed quiz spanning all modules, answers collapsed
- A one-page cheat sheet, designed to be the last thing read before the exam

If the deadline is more than a day out, close with a spaced-repetition schedule for the
remaining days.

Keep every explanation pithy. Under a deadline, prose is the enemy.

## Common Mistakes

| Mistake | Fix |
|---|---|
| Building the syllabus, then hoping it fits the hour | Allocate the budget first; cut to fit |
| Teaching from module 1 forward | Teach weakest-first, weighted by exam importance |
| Quizzing only at the start | The start quiz is triage. Retrieval belongs in every module. |
| Inventing exam domains when official docs aren't found | Say it's unofficial, or stop |
| A "20%" syllabus with no cut-list | If nothing was cut, no Pareto filter was applied |
| Burning the user's clock on research | Research is your overhead — parallelize it |
| Downloading and re-cutting video | Timestamped deep links, unless clips were asked for |
