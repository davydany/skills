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

That's it — the skills below activate automatically when they're relevant, or you can invoke them
by name.

## Skills

| Skill | What it does |
|-------|--------------|
| **adr-discipline** | Records significant, hard-to-reverse technical decisions as dated ADRs in `docs/adrs/` (`YYYY-MM-DD-<slug>.md`) — context, options, decision, consequences. Stops you from re-litigating the same argument twice. |
| **daily-planner** | A start/end-of-day ritual. **Morning:** pulls tasks from your tracker(s), ranks by deadline and effort, and time-boxes them against the hours you actually have — flagging what's at risk. **Evening:** reviews what shipped, rolls unfinished work forward, and captures lessons. Source-agnostic: `tasks/todo.md`, chat, GitHub Issues, Jira, Linear, calendar-aware. |

More skills will land here over time — each one earning its place by removing friction from a real
deadline.

## Philosophy

- **Capacity is the constraint.** Plans that ignore available hours are wishes.
- **Write down the *why*.** The decision is visible in the code; the reasoning isn't. ADRs fix that.
- **Minimal by default.** No skill adds tooling or ceremony until it pays for itself (YAGNI).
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
│   └── daily-planner/
│       ├── SKILL.md
│       └── references/
│           └── task-sources.md
├── LICENSE
└── README.md
```

## Contributing

Ideas and PRs welcome. Each skill is a single `SKILL.md` (plus optional `references/` files) under
`skills/<name>/`. Keep the `description` frontmatter sharp — it's what decides when the skill fires.

## License

[MIT](./LICENSE) © David Daniel
