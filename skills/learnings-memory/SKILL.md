---
name: learnings-memory
description: How to append VideoDesk L-id lessons to memory/learnings.md. Use after G6/G7 or when a rule is confirmed. No fake metrics.
---

# Learnings memory

Two files:

- `memory/learnings.md` — durable, cross-episode (this skill)
- `episodes/<id>/learnings.md` — notes for one video; promote to memory only if they should survive

## ID

Next id is `L-` plus four digits. Scan `memory/learnings.md` for the highest `L-NNNN` and add one. Never reuse a retired id; add a new one and mark the old `retired`.

## Append shape

```markdown
## L-00XX — short title

- **Status:** open | confirmed | retired
- **Applies:** gates / agents
- **Lesson:** one or two sentences. Imperative.
- **Evidence:** what we actually saw (file, date). No invented CTR/AVD.
- **Action:** who must change behavior.
```

## Rules

- Human agrees before a new **confirmed** lesson (producer asks).
- `open` is allowed for practice we are trying (L-0001, L-0002).
- Do not log “retention was 42%” unless `analytics.md` quoted a real export.
- Do not delete history; retire instead.
- Keep the log readable: one lesson per heading, no essays.

## Who writes

Anyone can **draft**. Producer (or the human) accepts into `memory/learnings.md`. Analytics-agent proposes L-ids; it does not silently confirm them.
