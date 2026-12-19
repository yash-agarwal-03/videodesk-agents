---
name: filmcraft-mcp
description: Drive storytold FilmCraft via MCP (inspect, command_run, import, export) on macOS. Use for G5 edits and QA frame checks. No custom timeline.json. Never upload.
---

# FilmCraft MCP

The NLE is **storytold/FilmCraft**. Projects are `.fcproj` files (UTF-8 JSON). Drive the engine through MCP. **Do not invent a `timeline.json` interchange** — that filename is FilmCraft UI state only. Pipeline files stay `episodes/<id>/*.md`; the edit lives in `episodes/<id>/<id>.fcproj`.

Sources: `research/prior-art.md`, [docs/agents.md](https://github.com/storytold/filmcraft/blob/main/docs/agents.md), [docs/control-protocol.md](https://github.com/storytold/filmcraft/blob/main/docs/control-protocol.md).

## Connect (macOS)

CLI inside the app: `/Applications/FilmCraft.app/Contents/MacOS/filmcraft-cli`, or the separate `filmcraft-cli-<version>-macos-<arch>.zip` release asset. Always register an **absolute path**; MCP clients do not always get your shell `PATH`.

```bash
claude mcp add filmcraft -- /Applications/FilmCraft.app/Contents/MacOS/filmcraft-cli mcp
```

Or copy `.mcp.json.example` to `.mcp.json`. Use one route, not both.

| Command | Drives |
|---|---|
| `filmcraft-cli mcp` | The open FilmCraft window |
| `filmcraft-cli mcp --headless` | An in-process engine, no window |
| `filmcraft-cli mcp --project /ABS/path.fcproj` | That project, headless |
| `filmcraft-cli mcp --bridge 127.0.0.1:9886` | Deprecated bridge |

- In FilmCraft: **Settings › AI Integrations › Let AI agents use this window** must be on. Agents cannot turn it on (`prefs.set` refuses `integrations` keys).
- When FilmCraft is closed, Settings › AI Integrations › *When FilmCraft Is Closed* (or `--when-closed launch|headless|error`) decides what happens. A session that went headless stays headless; restart the MCP server to reach the window.
- Agent folders default to `Documents/ArtCraft/Agents/FilmCraft` and are **not confined** yet (storytold #4289). Read and write only inside the episode folder.

Tool names in Claude Code: `mcp__filmcraft__<tool>` with `claude mcp add`, or `mcp__plugin_videodesk-agents_filmcraft__<tool>` from the plugin’s `.mcp.json`.

## Tools

| Tool | Args | Notes |
|---|---|---|
| `project_inspect` | none | Bins, items with ids, types, durations; active sequence |
| `sequence_inspect` | none | Tracks, clips (`start`/`end`, `sourceIn`/`sourceOut` in ticks and frames, `gainDb`), effects, transitions, markers, playhead, selection |
| `doc_inspect` | none | Both of the above in one call |
| `command_list` | `filter`, `enabled_only` | Command catalog with params and whether each is enabled now |
| `command_run` | `{id, params}` | Runs a command; edits are undoable |
| `command_batch` | `{steps: [{id, params}], stop_on_error}` | Several commands in order |
| `media_import` | `{paths: ["/abs/..."], bin?, image_sequence?}` | Absolute paths only |
| `render_frame` / `render_preview` | `seconds` | PNG of the program frame; read-only |
| `ui_screenshot`, `ui_inspect`, `ui_elements`, `ui_click`, `ui_drag`, `ui_key`, `ui_type`, `ui_control` | — | Live window / bridge only |

Resources: `filmcraft://document`, `filmcraft://commands`.

**Loop:** inspect → `command_run` → `render_frame` or `ui_screenshot` → look → `command_run` `{"id": "edit.undo"}` if wrong.

**Long sequences:** read one stretch at a time:

```json
{"id": "sequence.inspect", "params": {"from": {"seconds": 0}, "to": {"seconds": 30}}}
```

**Time:** 254016000000 ticks = 1 second. Commands also take `{"seconds": n}`, `{"frame": n}`, or `{"timecode": "00:00:02:00"}`. Cuts land on the frame grid.

**Tracks:** `"V1"`, `"A2"`, or a track id. Naming a track the sequence does not have is an error, not a fallback.

## Find a command before you use it

FilmCraft has hundreds of commands. When an id or its params are not listed below, look them up instead of guessing:

```bash
FC=/Applications/FilmCraft.app/Contents/MacOS/filmcraft-cli
"$FC" commands graphics            # search ids
"$FC" describe graphics.newText    # params, menu, enabled now
```

or MCP `command_list` with `filter`. A command sent with missing params errors (for example `clip.audioGain` without `db`); it never opens a dialog for an agent.

## Commands this pipeline uses

```json
{"id": "file.newSequence", "params": {"name": "Episode", "width": 1920, "height": 1080, "fps": 30}}
{"id": "timeline.place", "params": {"item": 1, "track": "V1", "audioTrack": "A1", "seconds": 0}}
{"id": "timeline.razor", "params": {"seconds": 3.5}}
{"id": "sequence.addEdit", "params": {"seconds": 3.5}}
{"id": "timeline.move", "params": {"moves": [{"clip": 12, "track": "V1", "time": {"seconds": 8}}]}}
{"id": "timeline.slipPreview", "params": {"clip": 12, "deltaFrames": 4}}
{"id": "timeline.slip", "params": {"clip": 12, "deltaFrames": 4}}
{"id": "clip.audioGain", "params": {"clips": [12], "mode": "set", "db": -3}}
{"id": "essentialSound.setType", "params": {"clips": [14], "type": "music"}}
{"id": "essentialSound.generateDucking", "params": {"clips": [14]}}
{"id": "captions.import", "params": {"path": "/ABS/episodes/ID/captions.srt", "name": "English"}}
{"id": "effects.apply", "params": {"effect": "Gaussian Blur"}}
{"id": "markers.exportCsv", "params": {"path": "/ABS/episodes/ID/markers.csv"}}
{"id": "file.exportMedia", "params": {"path": "/ABS/episodes/ID/export/ID-v1.mp4", "format": "h264", "wait": true, "loudnessLufs": -14}}
{"id": "edit.undo", "params": {}}
```

Look up params with `describe` before first use of: `graphics.newText`, `graphics.setCharStyle`, `graphics.template.set`, `captions.setStyle`, `essentialSound.set`, `markers.add`, `file.save`, `file.saveAs`.

`clips` may be left out on commands that act on the selection; naming clips is safer because it does not depend on what is selected.

## Save and export

- **Headless sessions start with an empty project.** Save with `file.save` / `file.saveAs` to `episodes/<id>/<id>.fcproj` before the session ends.
- Export with `file.exportMedia` and `wait: true`; it blocks until the file is written. Without `wait`, poll `jobs.list` and stop with `jobs.cancel`.
- Pass options like `loudnessLufs` and `crf` as top-level params, not inside a `settings` object.
- Check `offlineMedia` in the result. A non-empty list means placeholder frames in the export; treat it as a blocker and relink.
- Check `warnings` (for example a one-frame In/Out range; use `range: "entire"`).
- **Never upload the export.** It stays in `episodes/<id>/export/` (gitignored).

## Who may call what

| Agent | FilmCraft access |
|---|---|
| editor-lead | Owns the session, project file, and export |
| cuts-editor, animation-editor, sound-editor | Edit commands in their lane; never export |
| qa-reviewer | Read-only: inspect, `render_frame`, `ui_screenshot` (edit tools blocked) |
| producer, script team, retention-researcher, analytics-agent | None (FilmCraft tools blocked) |
