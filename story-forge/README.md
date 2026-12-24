# story-forge

A long-form fiction pipeline, built as a Claude Code plugin.

It began as a set of n8n book automations (described in `references/writing/book-automation-workflows.md`) and now runs natively in Claude Code, where the agent is the orchestrator and can read the craft notes in `references/writing/` while it works. n8n is not needed. Credits and sources: `NOTICES.md`.

## Architecture

- **Skills** (`skills/<name>/SKILL.md`) are the LEGO bricks. Each is one focused craft transform: persona + rules + the actual prompts pulled from the n8n workflow, plus iteration notes. Some bundle a small **python helper** for the deterministic glue (chunking a draft into ~1500-word windows, wordcount estimation, chronology diffing, file assembly). Python is the glue; Claude is the brain.
- **Commands** (`commands/<name>.md`) are the chains: a named workflow that invokes a sequence of skills with artifacts passed between them (e.g. the full braindump -> dossier -> outline -> chapters pipeline).
- **The plugin** is the box: install once, get the whole pipeline.

## Skills

| Skill | Stage |
|---|---|
| **braindump-to-dossier** | pre-writing concept (novel) |
| **dossier-to-outline** | orchestrator: runs the next three, then adds the chapter contract |
| **dossier-to-characters** | character bible, one character at a time, plus a relationship map |
| **dossier-to-worldbuilding** | worldbuilding sheet, one element at a time |
| **outline-generator** | chapter outline with an emotional audit and sliders |
| **voice** | voice spec from the author's own writing samples |
| **outline-to-chapters** | drafting: selectors, scene briefs, chronology checks |
| **short-story-dossier** | pre-writing concept (short fiction) |
| **short-story-outline** | scene outline (short fiction) |
| **short-story-draft** | scene-by-scene prose draft (short fiction) |
| **de-sloppifier** | line edit in three passes, with a protect list and queries for the author |
| **logic-check** | continuity audit, novels and short stories |
| **clean-export** | final export: strips invisible provenance characters without changing a word |
| **story-hacker** | turns a comp title into a reusable plot template |
| **short-story-hacker** | structural breakdown of a short story |
| **book-summarizer** | chapter summaries and marketing quotes |
| **public-domain-cleanup** | source prep |

## Commands

- `/story-forge:full-book`: voice, braindump-to-dossier, dossier-to-outline, outline-to-chapters, de-sloppifier, logic-check, the fixes you pick, clean-export.
- `/story-forge:short-story`: voice (optional), short-story-dossier, short-story-outline, short-story-draft, de-sloppifier, logic-check. One complete story of 5,000 to 7,000 words.
- `/story-forge:edit-pass`: de-sloppifier, then logic-check, on a chapter or manuscript.
- `/story-forge:hack`: story-hacker on a comp title.

## How the line edit thinks

Its word lists and checks find **places to look**. They are not blocklists and they do not show who wrote a page: in one test, readers flagged the author's own handwritten lines as machine-written more often than the machine's. The author's pages and voice spec outrank every default, a plainly named feeling is allowed, em dashes follow the author's own rate, and anything the page does not contain becomes a question for the author.

## Notes

- The version is in `.claude-plugin/plugin.json`.
