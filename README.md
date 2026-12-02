# notes-handoff

A note shape and an Obsidian stylesheet for AI session logs and task notes, so you can see at a glance what needs you, what was decided, and what the agent decided on its own.

The shape is plain markdown: a fixed set of H2 headings, plus a few markers you'd type anyway. The stylesheet picks those up in reading view. Without it, the notes still read fine as markdown.

## What it looks like

- **Needs you** is a banner at the top: what you must do or decide next.
- Each known section gets a coloured rail and an icon: Overview, Done, Decisions, Deviations, Open questions, Next.
- A `>` quote renders as **Your words**: decisions you made, kept apart from agent prose.
- A highlighted ==Judgment== at the start of a list item is a badge for a call the agent made that you may overrule. An italic *FYI* is a quiet tag for a record that needs no action.
- A list item starting with `~~strikethrough~~` is a **superseded** decision. It stays, dimmed, with a link to its replacement.
- Test record, Validation and Evidence sections are dimmed until you hover.

Open `examples/2026-01-15 - Retry policy for the export job.md` in reading view to see all of these.

## Install

1. Clone this repo and copy the stylesheet into your notes folder's snippets:

   ```bash
   git clone https://github.com/Quisk/notes-handoff.git
   cp notes-handoff/log-brief.css "/path/to/notes/.obsidian/snippets/"
   ```

2. In Obsidian: **Settings → Appearance → CSS snippets**, reload, and turn on `log-brief`.
3. Copy `templates/` into your templates folder, and the example note anywhere to try it.

Needs a recent Obsidian (the stylesheet uses `:has()`).

If you use Dataview, don't put inline code that starts with an equals sign in your notes. Dataview treats it as an inline query and shows a parse error, so write the markers plain, not in backticks. Styling applies in reading view only; live preview gets just the heading look.

## Use with an agent

Point your agent at `CONVENTIONS.md` from your `CLAUDE.md` or `AGENTS.md`, for example:

```markdown
## Logs and task notes
Write session logs and task notes in the shape described in notes-handoff/CONVENTIONS.md,
starting from its templates.
```

The conventions file is the full rule set: heading order, markers, quoting, superseded decisions, block IDs.

## Why this shape

- **Fix at generation, not at reading.** A fixed shape with Needs you first beats skimming a wall of agent output.
- **The schema is heading names.** No plugin, CLI or data format. Notes stay readable anywhere.
- **Style by heading text.** Obsidian puts `data-heading` on rendered headings, so CSS can scope a whole section without callouts or markers.
- **One stylesheet for all note kinds.** It keys on section names, so logs and every kind of task share it. Unknown headings are left alone, so free sections are fine.

## Customise

Colours are variables on `.log-brief` at the top of `log-brief.css` (`--lb-needs`, `--lb-decisions`, and so on). To style a new section name, copy one of the `data-heading` rules and change the name.

## License

MIT
