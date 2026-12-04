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

### 2026-11-30: a top bar that scrolls away
- Seen: a site's top bar (logo, search, menu button) sat in normal flow, so on a long scrolling page it scrolled off and the menu and search were out of reach. The owner: "Why is the header/nav not sticky?? Come on".
- Rule: on any page that scrolls, the top bar is sticky (position: sticky; top: 0) by default, on an opaque or mostly opaque page-coloured surface with a hairline or shadow under it. Overlays it opens (menus, popovers) render outside the sticky element, because the sticky bar's z-index makes a stacking context that would trap them under a page-wide scrim.
- Why: the menu and search are the way around the site; scrolling back to the top to reach them is the first thing users notice.
- Source: user correction
- Check: scroll the page 1,000px+ and confirm the bar's getBoundingClientRect().top is 0; open each overlay from it and confirm elementFromPoint on the overlay returns the overlay, not the scrim.

### 2026-12-03: stacked rows from different sources read as one block
- Seen: a status row added to a shared strip (a band where several add-ons each draw a row) sat directly against its neighbour's row with no divider, so the two read as a single block and the user couldn't tell where one ended.
- Rule: when your row or panel stacks against content you don't control, draw your own separation: a full-width dim hairline rule (or matching spacing) on your edge, in the same weight the neighbours use for theirs. Don't duplicate controls the host already draws (collapse or close marks).
- Why: without a boundary, labels and buttons look like they belong to the neighbour, and actions get misattributed.
- Source: user correction
- Check (rendered): view the strip with at least one neighbour present and confirm a rule or gap sits between your row and each neighbour, and that no control appears twice.
- Seen again: a rule only under the row was not enough (the user wanted one above too), and the rules ran wider than the neighbours' because the host's reserved mark column only narrows one row. Separate on both edges, and end rules at the same right edge the neighbouring rows use. Make a divider fill the container's laid-out width (an over-long line clipped by its box), not a count computed from a reported width: guessed offsets made the edges step inward.

### 2026-12-03: an add-on view that ignores the host's own look
- Seen: a panel built inside a host app used generic bracketed buttons and stacked section headers; the user asked for it to look like the host's own built-in screens.
- Rule: when building inside a host app (an editor, a CLI, a chat client), copy the host's own view conventions before inventing any: how it seats a screen, its tab bar and active-tab mark, its list cursor, its blank-line rhythm and its key-hint footer. Use the host's theme colour roles, not raw colours.
- Why: an add-on that looks foreign reads as bolted on, and the user has to learn a second set of controls.
- Source: user correction
- Check (rendered): put the add-on's view beside one of the host's built-in screens and confirm the tab bar, row cursor, spacing and footer read as the same family.

### 2026-12-03: the only way out is a tiny host-drawn mark
- Seen: a panel's only close control was the host's one-cell mark in the corner; the user couldn't find it or hit it.
- Rule: every panel, sheet or overlay gets its own visible, labelled close control (icon plus word) at the end of its header row, with a hit area at least as large as the other header controls, even when the host also draws one. Keep Escape working as well.
- Why: a close control people can't find traps them in the view; they reach for workarounds or stop opening it.
- Source: user correction
- Check (rendered): find the close control within two seconds at a glance, and confirm it sits in the header row, is labelled, and closes the view.

### 2026-12-03: one set of actions for several items on one row
- Seen: a status strip listed several items on one line and ended with one set of action buttons, which acted only on the first item; the user couldn't tell which item the actions belonged to.
- Rule: when actions act on one item, give every item its own row and its own actions. Never put a single set of item actions on a row that names several items.
- Why: an action whose target is ambiguous gets pressed for the wrong item, and for sync or delete actions that does real damage.
- Source: user correction
- Check (rendered): with two or more items, every action button sits on the same row as the one item it acts on.
- Seen again: repeating the full set of labelled buttons on every row was too noisy. For a status list, make the row's own values the controls (a status-bar pattern: the branch opens branches, the counts sync, the change count opens changes), set them in aligned columns, and drop actions that run automatically.

### 2026-12-03: a status value that changes form at zero
- Seen: a count pair (behind/ahead) was replaced by a check mark when both were zero, so rows in the same column showed different kinds of value and the mark read as a stray glyph.
- Rule: keep a status value in one format in every state; show zero as the number, dimmed if it should recede, not as a substitute symbol.
- Why: people scan a column by comparing like with like; a format switch makes them stop and decode it.
- Source: user correction
- Check (rendered): in a list, every row's value in a column has the same shape whatever its state.

### 2026-12-03: short rows stacked in a wide strip
- Seen: a full-width strip gave each of a few short items its own line, so most of the strip's width sat empty and it grew a line per item.
- Rule: when items are short and the strip is wide, lay each item out as one self-contained group (its label and its own controls together) and let the groups flow side by side and wrap, with a clear gap between groups. Stack one per line only when a row's content is wide enough to fill the line.
- Why: empty width wastes scarce vertical room above the main content and makes the strip look unfinished.
- Source: user correction
- Check (rendered): at the usual width, no line of the strip is more than about half empty while another item sits on a line below it.

### 2026-12-03: concepts that only restyle the same structure
- Seen: asked for something more inventive, three concepts came back that each restyled the same idea (every item listed in a shared strip), so all three still clashed with the neighbouring rows, read as generic, and broke on long names and many items. The user rejected all three.
- Rule: before offering concepts, test the underlying structure, not just the styling: does it hold with the worst-case content (the longest names, ten times the items) and beside the host's neighbouring rows? If the structure fails, change what the surface is for (show one focused item, move the full list to a roomier view) instead of offering new styles of the same structure. Borrow the neighbours' visual grammar so the add-on reads as one family with them.
- Why: concepts that share a broken structure waste a round of review and make the user do the design thinking.
- Source: user correction
- Check: for each concept, render or describe it with worst-case content and beside its real neighbours before showing it.

### 2026-12-03: a header row sized for a wide view, drawn in a narrow one
- Seen: a side panel's tab row (title, five icon-and-word tabs, a close button) and a one-line item list were laid out for a wide view; in the narrow docked panel the last tab ran into the close button and the list was cut off mid-word.
- Rule: measure the header row against the panel's real width and step down in order: icon and word, then words only, then only the active tab keeps its word and the rest show icons. Drop a title the host's frame already shows. Lists that can outgrow one line wrap or move to their own line instead of truncating.
- Why: colliding controls are hard to hit and look broken; a cut-off list hides items.
- Source: user correction
- Check (rendered): render the panel at its narrowest docked width and confirm no control overlaps another and no item is cut mid-word.

### 2026-12-03: status values drawn as plain text when they used to be controls
- Seen: in a redesign, a status line's values (name, branch, counts) became plain text, though the previous version had made each one a control; the user wanted them pressable again. Joining words ("on") and two-space gaps also read as cramped, run-together text.
- Rule: when a status value has an obvious action (open its detail, sync, show its list), keep it a control through any redesign. Separate adjacent values with a dim separator (a middle dot with space either side) rather than filler words or bare double spaces.
- Why: values that look like the place to click but aren't feel broken, and run-together values are hard to scan.
- Source: user correction
- Check (rendered): every value in the line responds to a press, and each sits between visible separators.

### 2026-12-03: a panel that needs a click before its keys work, and a detail view with no way back
- Seen: a keyboard-driven side panel opened without the keyboard, so its hotkeys did nothing until clicked; its key-hint footer scrolled away with the content; opening a file's diff inside it had no visible or keyboard way back to the list.
- Rule: a panel opened by the person takes the keyboard and puts the focus ring on its first control. Its key hints sit in a footer pinned to the bottom, with the body scrolling between a fixed header and that footer. Every drill-in view (diff, detail) has a visible close control in its heading, and Escape backs out one level before it closes the panel. The hint line says what Escape will do next.
- Why: dead hotkeys and lost hints make a keyboard panel feel broken, and a view with no way back traps people.
- Source: user correction
- Check (rendered): open the panel from each entry point and press a hotkey without clicking; scroll a long body and confirm the hints stay visible; open a detail view and leave it both by its control and by Escape.

### 2026-12-03: a text field that reads as a log line
- Seen: a commit-message field was drawn as one unframed line with an inline "Label :" prefix; long text was cut off until the field was focused, and it had no box, so it read as output rather than a place to type. Row actions at the panel's right edge were clipped by a cell or two, and the key-hint footer ran off the edge.
- Rule: a field people write in looks like a field: a framed box with the label as placeholder or a heading above it, tall enough (several lines, wrapping) to show the whole of a typical entry, with Up/Down moving within its lines. Size rows to the panel's inner width minus its padding and frame, and let a hint line wrap instead of truncating.
- Why: a field that looks like printed text isn't recognised as editable, and clipped text and actions look broken.
- Source: user correction
- Check (rendered): at the narrowest panel width, the field shows a typical entry in full without focus, no row action is clipped, and the hints are fully visible.
- Seen again: the read view wrapped the text, but once focused the platform's own field showed only the start of each long line, beside its key hints. When a field can't soft-wrap, break the value into lines that fit before it reaches the field, check the field focused as well as unfocused, and give every filled field a clear control.

### 2026-12-03: a panel cluttered by repetition and equal-weight controls
- Seen: a source-control panel repeated the same facts (the repo named twice, counts in a status line and again in section headings), gave four actions the same weight with key prefixes on each label, repeated a word-long row action down every row, and ran a long key-hint line; the user called it messy and cluttered.
- Rule: state each fact once, in the place it is used. Give the panel one primary action, styled as such and saying what it acts on, with secondary actions quieter and actions that run automatically removed. Put key hints in the footer, not on labels. Make repeated row actions a single quiet glyph. In file lists, lead with the file name and dim its folder.
- Why: repetition and equal weight make people hunt for the one thing they came to do.
- Source: user correction
- Check (rendered): no fact appears twice on screen, exactly one control reads as primary, and no label carries a key prefix.
- Seen again: a bare one-cell glyph as a row action did not read as pressable; the user asked for brackets ([+] / [-]) to give it a button feel in a terminal.
- Seen again: a dimmed "Back" control at the top of a sub-page was hard to find; it needs full weight, the accent colour and brackets, with a breadcrumb beside it saying where Back goes.
- Seen again: a dim placeholder in an unframed one-line field was indistinguishable from the dim help text near it. Frame every field, and keep dim help text away from it.

### 2026-12-03: a context picker shown above a view it doesn't scope
- Seen: a panel kept its "current item" picker at the top of every tab, including a settings view whose global options ignore it; the user called it misleading.
- Rule: show a context picker only on views that the picked item actually scopes. Where a view has settings for each item, list the items as entries inside that view, not as a selector above it.
- Why: a selector above a view implies that everything below depends on it.
- Source: user correction
- Check (rendered): on each view, changing the picker changes everything shown below it; if it doesn't, the picker isn't there.
- Seen again: a section title drawn in the same bold as the entries under it read as one more entry. Give section titles a different form (dim small caps with a rule running to the edge), and title every group, the first one included.
- Seen again: hiding a header row on one view also removed the gap it carried, so the content sat flush against the tab row. When a row is hidden, keep the spacing that separates the regions.
- Seen again: a new section style reached only one view, and the next view down still used the old bold headings. When a style for one role changes, apply it to every place that role appears.
- Seen again: Esc on a full-screen panel only shrank it to its small inline form, so the person had to press Esc twice to get out. Esc should leave the panel the way the person sees it (close it), not move it down one size.

### 2026-12-03: a bare letter key that runs an action that's hard to undo
- Seen: a side panel that could hold the keyboard next to a text prompt bound single letters to actions (one of them committed with a drafted message). Text the person meant for the prompt reached the panel and made a commit they never asked for.
- Rule: where a panel shares the keyboard with a place people type, bind no bare printable key to an action that changes data or leaves the machine. Use navigation keys, Enter or a click on a visible button, or a modifier chord with a confirmation for anything hard to undo.
- Why: people type without checking where the focus is, and a stray letter must never write history.
- Source: user report
- Check (rendered): with the panel focused, type an ordinary sentence; nothing in the repo or remote changes.

### 2026-12-03: a fix that reached one view but not its siblings
- Seen: after fixes to one tab (framed fields, section titles, a single action row), a sibling tab still had the old unframed "Label :" field, bold headings and a row of equal-weight actions that repeated ones available elsewhere. The user had to ask for each view's cleanup separately.
- Rule: when a correction sets a pattern (field style, section titles, action weight), sweep every view for the same role in the same change, and remove actions that only repeat what another always-visible control or an automatic process already does.
- Why: inconsistent sibling views read as unfinished, and the person shouldn't have to find each one.
- Source: user question ("anything to clean up here?")
- Check (rendered): open every tab after a style fix; each field, section title and primary action looks the same as in the view that was fixed.
- Seen again, the other way: applying ruled section titles to a short list view (one titled section per two-line group) made it heavier, and a long list would have pushed later sections off screen. Section rules are for views with few, large groups. A list view gets one list under one plain title, with its actions on that title row, and a find-or-create field when the list can grow long.
- Corrected later: that over-swung. Once the view had two lists, plain bold titles broke the app's section style and the user wanted it back. Keep the app's one section-title style for every titled group; fix heaviness by having fewer groups, not by switching title styles. Actions sit at the right end of the title's rule.

### 2026-12-03: uneven gaps between blocks in a text-grid UI
- Seen: in one view, a title had a blank line under it but the input below it sat flush on the list, and a ruled title stopped well short of its trailing actions. The user called it poor spacing habits.
- Rule: gaps follow grouping, not one uniform unit. A title and the control that belongs to it sit tight (no gap). Blocks inside one section get one gap. The end of a section gets a larger gap (two lines) before the next section's title. A rule that ends in actions stops exactly one space before them.
- Why: in a monospace grid, spacing is the only grouping cue. Uniform gaps make a section's own control look like it belongs to the previous one, and they make section boundaries invisible.
- Source: user correction (my first fix used uniform gaps, and the user corrected it to this hierarchy)
- Check (rendered): for each vertical gap, ask "same group or new section?" Same group gets 0–1 lines; a new section gets 2.

### 2026-12-03: an activity log that doesn't read as a log
- Seen: a history of commands drawn as plain check-marked lines, with no time, no scope, and a multi-line entry spilling across rows, in an app where everything else is per-workspace. The user said it doesn't look like logs and isn't scoped.
- Rule: a log has fixed columns: a timestamp, an outcome mark, then a single-line message (fold newlines into a visible marker). Any error goes on an indented line under its entry. Scope it the way the rest of the app is scoped, using the same picker, so it reads as that workspace's history.
- Why: people scan logs by time and outcome. Unscoped entries from several places look like noise.
- Source: user correction
- Check (rendered): every entry is one line with its time in the same column; switching the scope picker changes the list.
