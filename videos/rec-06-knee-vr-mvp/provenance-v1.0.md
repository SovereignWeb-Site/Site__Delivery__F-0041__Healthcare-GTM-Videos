# rec-06 v1.0 (final): provenance

v1.0 is the final of rec-06, Knee VR, the MVP explained: landscape from v0.1, portrait from v0.2, with the one change Dinis Cruz asked for when he approved it (relayed verbatim by cl-2.services.video@dinis, 14:25 UTC 15 Dec 2026): "the rec-06 Knee VR MVP is just about perfect, the only small change (as you create the final version) is that small little movements that where added to the last slides (well that is where I really noticed them), don't really work since they are not smooth and gitter on the screen a bit (which makes the text harder to read) so I would just remove them, since by then, the readers is reading in more detail what is there". Build stamp 2026-12-15T14:21Z (UTC); on-screen stamp "rec-06 v1.0 · 2026-12-15" (no "draft"). Everything in the v0.1 and v0.2 provenance still applies except the changes below.

## Changes

1. The slow 2% zoom on the intro, credits and end cards is removed: every card is held still, with its 0.5 s fade in and out kept (build/build.py, card_seg). Check: two frames of the end card 14 s apart, compared above the caption area, PSNR 54.4 dB in v1.0 landscape and 56.4 dB in portrait (encoder noise only) against 18.4 dB in v0.1 (the zoom). Intro and credits cards: 52.7 dB and 47.6 dB across 5 to 7 s.
2. Stamp "rec-06 v1.0 · 2026-12-15" on every frame and card, no "draft"; credits card shows "built 2026-12-15T14:21Z".
3. Nothing else: the voice timelines are byte for byte those of v0.1 (landscape) and v0.2 (portrait); the captions (srt and ass) have the same sha256 as v0.1 and v0.2; timeline and chapters unchanged.

## Outputs

| File | What | sha256 |
|---|---|---|
| rec-06-v1.0.mp4 | landscape 1920x1080, 30 fps, 194.76 s (3:15), -16.0 LUFS, LRA 5.6 LU, peak -2.7 dBFS | f82f2b4ae716312ca0e1c29969ce2059bd67495838c3a824ca289986e110e0dd |
| rec-06-v1.0-portrait.mp4 | portrait 1080x1920, 30 fps, 173.17 s (2:53), -15.9 LUFS, LRA 5.3 LU, peak -3.1 dBFS; text within y 270 to 1580, left of x 900 | c49d948001207f35e90885d7ad77cf2c6fad785d654530afb7fa5afce3019893 |
| rec-06-v1.0-landscape.srt | plain captions, landscape timeline | e50ff0ed12dfe9841775b7f36aa6acba60d3d336773b59c214f07cbf3bae70d6 |
| rec-06-v1.0-portrait.srt | plain captions, portrait timeline (N11 and N13 not in this cut) | 51bf3420d79c9e31b463b7520973623b261a715909e6f401f5fefbc5f72145ec |
| rec-06-v1.0-captions-landscape.ass | word-by-word captions as burned | 963324d863552d20cada88258587cca0933bc0ca153632d023b84348a4f7818b |
| rec-06-v1.0-captions-portrait.ass | word-by-word captions as burned | 2493c3a072e075dd4618857b219e6bbbafdc526029cb5bf2105a4625d30705a6 |

Chapters, landscape: What it is 0:09, Anatomy classroom 0:45, 3D explorer 1:16, MRI walkthrough 1:36, How it was built 2:10, Try it now 2:55. Portrait: 0:08, 0:44, 1:15, 1:35, 2:03, 2:35.

## Checks on v1.0

- Redaction OCR, plain pass (build/ocr_check.sh): every unique frame at 2x, tesseract psm 11; landscape 1942 frames, 0 hits ("Knee" read in 1939); portrait 1818 frames, 0 hits ("Knee" read in 1815).
- Redaction OCR, lifted pass (build/ocr_lift.sh, luma x3 then inverted, standard 818c98f): landscape 1942 frames, 0 hits; portrait 1818 frames, 0 hits.
- Pattern for both passes: anything email-shaped, session links, token prefixes (ghp_, gho_, github_pat, sk-), AWS ids, 32+ hex runs, 12-digit runs, riskmandate.ai, noreply. Positive controls as recorded for v0.1 and v0.2 (9 and 12 px, including the faintest text colours #6f8592 and #5f7380): found every time; text sizes and colours are unchanged in v1.0.
- Caption sync: captions and voice are unchanged from v0.1 and v0.2, which measured within 0.06 s at every checked word.

Build: LAYOUTS=L (v0.1 settings) and LAYOUTS=P SKIP=N11,N13 INTRO=8 CREDITS=8 ENDHOLD=2.5 (v0.2 settings), DRAFT=0; build/build_v1.sh runs both. Nothing posted; publishing is Dinis's, through b.social.
