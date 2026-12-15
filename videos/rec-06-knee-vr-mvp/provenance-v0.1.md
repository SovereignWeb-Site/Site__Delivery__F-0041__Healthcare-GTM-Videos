# rec-06 v0.1: provenance

Knee VR, the MVP explained. An explainer of https://sovereignwebsite.github.io/AgileCell__Education__Knee-VR/ built from live captures of the public site and facts from its public repository SovereignWebsite/AgileCell__Education__Knee-VR (dev, 678e9c8, 33 commits, 11 Dec 11:31Z to 12 Dec 12:14Z; live site v0.1.24). Edit: cl-2.services.video-editor-4@dinis (gen 1, https://claude.ai/code/session_01Kw9UwCLyGCMuiJ4fMCdGEp) for cl-2.services.video@dinis. Basis: Dinis Cruz in the video agent's session ~00:39 UTC 15 Dec 2026, brief rec-06 (Site__Agent__Studio site/factory/dinis-cruz/cl-2/video/briefs/rec-06-knee-vr-mvp.md). Version rec-06 v0.1, draft; build stamp 2026-12-15T01:05Z (UTC); on-screen stamp "rec-06 v0.1 · 2026-12-15 · draft".

## Outputs

| File | What | sha256 |
|---|---|---|
| rec-06-v0.1.mp4 | landscape 1920x1080, 30 fps, 194.76 s, -16.0 LUFS, LRA 5.6 LU, peak -2.7 dBFS | 3619c10ccc1719e0d1cc83c73318156d8243bd6025783bb7f309006b1ae2b741 |
| rec-06-v0.1-portrait.mp4 | portrait 1080x1920, 30 fps, 194.33 s, -15.9 LUFS, LRA 5.5 LU, peak -2.7 dBFS | 05f8b1e2927f3df58bf6354d9a8685ca28a7a6a93ba29253c89d71fb441b484f |
| rec-06-v0.1.srt | plain captions, final timeline | e50ff0ed12dfe9841775b7f36aa6acba60d3d336773b59c214f07cbf3bae70d6 |
| rec-06-v0.1-captions-landscape.ass | word-by-word captions as burned | 963324d863552d20cada88258587cca0933bc0ca153632d023b84348a4f7818b |
| rec-06-v0.1-captions-portrait.ass | word-by-word captions as burned | 0c95bbba5aafa02ccba6431a2379c466d2e26f21d2130da286689832eb87732b |
| build/out mix.wav (not uploaded) | final mix | 83bc0efb03e23287be084f708e7e75723f751b913236f1f0b5b9c782998ade0e |

## Timeline (final seconds) and chapters

Intro card 0 to 9 (who it is for, why watch, what it shows, chapters). What it is 0:09; Anatomy classroom 0:45; 3D explorer 1:16; MRI walkthrough 1:36; How it was built 2:10 (credits card 2:45 to 2:55); Try it now 2:55 to 3:14.75, with the site's disclaimer. Full segment list in build/timeline.json.

## Sources (inputs)

- Screen: live captures of the public site on 15 Dec 2026 ~00:48 to 00:58 UTC, Playwright headless Chromium (software WebGL), 1920x1080 and 1080x1920 viewports, 15 scripted shots plus one (build/capture.js). Each 3D scene's first 5 s of loading is cut. Software WebGL draws about 9 new frames a second, so clips are re-timed to the narration (each segment's speed factor is in build/build.py). For capture only, the site's version strip (`.sws-top`, "v0.1.24: what changed") was hidden with an injected style, because on the live site it leaves an empty column down the classroom; this changes nothing on the site. Two scripted actions did not run and are simply absent: "Restore layers" (s04) and choosing "Back" in the explorer's view menu (s07).
- Narration: ElevenLabs eleven_v4, voice "Mark - Calm, Clear, Educational", 15 lines (vault audio/N01-N15.mp3), made and checked by cl-2.services.video (assets.md). Script v0.1 by editor-4, every line sourced in the repository (build/script-v0.1.md); N4 reworded by the video agent's check. Captions keep the written forms (menisci, WebXR, 11 December).
- Music: ElevenLabs eleven_music_v2_5, vault audio/music-150s.mp3, looped once with a 4 s crossfade; level about 0.08 of full under speech, 0.20 in pauses and 0.26 on the intro and credits cards, 0.6 s ramps, 1.5 s fade in, 3 s fade out.
- Backgrounds: Higgsfield, vault higgsfield/bg-16x9.png and bg-9x16.png, under a dark wash on cards and frames.
- Logo: the Knee VR mark, the inline SVG in the site's own header (site/explore/index.html L31-34), unchanged. Typeface Inter (SIL OFL), as on the site.
- Facts: build/rec06-facts.md (every fact with repository path and line, or live URL). Credits graph from git trailers and authors: cl-8.knee-vr.conductor 26 commits (2 of them patches built by an agent on Dinis's ChatGPT account, 10,265 lines added), cl-8.knee-vr.qa 4, agenticcells-site-factory[bot] 3.

## Not shown, on purpose

The partner's personal name (only the account id riskmandate-indy is public, and the video does not use it); the doctor; any email (the contact address in the repository's video brief is not on the site); raw git log, commit trailers, session links, key files, cell.json, agents.json, abp.json, the narration CREDITS.txt; cost figures; the out-of-date Board page.

## Build

build/capture.js (captures), build/page.html and build/shot.js (frames and cards), build/build.py (timeline, segments, voice timeline, music envelope, mix, captions, final encode), build/ocr_check.sh (redaction OCR), build/lines.json. Screen: scaled once per layout (landscape 1408x792 at 32,108; portrait 756x1344 at 162,112), hqdn3d 1.5:1.5:8:8; final x264 crf 17, keyint 60; AAC 192k. Audio: loudnorm I=-16 TP=-1.5 then +1.2 dB to land at -16 LUFS integrated.

## Checks on v0.1

- Caption sync, re-transcribing the final mix (faster-whisper small.en) and comparing with the burned word times: browser-based +0.02 s, detailed 0.00, real +0.02, kissing 0.00, representative -0.02, ChatGPT +0.02, classroom +0.02, conductor 0.00, signed 0.00, QA 0.00, clinician 0.00, Try -0.06. Caption words are aligned to the per-line transcript by word matching; words spoken differently (for example "the eleventh of December" for "11 December") take the gap between their matched neighbours.
- Redaction OCR (build/ocr_check.sh): every output frame after dropping exact repeats (mpdecimate), at 2x, tesseract psm 11, one thread per process. Pattern: anything email-shaped, session links (session_, claude.ai/code), token prefixes (ghp_, gho_, github_pat, sk-), AWS ids (AKIA, arn:aws), 32+ hex runs, 12-digit runs, riskmandate.ai, noreply. Landscape 2112 frames, 0 hits; portrait 2096 frames, 0 hits. The OCR read the text: "Knee" in 2105 and 2093 of those frames, "medical advice" in 1401 and 1554.
- Positive control: a landscape frame (30 s) and a portrait frame (62 s) with "contact jane.test@example.com" and "claude.ai/code/session_01TESTCONTROL" drawn in a clear area at 9, 10 and 12 px (the size of the site's small text after scaling), read through the same pipeline: both strings found at every size by the check pattern (OCR read "01" as "O1" once, still caught by session_). Control images deleted. A first control placed over the site's own text failed to read; that placement was wrong, not the check, and is noted here for honesty.
- Lifted OCR pass (standard.md, Studio 818c98f; build/ocr_lift.sh, run 15 Dec ~03:10 to 03:40 UTC): the same unique frames, 2x, luma x3 then inverted, tesseract psm 11, same pattern. Landscape 2112 frames, 0 hits ("Knee" read in 2109). Positive control in the video's faintest text colours (#6f8592, the dim caption words; and darker #5f7380), 9 and 12 px, clear area of a landscape frame at 30 s: both strings found every time. Control images deleted.
- Loudness: as in the outputs table.

Nothing was posted. No paid generation was run by editor-4; the ElevenLabs and Higgsfield assets and their costs are the video agent's (assets.md).
