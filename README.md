# davydany-skills

> **Skills for Engineers with Deadlines**

A small, opinionated collection of [Claude Code](https://claude.com/claude-code) skills for
shipping real work under real time pressure. Less ceremony, more done — pragmatic workflows that
keep you fast without going sloppy.

Installable as a native Claude Code plugin.

## Install

Add the marketplace, then install the plugin:

```bash
claude plugin marketplace add davydany/skills
claude plugin install davydany-skills@davydany
```

That's it. Most skills activate automatically when they're relevant; a few are manual-only and
run when you invoke them by name (noted in the table below).

## Skills

| Skill | What it does |
|-------|--------------|
| **adr-discipline** | Records significant, hard-to-reverse technical decisions as dated ADRs in `docs/adrs/` (`YYYY-MM-DD-<slug>.md`) — context, options, decision, consequences. Stops you from re-litigating the same argument twice. |
| **understand-code-structure** | *Manual only:* `/understand-code-structure [focus-area]`. Builds a mental model of an unfamiliar codebase — features, modules, relationships, data model, deployment architecture — then emits a browsable HTML walkthrough with Mermaid diagrams and both top-down and bottom-up views. Leaves behind `CONTEXT.md` and `MODULES.md` so the next session skips the rediscovery cost. |
| **daily-planner** | A start/end-of-day ritual. **Morning:** pulls tasks from your tracker(s), ranks by deadline and effort, and time-boxes them against the hours you actually have — flagging what's at risk. **Evening:** reviews what shipped, rolls unfinished work forward, and captures lessons. Source-agnostic: `tasks/todo.md`, chat, GitHub Issues, Jira, Linear, calendar-aware. |
| **teach-me** | *Manual only:* `/teach-me <topic>`. Gets you through a topic, course, or certification against a hard clock. Fixes the time budget first, then cuts the syllabus to fit — baseline quiz to find your weak spots, parallel research over official docs and real exam formats, then a time-boxed HTML lesson with a retrieval check closing every module and a one-page cheat sheet for the last five minutes before the exam. |

More skills will land here over time — each one earning its place by removing friction from a real
deadline.

## Philosophy

- **Capacity is the constraint.** Plans that ignore available hours are wishes.
- **Write down the *why*.** The decision is visible in the code; the reasoning isn't. ADRs fix that.
- **Minimal by default.** No skill adds tooling or ceremony until it pays for itself (YAGNI).
- **Pay the discovery cost once.** Understanding a codebase is expensive; write the map down so
  nobody re-derives it.
- **Time budgets are specs, not wishes.** Scope gets cut to fit the clock, and the cut is
  stated out loud.
- **Name the slip out loud.** The most valuable output is "this won't fit" while there's still time
  to react.

## Repository layout

```
davydany-skills/
├── .claude-plugin/
│   ├── marketplace.json     # marketplace: davydany
│   └── plugin.json          # plugin: davydany-skills
├── skills/
│   ├── adr-discipline/
│   │   └── SKILL.md
│   ├── daily-planner/
│   │   ├── SKILL.md
│   │   └── references/
│   │       └── task-sources.md
│   ├── teach-me/
│   │   └── SKILL.md
│   └── understand-code-structure/
│       └── SKILL.md
├── LICENSE
└── README.md
```

## Contributing

Ideas and PRs welcome. Each skill is a single `SKILL.md` (plus optional `references/` files) under
`skills/<name>/`. Keep the `description` frontmatter sharp — it's what decides when the skill fires.

## License

[MIT](./LICENSE) © David Daniel
