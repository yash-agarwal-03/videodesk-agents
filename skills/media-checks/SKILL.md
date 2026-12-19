---
name: media-checks
description: Local ffprobe/ffmpeg/whisper/yt-dlp checks on episode media and exports. Use before G5/G6. Never upload.
---

# Media checks

Run these **on this Mac** against files under `episodes/<id>/media/` or a **local** export. Do not pass files to a cloud transcode API. Do not `yt-dlp` into a company Bitbucket folder. **Never upload** the result.

If a binary is missing, say so and stop; do not pretend you ran it.

## ffprobe — identity

```bash
ffprobe -hide_banner -show_format -show_streams -print_format json "/ABS/PATH"
```

Record: codec, width/height, fps (`avg_frame_rate`), duration, sample rate, channels, loudness tags if any. Flag non-16:9 HD camera files before they hit FilmCraft.

## ffmpeg — loudness (local export)

```bash
ffmpeg -hide_banner -nostats -i "/ABS/PATH/export.mp4" -map 0:a:0 -af ebur128=peak=true -f null - 2>&1 | tail -n 14
```

Read the **Summary** block: `I:` is integrated loudness (LUFS) and `Peak:` under True peak is dBTP. YouTube target is **−14 LUFS** (matches `file.exportMedia` `loudnessLufs: -14`). True peak below **−1 dBTP** is a reasonable QA bar. Do not invent a number if the filter did not run.

Short WAV of a region (local only):

```bash
ffmpeg -ss 00:00:10 -t 20 -i "/ABS/PATH/export.mp4" -vn -ac 2 "/ABS/PATH/scratch-20s.wav"
```

Delete scratch files after QA. Do not commit them.

## whisper — transcript vs script

If `whisper` (or `whisper-cpp`) is installed:

```bash
whisper "/ABS/PATH/export.mp4" --language en --output_dir "/ABS/PATH/qa" --output_format txt
```

Diff against `script.md` VO. List misses as QA P0/P1. Do not send audio to a hosted STT unless the human says so.

For captions, the same command with `--output_format srt` writes an SRT that FilmCraft can take with `captions.import`. Check names, numbers, and Indian terms (lakh, crore, NPCI, SEBI) by hand before importing; speech-to-text often gets them wrong.

## yt-dlp — reference only

Use for **public reference** clips the human already decided are commentary-safe, or to inspect metadata — not to steal a full film.

```bash
yt-dlp --print "%(id)s %(duration)s %(title)s" "URL"
yt-dlp -f "bv*[height<=1080]+ba/b" -o "/ABS/PATH/episodes/ID/media/ref/%(id)s.%(ext)s" "URL"
```

Label the source on screen (delivery-and-compliance). Do not download into `~/Desktop/Workspace Repo`.

## FilmCraft

Import with MCP `media_import` and **absolute** paths. These CLI checks do not replace `render_frame`.
