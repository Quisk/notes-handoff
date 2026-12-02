# Conventions for session logs and task notes

Paste this file (or point to it) from your `CLAUDE.md` or `AGENTS.md`, so an agent writes notes in the shape the stylesheet expects.

`log-brief.css` styles notes by their H2 heading **names**. The shape is fixed: start every such note from its template in `templates/`, keep the template's headings verbatim, and add free sections only below them.

- **Templates.** Session log: `templates/session-log.md`. Task an agent builds in an implement, validate, merge loop: `templates/agent-task.md`. Any other task: `templates/task.md`. Each carries `cssclasses: [log-brief]`; keep it. The session log also carries `obsidianUIMode: preview`, so logs open in reading mode; keep that too.
- **`## Needs you` comes first.** What the user must do or decide next, one line each, linking the section that has the detail. Rewrite it whenever the state changes; don't append history. When nothing is waiting: `- Nothing.` Whoever stops work last writes it.
- **The user's words are quoted.** Decisions the user made go in a `>` blockquote (it renders as "Your words"). Agent prose is never quoted.
- **Deviations start with a marker.** A highlighted ==Judgment== for a choice the user or a validator may overrule; an italic *FYI* for a record that needs no action.
- **Superseded decisions stay, struck through.** A list item that starts with `~~old decision~~`, followed by what replaced it and a block link: `- ~~**Blocking softens the blow.**~~ Replaced by [[#^blocking]].` Never leave an old decision and its correction both standing.
- **Decisions get block IDs** (`^kebab-id` at the end of the item), so other notes can link to one decision.
- **Status lives in one place.** The `## Next` checklist (or `## Done when` for acceptance) is the status; don't restate it in prose sections.
- **Evidence recedes.** Test records, validation tables and generated lists go under `## Test record`, `## Validation` or `## Evidence`, which render dimmed.
- **Curated, not a transcript.** One log per session or topic, named `YYYY-MM-DD - <short topic>`. Enough to rebuild the timeline, no more. If a session runs past midnight, keep updating the same log.
