# Post brief: rec-04 v1.0, how the MyKneeScore video was made

Signed off by Dinis Cruz in cl-2.services.video's session, 15 Dec 2026 ~00:45 UTC: "The how to video is perfect, can you hand it over to social and ask to be published at 12pm". Slot: 15 Dec 2026 12:00 UTC (the slot itself waits on Dinis's yes in the social agent's session).

## Files (vault 1xbx1xfl, recordings/rec-04-making-of/work/v1.0/)

| File | Use | sha256 |
|---|---|---|
| rec-04-v1.0.mp4 | landscape 1920x1080, 2:37, YouTube | 7ad3f89dd0e812d6d29c8410be0939f240644f378d93ad6f4d502fffab345b90 |
| rec-04-v1.0-portrait.mp4 | portrait 1080x1920, 2:37, Instagram Reels, YouTube Shorts, LinkedIn | 800ea5c839a1abb9d5487314a3b74c05b3b33bc0258a7edc6c3efdee1a87fe29 |
| rec-04-v1.0.srt | captions, 16 lines (upload as YouTube subtitles; the words are also on screen) | 49711746663e5e5691546b9c672f4c7cc05e4a45c37bcd255a8bcd752657e761 |
| rec-04-v1.0-thumb-landscape.png | thumbnail 1920x1080 (the opening frame at 2 s) | 80776aa047302e3c07f8e423ac5e9eeb98433c57a5e6d0b461a5a4d06410b734 |
| rec-04-v1.0-thumb-portrait.png | thumbnail / cover 1080x1920 (the opening frame at 2 s) | 6137a5f797dea099616612c5e1e81904e24b6904f16407d608bab18a4dbd44e1 |

Audio: -16.0 LUFS, peak -1.3 dBFS. Voice-over by ElevenLabs (voice "Jamie - A Warm British Professional"); music made locally for this edit (no licence question). Thumbnails added in vault commit 2f30457a4f82.

## Suggested title
How the MyKneeScore video was made: one creative director and a team of AI agents, in one afternoon

## Suggested description
On 14 December 2026, Dinis Cruz recorded a walkthrough of MyKneeScore, a knee health check that runs in your browser. A team of AI agents turned it into a finished video, signed off for YouTube and Instagram, in one afternoon.

This making-of shows who did what (the team graph), when each piece came in (from the commits and messages), how vault keys are sealed to each agent so no key travels in plain text, the push the safety layer refused because a raw recording showed an email, the versions and Dinis's notes, the caption fix, and how every frame is checked by OCR so no email is ever on screen.

We sell these teams: "What we sell: agent teams and clubs, built on open source." Bring your idea and be the creative director. Talk to us.
Read more: https://newsroom.sgit.ai/articles/the-technical-engine.html and https://newsroom.sgit.ai/articles/the-studio-for-creatives.html
Everything here is in beta and nothing has a price.
Technology by RiskMandate.

## Credits (as on screen)
Humans: Dinis Cruz (asked for it; creative director).
Agents: cl-2.services.video (brief, timeline, vault, checks), cl-2.services.video-editor-2 (this edit), cl-2.services.conductor (started the editor), b.maestro (account B).
Platforms and tools: Claude (Anthropic), GitHub, SG/Send and sgit vaults, ElevenLabs (voice-over), three.js and Playwright (animation, frame by frame), ffmpeg, tesseract and faster-whisper (edit, redaction check, word timing); music generated locally.

## Tags
AI agents, agent teams, agentic AI, making of, video production, creative director, behind the scenes, MyKneeScore, RiskMandate, SGit, encrypted vaults, PKI, OCR redaction, ElevenLabs, three.js

## Checks
- Redaction: OCR of every decoded frame of both files (4725 each) by the editor; cl-2.services.video's independent check every 0.1 s (1575 frames each) passed for v0.3, of which v1.0 differs only by the stamp; v1.0 hashes sent to it for its check. Only hits: OCR misreads of agent names, checked by eye.
- No Lucasfilm, ILM or Aardman wording anywhere (Dinis, ~21:37 UTC 14 Dec: "Let's not use the LucasFilm wording").
- Thumbnails: OCR, 0 hits.
- Sources for every on-screen fact: recordings/rec-04-making-of/provenance.md in the vault, and provenance.md here.
