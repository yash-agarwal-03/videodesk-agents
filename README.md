# VideoDesk Agents

Personal Claude Code plugin for a friend’s long-form YouTube explainers (10–12 minutes, English, Indian audience, tech / finance / news). **Not an Aditya Birla repo.**

Agents draft scripts, drive FilmCraft on macOS, run independent QA, and log learnings. A human approves every gate. **Agents never upload or publish.**

## Install

From this folder (plugin root):

```bash
claude --plugin-dir .
```

Or, in an already-running Claude Code session:

```
/plugin
```

then install from a local path pointing at this directory.

Reload after edits with `/reload-plugins`.

Invoke skills as `/videodesk-agents:<skill>` (for example `/videodesk-agents:filmcraft-mcp`). Mention agents with `@agent-videodesk-agents:producer`.

FilmCraft MCP is not auto-started. Copy `.mcp.json.example` to `.mcp.json` (gitignored) after FilmCraft is installed, then:

```bash
claude mcp add filmcraft -- /Applications/FilmCraft.app/Contents/MacOS/filmcraft-cli mcp
```

Turn on **Settings › AI Integrations › Let AI agents use this window**. If the CLI is the separate zip instead of the `.app`, point the command at that binary’s absolute path.

## GitHub (HTTPS only)

Public repo will live under **yash-agarwal-03**. Clone and push over **HTTPS** (`https://github.com/yash-agarwal-03/...`).

This machine’s `~/.ssh/id_ed25519` is the **Bitbucket work key**. Do not use it for GitHub. This repo’s local git config remaps `git@github.com:` to `https://github.com/` so SSH is never used here.

**Never push this plugin to Aditya Birla Bitbucket.** Never `git init` inside `~/Desktop/Workspace Repo` company projects.

## What this is

| Layer | Who | Model |
|---|---|---|
| Orchestration | `producer` | haiku |
| Script | `script-lead` → `script-writer`, `hook-critic`, `fact-checker` | opus / opus / opus / sonnet |
| Edit | `editor-lead` → `cuts-editor`, `animation-editor`, `sound-editor` | opus / sonnet |
| Independent QA | `qa-reviewer` | sonnet |
| Research / learn | `retention-researcher`, `analytics-agent` | sonnet |

The interface is markdown under `episodes/<id>/`. FilmCraft `.fcproj` files are the NLE project, driven via MCP — not a custom `timeline.json` interchange.

Dot (existing researcher) will plug in later on a Mac mini. This pack consumes Dot’s notes; it does not replace Dot.

## Hard rules

- Human gate at G1–G7. Stop and wait.
- Never upload to YouTube, never schedule, never hit publish.
- Prefer Claude models (opus / sonnet / haiku). Do not route this pipeline through Grok.
- Keep secrets out of git (`.env`, keys, `.ssh`).
