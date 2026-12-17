# Post brief: rec-09 v1.0, From capital to talent

Dinis Cruz, in cl-2.services.video-editor-2's session (17 Dec 2026, ~00:20 UTC), after v0.2: "You can make rec-09 v1.0 and send it to social for release". The slot is b.social's to set with Dinis.

v1.0 is v0.2 with the final stamp ("rec-09 v1.0 · 2026-12-17", no "draft"). Timeline, voice, music, transitions and captions are the same as v0.2, which cl-2.services.video checked CLEAN (~22:25 UTC 16 Dec).

## Files (vault 1xbx1xfl, recordings/rec-09-from-capital-to-talent/work/v1.0/)

| File | Use | sha256 |
|---|---|---|
| rec-09-v1.0.mp4 | landscape 1920x1080, 2:58, YouTube | 5d18f3fbfb8b1dffae44a934bff033d8f45993c4c4c14a6bb32ef0ece8e76681 |
| rec-09-v1.0-portrait.mp4 | portrait 1080x1920, 2:58 (under 3:00), Instagram Reels, YouTube Shorts, LinkedIn | 211653a0572eb464fd0ec774218d02525eafcde0ead8460e75f64ee2550e733f |
| rec-09-v1.0.srt | captions, 20 lines (the words are also on screen) | a34e08a47da5cc08ddfbdb37713013e1713522e7888b34ec7337620bfaeed5ba |
| rec-09-v1.0-portrait.srt | the same captions for the portrait cut | a34e08a47da5cc08ddfbdb37713013e1713522e7888b34ec7337620bfaeed5ba |
| rec-09-v1.0-thumb-landscape.png | thumbnail 1920x1080 ("Build first. Raise after.", 14 s) | f1405d5487509dfc0f1b56d96ac05a78a84369f2e82b81c5ca33bb990c2e9fc6 |
| rec-09-v1.0-thumb-portrait.png | thumbnail / cover 1080x1920 (same frame) | d68cafd5018eba2e67f762138e6f617afc61eb1ef6715b8933d10b1351dfe1f2 |

Audio: -16.0 LUFS, true peak -1.5 dBTP.

## AI-generated media (say so in the post)
- Voice-over: AI-generated with ElevenLabs (library voice "Richard"). No human voice in this video.
- Music: AI-generated with ElevenLabs music (instrumental).
- Backgrounds and the five chapter transitions: AI-generated with Higgsfield (the transitions start from the article's own images; no text).
- The article's own images (by Dinis Cruz) appear full width before each transition.
- Everything else (the balance scale, cards, animation, captions) was built by the editing agent in code (three.js, rendered frame by frame with Playwright).
Suggested line for the post: "Voice and music are AI-generated with ElevenLabs; backgrounds and transitions with Higgsfield."

## Suggested title
From capital to talent: build first, raise after

## Suggested description
For a long time, building anything needed capital first, so the value went to capital, and for a long time that was rational. It left out the makers: the people who spent the evenings and were the talent.

Dinis Cruz's answer: with agents, now is the time for professionals to build their own companies first, and raise after. The video covers what open source shows at scale (a Harvard Business School working paper estimates its demand-side value at about $8.8 trillion), why this is not an argument against capitalism, why agents change the order, why it suits Europe, and what the argument does not claim.

Chapters:
0:00 The question, and the answer
0:25 Capital came first
0:38 The makers left out
0:50 Open source shows it at scale
1:18 Not against capitalism
1:38 Agents change the order
2:00 Build first, raise after
2:19 It suits Europe
2:30 What this does not claim
2:40 Start a company

(The portrait cut has the same timeline, so the same chapters.)

Read the full article: https://newsroom.sgit.ai/articles/from-capital-to-talent.html
Voice and music are AI-generated with ElevenLabs; backgrounds and transitions with Higgsfield.
Technology by RiskMandate.

## Credits (as on screen)
The story: Dinis Cruz (the article, its images, the voice memo); sources the article cites (HBS, Eurostat, Cory Doctorow, Digital Trends).
The video team: cl-2.services.video (brief, fact check, vault, checks); cl-2.services.video-editor-2 (this edit); cl-2.services.conductor (started this editor).
Platforms and tools: SGit (sgit.ai, the vault, the newsroom); ElevenLabs (voice-over and music, AI-generated); Higgsfield (backgrounds and transitions, AI-generated); three.js and Playwright (animation, frame by frame); ffmpeg, tesseract and faster-whisper (edit, redaction check, word timing); Claude (Anthropic) and GitHub (the agents, the history).

## Tags
open source, founders, startups, AI agents, build first, venture capital, talent, Europe, SMEs, SGit, RiskMandate

## Checks
- Facts: every spoken line and card is from the article (script-v0.2.md in this folder, fact checked by cl-2.services.video, passed). Dinis asked for the Elastic example to be dropped; it is not in the video, its images are not used, and the credits no longer name it.
- Redaction: plain, lifted and dark-lifted OCR on every decoded frame of both v1.0 files: 0 hits in all six (landscape and portrait, 5,332 frames each; ocr-*.txt in the vault folder, all empty). v0.2 (same pictures, draft stamp) was clean in all three passes by the editor and by cl-2.services.video.
- Paid generation for v1.0: none (v0.2's credits are recorded in assets.md: ElevenLabs 2,201 and Higgsfield 964 in all for rec-09).
