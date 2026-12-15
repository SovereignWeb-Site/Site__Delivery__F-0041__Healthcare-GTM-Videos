# rec-06 v0.2 (portrait): provenance

v0.2 is the portrait cut of v0.1, made for Instagram and YouTube on Dinis Cruz's note in editor-4's session, ~02:40 UTC 15 Dec 2026, verbatim: "And just a note on the portrait movies, make sure they are not they're not longer than 3 minutes. I make sure they're not too much at the top. The text is not too much at the top of the screen, top of the movie, because you need to add a little buffer there for Instagram on little things on YouTube. Same thing with the bottom." The landscape stays at v0.1. Build stamp 2026-12-15T02:46Z (UTC); on-screen stamp "rec-06 v0.2 · 2026-12-15 · draft". Everything in v0.1's provenance still applies except the changes below.

## Changes from v0.1 (portrait only)

1. Length 173.17 s (2:53), down from 194.33 s. Two narration lines are left out: N11 ("There is also a narrated lesson, and a guided tour in six short articles.") and N13 ("Every change is a signed commit, checked for links, valid HTML and accessibility before it goes live. No server code, no cookies, no tracking."). Intro card 9 s to 8 s, credits card 10 s to 8 s, final hold 3.5 s to 2.5 s. The narration of the other 13 lines, the music and the captures are unchanged.
2. Safe zones: every word, logo, caption and the screen sit between y 270 and y 1580 of 1920, and text stays left of x 900, clear of the platforms' top bar, bottom caption and buttons, and the right-hand button column. The top 270 px and bottom 340 px hold only the background. Screen 576x1024 at (252, 336); captions 46 px with their baseline at y 1472; "Now showing" and "Try it now" lines at y 1492 to 1560. Cards (intro, credits, end) use the same band.
3. Chapters on the final timeline: What it is 0:08, Anatomy classroom 0:44, 3D explorer 1:15, MRI walkthrough 1:35, How it was built 2:03 (credits card 2:27), Try it now 2:35.

## Outputs

| File | What | sha256 |
|---|---|---|
| rec-06-v0.2-portrait.mp4 | portrait 1080x1920, 30 fps, 173.17 s, -15.9 LUFS, LRA 5.3 LU, peak -3.1 dBFS | bdd6ee1644f2f7ef9b4a1f1e5e08df0f398b4230241a1cfbba4a5834fd476fdd |
| rec-06-v0.2.srt | plain captions, final timeline | 51bf3420d79c9e31b463b7520973623b261a715909e6f401f5fefbc5f72145ec |
| rec-06-v0.2-captions-portrait.ass | word-by-word captions as burned | 2493c3a072e075dd4618857b219e6bbbafdc526029cb5bf2105a4625d30705a6 |
| build/out mix.wav (not uploaded) | final mix | 122a9cd26518823d859ebe795c9e5232c9b113be7ab00dd930731f4233d1d443 |

Build: same scripts as v0.1 with these settings: LAYOUTS=P SKIP=N11,N13 INTRO=8 CREDITS=8 ENDHOLD=2.5 (build/build.py reads them from the environment); portrait geometry in build/page.html and build/build.py.

## Checks on v0.2

- Caption sync against a fresh transcript of the final mix: browser-based +0.02 s, detailed -0.02, real +0.02, kissing 0.00, representative -0.02, conductor -0.02, QA 0.00, clinician 0.00, Try -0.06.
- Safe zones: checked on the cards and on frames at 60 s and 105 s with guide lines at y 270 and 1580 (guide images not uploaded).
- Redaction OCR (build/ocr_check.sh, same pattern as v0.1): every unique frame, 1933 frames, 0 hits; "Knee" read in 1930 of them and "medical advice" in 982. The positive control of v0.1 (9 to 12 px, same pipeline) applies; the text sizes are unchanged or larger.
- Lifted OCR pass (standard.md, Studio 818c98f; build/ocr_lift.sh, 15 Dec ~03:10 to 03:40 UTC): the same unique frames, 2x, luma x3 then inverted, tesseract psm 11, same pattern. Portrait 1933 frames, 0 hits ("Knee" read in 1930). Positive control in the faintest text colours (#6f8592 and darker #5f7380) at 9 px on a portrait frame at 60 s: both strings found. Control images deleted.
