# Prior art and FilmCraft MCP notes

Researched on this Mac (B2BMLBLR0245) while authoring videodesk-agents. Do not treat this file as a substitute for FilmCraft’s live `command_list`.

## What we are not copying

This plugin was written from the recovered user brief, not from a Windows pack and not from Aditya Birla repos. Public YouTube agent packs were **studied**, not vendored.

## Public agent packs (YouTube / script)

| Pack | What it is good for | What we did not take |
|---|---|---|
| [ahmedsakri/youtube-agent-pro](https://github.com/ahmedsakri/youtube-agent-pro) | Claude plugin + skills (`yt-script`, `yt-package`, `yt-retention`, `yt-analytics`) and five subagents (producer, strategist, packager, analyst, editor). Explicitly **does not upload**. | Python scoring tools, Shorts-first defaults, OpenAI edition. Our hierarchy is script-lead / editor-lead plus independent QA. |
| [utillayer/youtube-agent-skill](https://github.com/utillayer/youtube-agent-skill) (also [Jakeschincariol/youtube-agent-skill](https://github.com/jakeschincariol/youtube-agent-skill)) | `/yt-research` two-pass fact check, scored hooks, `/yt-edit` cut lists from transcripts, `/yt-retention`. Warns that hook scores are **heuristics, not view predictors**. Does not publish. | Bundled `hookscore.py`. We critique the first 20–30s in `hook-notes.md` instead of shipping a fake scorer. |
| [frzxw/scriptwriting](https://www.claudepluginhub.com/plugins/frzxw-scriptwriting-plugins-scriptwriting) | Independent `script-critic` that reports without rewriting. | Short-form / storyboard focus. Our critic is hook-only; structure stays with script-lead. |

Useful shared norms we kept: human-in-the-loop, no uploader, no invented metrics, fact-check as a separate pass, packaging (title/thumbnail) as its own skill.

## FilmCraft (storytold/filmcraft)

Canonical docs:

- https://github.com/storytold/filmcraft — NLE; projects are `.fcproj` (UTF-8 JSON).
- https://github.com/storytold/filmcraft/blob/main/docs/agents.md — MCP server, tools, export wait/cancel, agent folders.
- https://github.com/storytold/filmcraft/blob/main/docs/control-protocol.md — command ids, ticks, mixer/gain, captions/graphics.
- MCP implementation: `crates/automation/src/server.rs`.

### CLI on macOS

| Install | Binary |
|---|---|
| FilmCraft.app | `/Applications/FilmCraft.app/Contents/MacOS/filmcraft-cli` |
| Separate zip | `filmcraft-cli-<version>-macos-<arch>.zip` (use that absolute path) |

Register with Claude Code:

```bash
claude mcp add filmcraft -- /Applications/FilmCraft.app/Contents/MacOS/filmcraft-cli mcp
```

**Settings › AI Integrations › Let AI agents use this window** must be on. Nightly builds that cannot take agents in-window should use `mcp --headless`.

| Mode | Command | Drives |
|---|---|---|
| Live | `filmcraft-cli mcp` | Open window (via `agent-connection.json`) |
| Headless | `filmcraft-cli mcp --headless` / `--demo` / `--project /abs/path.fcproj` | In-process engine, no window |
| Bridge (deprecated) | `filmcraft-cli mcp --bridge 127.0.0.1:9886` | App started with `--control` |

`--data-dir DIR` is allowed. There is **no** `--automation-read-root` yet (storytold #4289). Headless MCP is **not folder-confined**. Default agent folders: Settings › AI Integrations, else `Documents/ArtCraft/Agents/FilmCraft`, with `"confined": false`.

Agents cannot turn integrations on via `prefs.set` / `ui.set`.

### MCP tools (real names)

| Tool | Purpose |
|---|---|
| `command_list` | Catalog: id, params, enabled (`filter`, `enabled_only`) |
| `command_run` | `{id, params}` — undoable edits |
| `command_batch` | `{steps: [{id, params}], stop_on_error}` |
| `doc_inspect` | Project tree + active sequence in one call |
| `project_inspect` | Bins, items, ids, types, durations, active sequence |
| `sequence_inspect` | Tracks, clips (ticks + frames), effects, transitions, markers, playhead, selection. 254016000000 ticks = 1 second |
| `media_import` | `{paths: ["/abs/..."], bin?, image_sequence?}` → engine `file.import` |
| `render_frame` / `render_preview` | PNG at `seconds`; read-only (does not move playhead) |
| `ui_inspect` `ui_elements` `ui_click` `ui_drag` `ui_key` `ui_type` `ui_screenshot` `ui_control` | Live/bridge UI |

Resources: `filmcraft://document`, `filmcraft://commands`.

Typical loop: inspect → `command_run` → `render_frame` / `ui_screenshot` → `edit.undo` if wrong.

Long sequences: `command_run` id `sequence.inspect` with `from` / `to` (ticks, `{seconds}`, `{frame}`, or `{timecode}`).

### Commands we actually use (not a fake schema)

Discover unknowns with `command_list` (`filter: "title"` etc.). Documented / observed ids:

| id | Use |
|---|---|
| `file.newSequence` | `{name, width, height, fps}` e.g. 1920×1080, 25 or 30 fps |
| `file.import` | Prefer MCP `media_import` |
| `file.save` / `file.saveAs` | Persist `.fcproj` |
| `timeline.place` | `{item, track, audioTrack?, seconds}` — picture on `track`, sound on `audioTrack` |
| `timeline.razor` | Cut at `seconds` or ticks |
| `timeline.move` | `{moves: [{clip, track, time}], insert?, linked?}` |
| `timeline.slip` / `timeline.slipPreview` | Fix motion-blurred first frames |
| `timeline.trim` / `sequence.addEdit` | Trim / add edit on frame grid |
| `clip.replaceFromBin` | Swap media |
| `clip.audioGain` | `{clips?, mode: set\|adjust\|normalizeMax\|normalizeAll, db}` |
| `essentialSound.set` / `essentialSound.generateDucking` | Dialogue vs music |
| `mixer.setStrip` / `clipMixer.set` | Track mix |
| `graphics.newText` / `graphics.setCharStyle` / `graphics.template.set` | Titles, lower thirds |
| `captions.import` | `{path, name}` SRT/WebVTT |
| `captions.setStyle` / `captions.select` | Caption look / selection |
| `effects.apply` | `{effect: "Gaussian Blur"}` (or engine name) |
| `markers.add` / `markers.edit` / `markers.exportCsv` | Review marks |
| `file.exportMedia` | `{path, format, wait: true, loudnessLufs: -14, preset?}` — **do not upload** |
| `edit.undo` | Revert a bad command |
| `jobs.list` / `jobs.cancel` | Long export progress |

YouTube loudness target commonly passed as `loudnessLufs: -14` on `file.exportMedia`.

### What `timeline.json` is not

Do **not** invent a VideoDesk `timeline.json` interchange. FilmCraft’s project on disk is `.fcproj` (UTF-8 JSON). Any `timeline.json` beside the UI is FilmCraft UI state, not this pipeline’s source of truth. The pipeline contract is `episodes/<id>/*.md` plus MCP against the open / headless project.

## Dot

Dot is the friend’s existing news/research agent. This pack authors against a future Mac mini hookup: drop Dot output into `episodes/<id>/dot-brief.md`. Script-lead, fact-checker, and retention-researcher read it. No agent here should re-implement Dot’s news crawl.

## Claude Code mechanics this pack relies on

Checked against https://code.claude.com/docs/en/sub-agents and https://code.claude.com/docs/en/plugins/components.

- **Nested subagents.** Since Claude Code v2.1.219 a subagent can spawn its own subagents, up to three layers below the main conversation by default (`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`; `1` turns nesting off). Run as `--agent videodesk-agents:producer`, the chain is producer (main) → lead (1) → specialist (2). Earlier versions could not nest, which is why some older packs chain everything from the main conversation.
- **Specialists cannot delegate.** Every specialist lists `Agent` in `disallowedTools`. Leads and retention-researcher keep it.
- **Models on nested agents.** A nested subagent with its own `model` field runs on that model; only `inherit` / no field falls back to the parent’s model. Every agent here sets `model`, so a haiku producer does not drag the opus leads down.
- **Main-thread agent.** `claude --agent <plugin>:<name>` runs the session as that agent. Subagents cannot use `AskUserQuestion`, so gates are asked from the main thread.
- **Plugin agent fields.** Supported: `name`, `description`, `model`, `effort`, `maxTurns`, `tools`, `disallowedTools`, `skills`, `memory`, `background`, `omitClaudeMd`, `isolation`, `color`. Plugin agents ignore `permissionMode`, `hooks`, and `mcpServers`.
- **MCP tool names.** `claude mcp add filmcraft` gives `mcp__filmcraft__<tool>`. A server from the plugin’s own `.mcp.json` gives `mcp__plugin_videodesk-agents_filmcraft__<tool>`. `disallowedTools` lists both forms.
- **CLAUDE.md.** A plugin-root `CLAUDE.md` is not loaded for an installed plugin (`claude plugin validate` warns). It does load as project context when Claude runs from this folder. Gate rules are repeated in the producer prompt for that reason.
- **Marketplace.** `.claude-plugin/marketplace.json` lists this repo’s root (`"source": "./"`) so `claude plugin marketplace add https://github.com/yash-agarwal-03/videodesk-agents.git` works over HTTPS.

## Models

User preference: high-end Claude, not Grok. Mapping in this plugin: producer = haiku; script-lead / writer / hook-critic / editor-lead = opus; everyone else = sonnet.
