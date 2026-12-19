---
name: title-thumbnail-packaging
description: Titles, thumbnail text, description, and chapters for 10–12 min explainers. Draft after G3, finish before G7 (human publish). Never upload.
---

# Title and thumbnail packaging

Audience: India, English, tech / finance / news. The producer drafts `episodes/<id>/packaging.md`; the human picks, edits, and pastes it into YouTube Studio at G7.

Read first: `brief.md` (promise), locked `script.md`, `hook-notes.md`, `fact-log.md`, skill `brand-style-guide`.

## Title

- One promise, the same one the hook makes. Specific beats clever.
- Use a concrete Indian stake when it is true (UPI, SEBI, RBI, rupee amounts) rather than US-default framing.
- Keep the key words in the first ~50 characters; mobile cuts long titles. YouTube’s hard limit is 100 characters.
- No ALL CAPS, no fake urgency, no “you won’t believe”. Every number in the title must be in `fact-log.md` with status ok.
- Give **3 options**, mark one recommended, and say why in one line. Never predict CTR.

## Thumbnail text

- **3–5 words**, large, high contrast. The thumbnail adds to the title; it does not repeat it word for word.
- One face or one object or one chart. Not a collage.
- Must not contradict the title or promise something the video does not deliver.
- Keep text out of the bottom-right corner, where YouTube shows the duration.
- Brand colours and fonts are still TODO in `brand-style-guide`; use its fallback (white type on a dark box).
- Write a one-line brief for the designer or for the friend: shot, expression, text, colour.

## Description

- First two lines state the promise; they show before “…more”.
- Then chapters, then sources (every URL from `fact-log.md` that backs an on-screen claim), then the music credit and license line from `edit-plan.md`.
- Finance topics: one line saying the video is explanation, not investment advice.
- No keyword dump, no tag spam, no claims about other creators that `fact-log.md` does not back.

## Chapters

- First timestamp `0:00`, at least three chapters, each at least 10 seconds long (YouTube’s rules for chapters to show).
- Use the outline’s 4–7 chapters with times from the picture-locked export, not the script estimates.
- Name each chapter for the question it answers. Do not give away the final payoff in a chapter name.

## `packaging.md` shape

```markdown
# Packaging — <id>

## Titles
1. … (recommended — why)
2. …
3. …

## Thumbnail
Text: …
Brief: …

## Description
…

## Chapters
0:00 …
```

## Never

Do not upload, schedule, or change a live video. Do not post twice to test thumbnails. End screens and cards are set by the human in Studio.
