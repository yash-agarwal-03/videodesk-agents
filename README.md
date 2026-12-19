# VideoDesk Agents

Personal Claude Code plugin for a friend’s long-form YouTube explainers (10–12 minutes, English, Indian audience, tech / finance / news). **Not an Aditya Birla repo.**

Agents draft scripts, drive FilmCraft on macOS, run independent QA, and log learnings. A human approves every gate. **Agents never upload or publish.**

Repo: https://github.com/yash-agarwal-03/videodesk-agents

## Requirements

- Claude Code **v2.1.219 or later**. Leads delegate to specialists through nested subagents (default depth 3). Do not set `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH=1`, which turns nesting off.
- FilmCraft for macOS (`/Applications/FilmCraft.app`) for the edit stage (G5).
- Optional local tools for QA: `ffmpeg` / `ffprobe`, `whisper`, `yt-dlp`.

## Run

Work from a channel folder that holds `episodes/`. This repo works as that folder.

Start the session **as the producer**, so the producer is the main thread and can ask you at each gate:

```bash
cd "/path/to/videodesk-agents"
claude --plugin-dir . --agent videodesk-agents:producer
```

Then say, for example: “New episode: UPI settlement delays, angle: what changes for small merchants.”

Reload after edits with `/reload-plugins`. Skills run as `/videodesk-agents:<skill>` (for example `/videodesk-agents:filmcraft-mcp`). Agents can be mentioned as `@agent-videodesk-agents:<name>`.

`CLAUDE.md` loads as project context only when Claude runs from this folder (Claude Code does not load a plugin-root `CLAUDE.md` for an installed plugin). The producer prompt repeats the gate rules, so the pipeline still holds when the plugin is installed elsewhere. `claude plugin validate` warns about this file; that warning is expected.

## Install from GitHub (HTTPS)

This repo is also a one-plugin marketplace:

```bash
claude plugin marketplace add https://github.com/yash-agarwal-03/videodesk-agents.git
claude plugin install videodesk-agents@videodesk-agents
claude --agent videodesk-agents:producer
```

## FilmCraft MCP

Register the CLI that ships inside the app (pick **one** route):

```bash
claude mcp add filmcraft -- /Applications/FilmCraft.app/Contents/MacOS/filmcraft-cli mcp
```

or copy `.mcp.json.example` to `.mcp.json` (gitignored) so the plugin starts it. Tool names differ by route: `mcp__filmcraft__*` for `claude mcp add`, `mcp__plugin_videodesk-agents_filmcraft__*` for the plugin file. Agent tool limits cover both.

In FilmCraft, turn on **Settings › AI Integrations › Let AI agents use this window**. Agents cannot turn it on themselves. If you use the separate `filmcraft-cli-<version>-macos-<arch>.zip`, register that binary’s absolute path instead.

## Team

| Layer | Who | Model |
|---|---|---|
| Orchestration | `producer` | haiku |
| Script | `script-lead` → `script-writer`, `hook-critic`, `fact-checker` | opus → opus, opus, sonnet |
| Edit | `editor-lead` → `cuts-editor`, `animation-editor`, `sound-editor` | opus → sonnet ×3 |
| Independent QA | `qa-reviewer` (cannot run FilmCraft edit tools) | sonnet |
| Research / learn | `retention-researcher` → `analytics-agent` | sonnet → sonnet |

Dot (the friend’s existing news researcher) will plug in later on a Mac mini. Its notes go in `episodes/<id>/dot-brief.md`. This pack reads Dot; it does not replace Dot.

The interface is markdown under `episodes/<id>/`. FilmCraft `.fcproj` files are the NLE project, driven via MCP — not a custom `timeline.json` interchange.

## Gates

G1 topic/angle → G2 outline → G3 locked script → G4 record batch → G5 picture lock → G6 QA → G7 human publish. Details in `CLAUDE.md`.

## GitHub and this Mac

- Personal repo under **yash-agarwal-03**, **HTTPS only**. This repo’s local git config rewrites `git@github.com:` to `https://github.com/`.
- `~/.ssh/id_ed25519` on this Mac is the **Bitbucket work key**. Never use it for GitHub.
- Never push this plugin to Aditya Birla Bitbucket. Never `git init` inside `~/Desktop/Workspace Repo` company projects.

## Hard rules

- Human gate at G1–G7. Agents stop and wait.
- Never upload to YouTube, schedule, or publish.
- Claude models only (opus / sonnet / haiku as set per agent). Do not route this pipeline through Grok.
- Keep secrets, media, and `.fcproj` files out of git (see `.gitignore`).
