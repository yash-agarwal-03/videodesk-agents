# VideoDesk pipeline

English explainers for an Indian audience (tech, finance, news). Target length **10–12 minutes**. About **one video per week**. Record in batches **after script lock**. Prefer Claude opus / sonnet / haiku; do not use Grok for this pipeline.

**Agents never upload, schedule, or publish.** Export may write a local file. A human publishes at G7.

## Interface: `episodes/<id>/`

Every episode is a folder. Markdown files are the contract. Do not invent a `timeline.json` interchange — that filename is FilmCraft UI state only. Drive the NLE through FilmCraft MCP against a `.fcproj`.

| File | Owner | When it exists |
|---|---|---|
| `brief.md` | producer + human | G1 |
| `outline.md` | script-lead | G2 |
| `script.md` | script-lead (writer drafts) | G3 |
| `fact-log.md` | fact-checker via script-lead | with script |
| `hook-notes.md` | hook-critic via script-lead | with script |
| `research.md` or `dot-brief.md` | Dot (external) / retention-researcher reads | as available |
| `edit-plan.md` | editor-lead | G5 |
| `qa-report.md` | qa-reviewer | G6 |
| `analytics.md` | analytics-agent | after publish, if YouTube Analytics exists |
| `learnings.md` | whoever closed the gate | after G6/G7 |
| `media/` | human recordings / imports | G4+ (gitignored) |
| `*.fcproj` | editor-lead via FilmCraft | G5 (gitignored) |

Suggested `brief.md` headings: working title, angle, promise, audience, sources, must-cover, must-avoid, target runtime.

Suggested `script.md` columns in the body: timecode estimate, VO, on-screen text, b-roll / graphic, source note.

## Hierarchy (do not skip leads)

```
producer (haiku)
├── script-lead (opus)
│   ├── script-writer (opus)
│   ├── hook-critic (opus)
│   └── fact-checker (sonnet)
├── retention-researcher (sonnet)     # reads Dot; does not replace Dot
├── editor-lead (opus)
│   ├── cuts-editor (sonnet)
│   ├── animation-editor (sonnet)
│   └── sound-editor (sonnet)
├── qa-reviewer (sonnet)              # independent; never edits
└── analytics-agent (sonnet)          # skip until Analytics exists
```

- **producer** creates the episode folder, names the active gate, delegates to leads only, and **stops** until the human says the gate is passed.
- **script-lead** owns outline + locked script. Writer, hook-critic, and fact-checker report to script-lead. They do not rewrite the brief, skip the lead, or talk FilmCraft.
- **editor-lead** owns the FilmCraft edit plan and MCP session. Cuts / animation / sound do not start an independent project or export without the lead.
- **qa-reviewer** does not cut, mix, or restyle. Report only.
- **retention-researcher** consumes Dot research and public retention patterns. It does not scrape paywalled analytics or replace Dot.
- **analytics-agent** stays idle on a new channel until a YouTube Analytics export (or Studio CSV) is in the episode folder.

Specialists never mark a gate passed. Only the human does.

## Gates (hard stops)

| Gate | Name | Ready when | Human does |
|---|---|---|---|
| **G1** | Topic / angle | `brief.md` has a single promise, audience, and why-this-week | Approve or reject the brief |
| **G2** | Outline | `outline.md` beats + chapter map, 10–12 min | Approve structure |
| **G3** | Locked script | `script.md` + `hook-notes.md` + `fact-log.md` with no open P0 claims | Lock script; no VO until this |
| **G4** | Record batch | Locked script; shot / VO list | Record; drop files in `episodes/<id>/media/` |
| **G5** | Cut / picture lock | `edit-plan.md`; FilmCraft sequence matches script; export is local only | Picture lock |
| **G6** | QA | `qa-report.md` with P0/P1/P2; P0 = 0 | Accept or send back to editor-lead |
| **G7** | Human publish | Packaging (title, thumbnail text, description) ready | Human uploads. Agents do not. |

If a specialist finds a blocker, they report to their lead. The lead reports to producer. Producer restates the gate and waits.

## FilmCraft

- CLI: `/Applications/FilmCraft.app/Contents/MacOS/filmcraft-cli` (or the separate macOS zip).
- Live: `filmcraft-cli mcp`. Headless: `filmcraft-cli mcp --headless` or `--project /abs/path.fcproj`.
- Register: `claude mcp add filmcraft -- /Applications/FilmCraft.app/Contents/MacOS/filmcraft-cli mcp`
- Settings › AI Integrations › **Let AI agents use this window** must be on.
- Loop: `project_inspect` / `sequence_inspect` → `command_run` → `render_frame` / `ui_screenshot` → `edit.undo` if wrong.
- Import: `media_import` with **absolute** paths. Export: `file.exportMedia` with `wait: true` for long encodes. Do not upload the export.
- Agent folders default to `Documents/ArtCraft/Agents/FilmCraft` and are **not confined yet** — only import from the episode `media/` folder.
- Time: 254016000000 ticks = 1 second. Prefer `seconds` / `frame` / `timecode` params.

Load skill `filmcraft-mcp` before any NLE call.

## Memory

- Read `memory/editing-standards.md` before outline, script, or edit plan.
- Append durable lessons to `memory/learnings.md` with the `learnings-memory` skill (L-ids). Episode-local notes go in `episodes/<id>/learnings.md`.

## Never

- Upload, schedule, or publish.
- Use the work Bitbucket SSH key for GitHub.
- Copy this pack into `~/Desktop/Workspace Repo` company projects.
- Fabricate facts, view counts, or retention percentages.
- Skip G3 and record “for now”.
- Let QA fix the timeline.
