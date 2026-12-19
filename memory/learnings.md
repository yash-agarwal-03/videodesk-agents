# Learnings log

Durable lessons for VideoDesk. Append with the `learnings-memory` skill. Do not invent view counts, CTR, or AVD.

Status: `open` | `confirmed` | `retired`

## L-0001 — Hook before greeting

- **Status:** open
- **Applies:** G3 script, G5 first 30s
- **Lesson:** Do not open with “Hey guys” / channel intro / subscribe ask. First 20–30s must state the promise or the tension.
- **Evidence:** Public YouTube retention practice (opening loss is the steepest); not a channel metric yet.
- **Action:** `hook-critic` fails the draft if the spoken hook starts after a greeting.

## L-0002 — Indian frame of reference

- **Status:** open
- **Applies:** G1–G3
- **Lesson:** Default examples to INR, IST, Indian regulators (RBI, SEBI, TRAI, MeitY) and products people here actually use. US brokerage / IRS / “401k” only when the story is about them.
- **Evidence:** Channel brief (English explainers, Indian audience).
- **Action:** `script-lead` rejects unexplained US-default framing.

## L-0003 — Agents never publish

- **Status:** confirmed
- **Applies:** G5–G7
- **Lesson:** Local `file.exportMedia` is allowed. YouTube upload, scheduler, and “publish” language in commands are forbidden.
- **Evidence:** Product rule.
- **Action:** Any agent asked to upload must refuse and point at G7 (human).

## L-0004 — Drive FilmCraft, do not fake a timeline file

- **Status:** confirmed
- **Applies:** G5
- **Lesson:** Episode markdown + FilmCraft MCP (`.fcproj`) is the interface. Do not write a custom `timeline.json` as interchange; that name is FilmCraft UI state.
- **Evidence:** storytold/filmcraft agents.md; recovered brief.
- **Action:** `editor-lead` uses `project_inspect` / `command_run`, not a homemade EDL JSON.

## L-0005 — Human gate is the only pass

- **Status:** confirmed
- **Applies:** G1–G7
- **Lesson:** Specialists report; leads consolidate; producer restates the gate. Nobody except the human marks a gate passed.
- **Evidence:** Product rule (one video/week, batch record after script lock).
- **Action:** `producer` stops and waits after each deliverable.

## L-0006 — Independent QA does not recut

- **Status:** confirmed
- **Applies:** G6
- **Lesson:** `qa-reviewer` writes `qa-report.md` only. Fixes go back to `editor-lead`.
- **Evidence:** Brief (independent QA).
- **Action:** If QA “just nips a frame”, treat it as a process bug.

## L-0007 — Analytics waits for data

- **Status:** open
- **Applies:** G7+
- **Lesson:** New channel: skip `analytics-agent` until a Studio CSV / Analytics export lands in the episode folder. Do not hallucinate retention graphs.
- **Evidence:** Channel is new.
- **Action:** Retention-researcher says “no analytics file — skip” and does not call analytics-agent, rather than inventing numbers.
