# Learned

Lessons this skill picked up in use, written on the spot by the agent running it (see "Learn on the spot" in SKILL.md). Read this file at the start of every ux-ultra task and treat each entry as part of the skill.

Entries are added, never silently rewritten. When the list passes about 20 entries, tell the user it's time to fold them into SKILL.md and the references; that's a review with evals, not an on-the-spot job.

## Entry format

```
### YYYY-MM-DD: short name
- Seen: what went wrong, as a pattern (no project names, UI copy, labels, file paths or one app's measurements)
- Rule: what to do instead, with a number if there is one
- Why: what it costs the user when it's missed
- Source: user correction | own check (which one)
- Check: how to catch it next time (lint id, a browser measurement, a step)
- Seen again: dates, added when an entry fires a second time
```

## Lint rules

`scripts/slop_lint.py` loads every line of the block below as an extra rule on each UI file. One JSON object per line: `id` (start it with `learned-`), `pattern` (a Python regex), `message`, and optionally `"severity": "error"` (default `warn`) and `"ignore_case": true`. Lines starting with `//` are comments. A line that doesn't parse shows up as `learned-rule-broken`. A project's DESIGN.md can still `allow` or `ban` these ids.

```lint
// {"id": "learned-example", "severity": "warn", "pattern": "lorem ipsum", "ignore_case": true, "message": "placeholder copy left in"}
```

## Entries

The 34 entries recorded from 2026-11-17 to 2026-11-29 (seeded from about 240 UI corrections) were folded into SKILL.md and the references on 2026-11-30: layout lessons into craft.md "Layout", control lessons into polish.md, data, filter and AI-feature lessons into ux-patterns.md, measurable checks into browser-checks.md "Layout measurements", and process lessons into SKILL.md.

### 2026-11-30: the approved design lives outside the repo
- Seen: a component was rebuilt twice from older in-repo mockups, while the version the owner had approved sat in a separate design canvas they had linked earlier. Both builds were "not what we designed".
- Rule: before coding a component, find its newest approved design wherever it lives: in-repo mockups, design files, and any design canvas, Figma file or artifact the user has linked in the conversation or the design file. If two disagree, the one the user pointed to wins; record its link in the design file next to the component.
- Why: each wrong rebuild costs the user a round of review and makes them repeat a decision they already made.
- Source: user correction (twice for the same component)
- Check: the design file's component row names its source (path or link); if it doesn't, ask where the approved design is before building.
- Check (animation): Tailwind v4's scale-*, rotate-* and translate-* utilities set the individual CSS properties, so a transition must list `scale`/`rotate`/`translate`, not `transform`; confirm with getComputedStyle that transitionProperty names the property the class changes.
