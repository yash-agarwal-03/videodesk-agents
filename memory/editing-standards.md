# Editing standards — 10–12 min English explainers

Audience: India. Topics: tech, finance, news. Cadence: ~1 video/week. Picture lock after a locked script (G3) and a record batch (G4).

Read this before outline, script, or FilmCraft work. Channel-specific brand tokens live in the `brand-style-guide` skill (many still TODO).

## Runtime

- Target **10:00–12:00** program length (not including end-screen linger).
- Spoken script: about **1,400–1,800 words** (roughly 140–160 words a minute). Past ~1,900 words, cut a beat instead of talking faster.
- Chapters: 4–7, each with a reason to stay. YouTube needs at least three chapters, each at least 10 seconds long, with the first at `0:00`.

## Hook (0:00–0:30)

- First **20–30 seconds** must make the promise concrete: what changes for the viewer, or what breaks if they ignore this.
- No greeting, no “before we start”, no logo sting longer than ~1s, no subscribe CTA in the hook.
- Pattern: tension or specific number → who this is for → the map of the video.
- On-screen text in the hook: short, high contrast, not a transcript dump. Hindi/English mix only if the friend actually speaks it; default VO is English.
- `hook-critic` owns this window. Cuts-editor protects it in the timeline (no cold 8s of talking head before the title card).

## Pacing (after the hook)

- Talking-head phrases: cut breaths and false starts; keep a human pause at idea boundaries.
- Hard cut on meaning, not on every blink. Jump-cut density should drop in dense explanation so the viewer can think.
- Insert a **pattern interrupt** (b-roll, diagram, lower-third, screen recording) at least every **20–40 seconds** of A-roll. News explainers can go denser; finance explainers should not flash-cut through a definition.
- Cold opens of other people’s clips: keep fair-use / commentary tight; label source on screen (delivery-and-compliance skill).
- Mid-video rehooks around 40–60% runtime: “two things people get wrong”, not a second intro.

## Picture

- Sequence: **1920×1080**, 25 or 30 fps (match the camera). Record that choice in `edit-plan.md`.
- A-roll on V1, b-roll / screens on V2, titles / lower thirds on V3 (or graphics track). Do not bury VO under a graphic with no hole.
- Lower thirds: name + one-line credential. Hold ≥ 3s. Safe margins: keep text inside ~10% of frame edges (no YouTube UI collision on the bottom-right).
- Screen recordings: cursor visible, zoom to the relevant UI, freeze on the number the VO names.
- Avoid stacked emoji in titles; FilmCraft’s text engine may not draw them.

## Sound

- VO is king. Music bed under VO: duck **~12 to 18 dB** (Essential Sound ducking or clip gain). Bed only, no competing vocal samples.
- Target integrated loudness **−14 LUFS** on YouTube export (`file.exportMedia` `loudnessLufs: -14`).
- SFX: whooshes only on real spatial moves (zoom, card in). Never on every cut.
- Room tone under jump cuts. Do not leave digital silence.
- Licensed music only. See `delivery-and-compliance`. Placeholder bed paths are TODO in the brand skill.

## Retention (research, not fake curves)

Until this channel has Analytics:

- Use public patterns: the steepest loss is in the first 30s; another dip often comes at a slow transition (“anyway…”, a second intro); chapter names that give away the payoff remove a reason to keep watching.
- `retention-researcher` may cite **other** videos’ public graphs only with source URLs, and must not invent percentages for *this* channel.
- After Analytics exists, retention-researcher calls `analytics-agent`, which writes episode `analytics.md`; lesson candidates go to the producer and the human. Editing standards here change only from **confirmed** L-ids, not from one noisy video.

## QA bar (G6)

P0 (must fix): wrong fact on screen, VO differs from the locked script, music louder than VO, unlicensed or unsafe clip, greeting hook, export not 1080p 16:9, offline media in the export.

P1: lower-third typo, late title card, unducked bed for > 2s, missing source label on a chart, loudness more than 1 LU off −14.

P2: taste, alternate b-roll, tighter pause.

QA reports; editor-lead fixes.
