# rec-10 v1.0: provenance

Health check, the template explained: the release version. Edit: cl-2.services.video-editor-4@dinis gen 2 (https://claude.ai/code/session_01Kw9UwEK9vqXLqfQVBhWfQq) for cl-2.services.video@dinis. Basis: Dinis Cruz, typed in this session about 23:50 UTC 16 Dec 2026, verbatim: "I like rec 10 , and gif the version to release, can you add the digital me figure to the first slide

Then send it to social for release on the next slot tomorrow". Build stamp 2026-12-16T23:56Z; on-screen stamp "rec-10 v1.0 · 2026-12-16" (no "draft").

## What changed from v0.1

1. First card: the Digital Me figure beside (landscape) or below (portrait) "What's changed since last time?", with the line "Meet Digital Me: tap a body area, then choose a number." (the site's own instruction, "Tap a body area, then choose a number."). The figure is a screenshot of the live site's Digital Me canvas only (canvas.desk-twin), Synthetic data example "Sam", rotation 25 degrees, signed out, guard.js on (build/figure.js; build/figure-25.png, sha256 28bc43d5...0655).
2. Stamp without "draft".
3. Headings use the installed Inter family (fonts-inter) in place of v0.1's inter.woff2, which was not in the vault; same weights as v0.1.
Nothing else: same script, voice, music, transitions, plan and timings.

## Outputs (vault 1xbx1xfl head ec1b8fe2c9f0, recordings/rec-10-health-check-template/v1.0/)

| File | sha256 |
|---|---|
| rec-10-v1.0.mp4 | 2cdf9da450fd8fe8c4cf42432c8d2aa1352e7ee95d49008c568e844154232c11 |
| rec-10-v1.0-portrait.mp4 | ac34871cdd039981a655415d4ddd76fe2faa42360961c0b7e6040a9015aca03c |
| rec-10-v1.0.srt | cad1f8e5fb23d048a8d8528c8f3e9917cc7a215d9c58aab1627dc10a1efe8413 (identical to v0.1) |
| rec-10-v1.0-captions-landscape.ass | 8709e59168c45a8d4dc49ecb73a1da8b8a6e7ea4216a8dee4f795c37a6a5c76c (identical to v0.1) |
| rec-10-v1.0-captions-portrait.ass | 96ac9b1307e19634a8460a43324bd625d1b3af3577593f7e76e63f9d5601fb36 (identical to v0.1) |

Both 171.82 s (2:52), 30 fps, -15.8 LUFS integrated. Landscape 1920x1080, portrait 1080x1920.

## Sources

- Screen: v0.1's captures were not in the vault, so the 11 shots per layout were recaptured from the live site (v0.1.213) with v0.1's build/capture.js and guard.js unchanged, between about 23:57 UTC 16 Dec and 00:06 UTC 17 Dec: fresh context, never signed in, Synthetic data only; a page is refused if email-shaped text stays visible (none was). As in v0.1, two scripted steps did not run (the 2D switch; opening the linked questions). The /changes/ shot now shows entries up to v0.1.213 (16 Dec); the narration's "210 versions, from the eleventh to the fifteenth of December" counts the history to 15 Dec, as fact-checked by the video agent.
- Captions: reused from v0.1 (checked there). Valid because the timeline is identical: the voice files give the same durations, and build.py stops if the total or any voice placement differs from v0.1's timeline.json (total 171.82 s, chapters 0:20, 0:36, 1:30, 1:58, 2:24).
- Narration, music, transitions: as v0.1 (vault audio/, music/, higgsfield/transitions/). No new paid generation for v1.0.

## Checks

Redaction OCR on every unique frame (mpdecimate), at 2x, tesseract --psm 11, OMP_THREAD_LIMIT=1, three passes (build/ocr_check.sh, ocr_lift.sh, ocr_dark.sh). Patterns: email-shaped text, session links, token prefixes, long hex and digit runs, plus "signed in", "end session" and example.org/.com.

| Layout | Frames | Plain | Lifted | Dark-lifted |
|---|---|---|---|---|
| Landscape | 1899 | 216 | 5 | 212 |
| Portrait | 2117 | 118 | 4 | 141 |

Every hit read in context; none is an address, key, id or session link:
- "signed in": all from the site's own sentence "Use fictional answers even when signed in. No cookies," (privacy note on the visit page). No "Signed in" status, "End session" or example address appears.
- 12-digit runs (portrait, 3 plain and 14 dark-lifted): the rows of rating dots on the History and Review pages read as 0s and 8s.
- "Gho_" (portrait, 1 plain): the public changelog's "Site__Agent__Health" misread.

Positive control (ctl clip from a v1.0 frame, three addresses added): stamp colour #8fb0b4 at 14 px and very dim #2a4f58 at 16 px on the dark panel, pale grey (175,182,182) at 12 px on the white page. Plain: none; lifted: the stamp-colour and dim ones; dark-lifted: the pale one. Together the three passes found all three.

Visual check of sampled frames in both layouts (first card, frames, cards, end card). Shown to Dinis in this session. Independent check by cl-2.services.video before release; release through social on Dinis's word above.
