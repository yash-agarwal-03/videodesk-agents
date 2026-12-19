# VideoDesk pipeline

English explainers for an Indian audience (tech, finance, news). Target length **10–12 minutes**. About **one video per week**. Record in batches **after script lock**. Claude models only (opus / sonnet / haiku as set per agent); do not use Grok for this pipeline.

**Agents never upload, schedule, or publish.** Export may write a local file. A human publishes at G7.

Run the session as the producer: `claude --plugin-dir . --agent videodesk-agents:producer`.

## Interface: `episodes/<id>/`

Every episode is a folder. Markdown files are the contract. Do not invent a `timeline.json` interchange — that filename is FilmCraft UI state only. Drive the NLE through FilmCraft MCP against a `.fcproj`.

`<id>` is `YYYY-MM-short-slug`, for example `2026-12-upi-settlement`.

| File | Owner | When it exists |
|---|---|---|
| `brief.md` | producer + human (includes the gate log) | G1 |
| `dot-brief.md` | Dot (external news researcher) | before G1 or G2, if Dot ran |
| `retention-notes.md` | retention-researcher | before G2, optional |
| `outline.md` | script-lead | G2 |
| `script.md` | script-lead (writer drafts) | G3 |
| `hook-notes.md` | hook-critic via script-lead | G3 |
| `fact-log.md` | fact-checker via script-lead | G3 |
| `edit-plan.md` | editor-lead | G5 |
| `qa-report.md` | qa-reviewer | G6 |
| `packaging.md` | producer (title-thumbnail-packaging skill) | G7 |
| `analytics.md` | analytics-agent via retention-researcher | after publish, only if an Analytics export exists |
| `learnings.md` | producer | after G6 / G7 |
| `media/` | human recordings | G4 (gitignored) |
| `<id>.fcproj` | editor-lead via FilmCraft | G5 (gitignored) |

`brief.md` headings: working title, angle, promise (one sentence), audience, why this week, sources / Dot notes, must-cover, must-avoid, target runtime, **gate log**.

Gate log (bottom of `brief.md`), one row per decision:

| Gate | Date (IST) | Decision | Notes |
|---|---|---|---|
| G1 | 2026-12-19 | passed | angle narrowed to small merchants |

`script.md` sections: estimated time, VO, on-screen text, b-roll / graphic, source key (matches `fact-log.md`).

## Hierarchy (do not skip leads)

```
producer (haiku, main thread)
├── script-lead (opus)
│   ├── script-writer (opus)
│   ├── hook-critic (opus)
│   └── fact-checker (sonnet)
├── editor-lead (opus)
│   ├── cuts-editor (sonnet)
│   ├── animation-editor (sonnet)
│   └── sound-editor (sonnet)
├── qa-reviewer (sonnet)              # independent; never edits
└── retention-researcher (sonnet)     # reads Dot; does not replace Dot
    └── analytics-agent (sonnet)      # skip until an Analytics export exists
```

- **producer** creates the episode folder, names the active gate, delegates to leads only, and **stops** until the human says the gate is passed.
- **script-lead** owns outline + locked script. Writer, hook-critic, and fact-checker report to script-lead. They do not rewrite the brief, skip the lead, or touch FilmCraft.
- **editor-lead** owns the FilmCraft edit plan and MCP session. Cuts / animation / sound work in their lane only and never export.
- **qa-reviewer** does not cut, mix, or restyle. Report only. Its FilmCraft edit tools are blocked in its frontmatter.
- **retention-researcher** consumes Dot research and public retention patterns, and is the only agent that calls **analytics-agent**.
- Specialists have `Agent` disallowed, so they cannot delegate further. Leads keep it.

Delegation uses scoped subagent names, for example `videodesk-agents:script-writer`. Nesting needs Claude Code v2.1.219+ (default depth 3: producer → lead → specialist).

Specialists never mark a gate passed. Only the human does.

## Gates (hard stops)

| Gate | Name | Ready when | Human does |
|---|---|---|---|
| **G1** | Topic / angle | `brief.md` has one promise, audience, why-this-week | Approve or reject the brief |
| **G2** | Outline | `outline.md` beats + 4–7 chapters, 10–12 min | Approve structure |
| **G3** | Locked script | `script.md` + `hook-notes.md` (pass) + `fact-log.md` with no open P0 | Lock script; no recording before this |
| **G4** | Record batch | Every G3-locked episode not yet recorded, with its VO / shot list | Record the batch; drop files in each `episodes/<id>/media/` |
| **G5** | Cut / picture lock | `edit-plan.md`; FilmCraft sequence matches script; local export only | Picture lock |
| **G6** | QA | `qa-report.md`; P0 = 0 | Accept, or send back to editor-lead |
| **G7** | Human publish | `packaging.md` (titles, thumbnail text, description, chapters) | Human uploads. Agents do not. |

If a specialist finds a blocker, they report to their lead. The lead reports to producer. Producer restates the gate and waits.

Cadence: about one video a week, so a G4 batch is usually 2–4 locked scripts.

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
