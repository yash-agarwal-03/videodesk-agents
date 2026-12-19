---
name: filmcraft-mcp
description: Drive storytold FilmCraft via MCP (inspect, command_run, import, export). Use for G5 edits. No custom timeline.json. Never upload.
---

# FilmCraft MCP

NLE is **storytold/FilmCraft**. Projects are `.fcproj` (UTF-8 JSON). Drive the engine with MCP. **Do not invent a `timeline.json` interchange** — that filename is FilmCraft UI state only. Pipeline files stay `episodes/<id>/*.md`.

Docs: `research/prior-art.md`, [agents.md](https://github.com/storytold/filmcraft/blob/main/docs/agents.md), [control-protocol.md](https://github.com/storytold/filmcraft/blob/main/docs/control-protocol.md).

## Connect (macOS)

CLI (preferred):

`/Applications/FilmCraft.app/Contents/MacOS/filmcraft-cli`

or the separate `filmcraft-cli-*-macos-*.zip` binary.

```bash
claude mcp add filmcraft -- /Applications/FilmCraft.app/Contents/MacOS/filmcraft-cli mcp
```

Copy `.mcp.json.example` to `.mcp.json` for this project. Modes:

| Args | What it drives |
|---|---|
| `mcp` | Live window |
| `mcp --headless` | In-process, no window |
| `mcp --project /ABS/path.fcproj` | That project, headless |
| `mcp --bridge 127.0.0.1:9886` | Deprecated |

**Settings › AI Integrations › Let AI agents use this window** must be on. Agents cannot turn it on (`prefs.set` refuses `integrations` keys).

Default agent folders: `Documents/ArtCraft/Agents/FilmCraft`. **Not confined yet** (#4289). Still import only from the episode `media/` folder.

## Tools

| Tool | Args | Notes |
|---|---|---|
| `project_inspect` | (none) | Bins, items, ids, active sequence |
| `sequence_inspect` | (none) | Tracks, clips, ticks/frames, effects, markers, playhead. 254016000000 ticks = 1s |
| `doc_inspect` | (none) | Both of the above |
| `command_list` | `filter`, `enabled_only` | Discover ids |
| `command_run` | `{id, params}` | Undoable |
| `command_batch` | `{steps, stop_on_error}` | Ordered |
| `media_import` | `{paths: ["/abs/..."], bin?, image_sequence?}` | Absolute paths |
| `render_frame` / `render_preview` | `seconds` | PNG, read-only |
| `ui_screenshot` etc. | live/bridge | Optional |

Resources: `filmcraft://document`, `filmcraft://commands`.

**Loop:** inspect → `command_run` → `render_frame` / `ui_screenshot` → `command_run` `{id:"edit.undo"}` if wrong.

Long sequence: `command_run` `{ "id": "sequence.inspect", "params": { "from": {"seconds": 0}, "to": {"seconds": 30} } }`.

## Command ids (real)

Use `command_list` when unsure. Known:

```json
{"id": "file.newSequence", "params": {"name": "Episode", "width": 1920, "height": 1080, "fps": 30}}
{"id": "timeline.place", "params": {"item": 1, "track": "V1", "audioTrack": "A1", "seconds": 0}}
{"id": "timeline.razor", "params": {"seconds": 3.5}}
{"id": "timeline.move", "params": {"moves": [{"clip": 12, "track": "V1", "time": {"seconds": 8}}]}}
{"id": "timeline.slip", "params": {"clip": 12, "deltaFrames": 4}}
{"id": "sequence.addEdit", "params": {"seconds": 3.5}}
{"id": "clip.audioGain", "params": {"mode": "set", "db": -3}}
{"id": "essentialSound.generateDucking", "params": {}}
{"id": "graphics.newText", "params": {}}
{"id": "captions.import", "params": {"path": "/ABS/captions.srt", "name": "English"}}
{"id": "effects.apply", "params": {"effect": "Gaussian Blur"}}
{"id": "markers.add", "params": {}}
{"id": "file.save", "params": {}}
{"id": "file.exportMedia", "params": {"path": "/ABS/episodes/ID/export.mp4", "format": "h264", "wait": true, "loudnessLufs": -14}}
{"id": "edit.undo", "params": {}}
```

`clip.audioGain` requires `db` (empty params error). Tracks are `"V1"` / `"A2"` or ids. Time may be ticks or `{seconds|frame|timecode}`.

Export: `wait: true` for long encodes; poll `jobs.list` / cancel `jobs.cancel` if not waiting. **Do not upload** the file. If `offlineMedia` is non-empty, stop and relink.

## Who may call

`editor-lead` owns the session. `cuts-editor`, `animation-editor`, `sound-editor` run commands in their lane. `qa-reviewer` inspects and renders only. Script team does not open FilmCraft.
