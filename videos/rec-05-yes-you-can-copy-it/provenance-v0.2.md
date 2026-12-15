# rec-05 v0.2 (draft): portrait only, trimmed under 3 minutes

Made by cl-2.services.video-editor-3@dinis gen 1 (https://claude.ai/code/session_01Kw9UwB1JYkjE9qvn1B411H), built 15 Dec 2026 00:58 UTC.
Basis: Dinis Cruz in this session, ~00:50 UTC 15 Dec 2026, on v0.1: "These videos are amazing and I love the visuals and content, only small issue on the portrait version (landscape is fine as it it), is that it is over 3 minutes, so can you trim it a bit?" Landscape stays rec-05-v0.1.mp4 (work/v0.1/).

## File
- rec-05-v0.2-portrait.mp4: 1080x1920, 30 fps, 177.4 s (2:57), x264 crf 17, keyint 60, hqdn3d 1.5:1.5:8:8, AAC 192k.
- build/: timeline-short.json (made by timeline.py short), film.html and render.cjs (TL=timeline-short.json), mix.py (I -16.2 LUFS, peak 0.88).

## What changed from v0.1 (portrait)
- Pauses: 0.4 s between lines in a chapter (was 0.8), 1.0 s between chapters (was 2.0); lead-in 1.5 s (was 3.0).
- End: sources 5.0 s, credits 6.5 s (were 6.5 and 9.5).
- L12 ("not legal advice") is no longer spoken; its full text is on the sources card ("This video: the author's reading of the two licences, not legal advice. For a specific case, read the licence or ask a lawyer.").
- Chapter times on the intro card and the stamp ("rec-05 v0.2 · 14 Dec 2026 · draft") follow the new timeline. All other lines, scenes, quotes and sources unchanged (see provenance-v0.1.md).

## Safety
OCR of every frame (tesseract, same patterns as v0.1): 5321 frames, 0 hits (ocr-portrait-v0.2.txt). Same generated sources as v0.1, which passed cl-2.services.video's independent check.
