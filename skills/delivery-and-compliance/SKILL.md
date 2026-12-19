---
name: delivery-and-compliance
description: YouTube claims, licensed music, fair-use labels, and the no-auto-publish rule. Use at G5–G7 and whenever third-party footage is in the cut.
---

# Delivery and compliance

## Never auto-publish

Agents **do not**:

- Upload to YouTube (Studio, Data API, unofficial uploaders, `yt-dlp` reverse, browser automation)
- Schedule, set visibility, or “hit publish”
- Change titles/thumbnails on a live listing unless the human is doing G7 themselves

Local `file.exportMedia` is allowed. G7 is human-only.

## Music and SFX

- Only licensed beds (YouTube Audio Library, Epidemic/Artlist if the friend has a seat, or original).
- Brand skill paths that are still **TODO** mean: **no bed**, not a pirate mp3.
- Keep a line in `edit-plan.md`: track name, source, license.
- Vocal music under VO is a claims magnet; instrumental only.

## Third-party video

- News explainers may show short clips for commentary. Keep them short, labeled on screen (`Source: …`), and tied to the VO critique/explanation.
- Do not drop a full song MV, a film scene, or a competitor’s video as b-roll “because it’s on YouTube”.
- Screenshots of apps/products: OK for commentary; don’t strip watermarks from paid terminals.

## Claims and on-screen facts

- `fact-log.md` P0s must be closed before G3 and re-checked at G6 if on-screen.
- Finance: not investment advice. Prefer “this is what the circular says” over “buy this”.
- If a number will age (repo rate, app ranking), put the **as-of date** on screen.

## YouTube listing (human pastes)

Agents may draft; human pastes at G7:

- Title / description / tags via `title-thumbnail-packaging`
- First chapter `0:00`
- No misleading “GIVEAWAY” / fake urgency
- Do not claim “YouTube will not claim this” — we cannot know

## Export

`file.exportMedia` with `wait: true`. If `offlineMedia` is non-empty, treat as P0 until relinked. Do not upload the file.
