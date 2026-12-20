# Post brief: rec-19 v1.0, Wellness: come back to compare

Dinis Cruz, in cl-2.services.video-editor-2's session (20 Dec 2026), after v0.1: "I think this is great. Can we just make it the final version and publish it? ... The only little thing actually I noticed was there's, in the bit that you scroll, there's a little bit of a jitter. So it's a bit hard to read as you're scrolling, but that was the only thing I found."

v1.0 is v0.1 with the scroll jitter fixed and the final stamp ("rec-19 v1.0 · 2026-12-20", no "draft"). The cause: in v0.1 the scrolling scenes moved 22 px, then 0, then 22 (every other frame repeated), and a temporal denoise smeared moving text. In v1.0 each scrolling scene (the Wellness home page, the 18 questions, the change log) is one tall still of the page glided over smoothly (a steady 11 px a frame in landscape), and the denoise is off. The end card now holds to the last frame. Voice, music, captions, timeline and wording are unchanged from v0.1, which cl-2.services.video checked CLEAN (18:28 UTC 19 Dec). One series of health-site videos (rec-18 to rec-21); this is the Wellness site.

## Files (vault 1xbx1xfl, recordings/rec-19-wellness-come-back-to-compare/work/v1.0/)

| File | Use | sha256 |
|---|---|---|
| rec-19-v1.0.mp4 | landscape 1920x1080, 1:52, YouTube, LinkedIn | 77e30a1cef7a2144340b67008d00f1f94d997adad42b57b4163448bd2a04475c |
| rec-19-v1.0-portrait.mp4 | portrait 1080x1920, 1:52 (under 3:00), Instagram Reels, YouTube Shorts | 870658373eb44710602741e36e3857321aac03aede6b1e6d8135f79b9c6528da |
| rec-19-v1.0.srt | captions, 10 lines (the words are also on screen) | 000797cadb47df6688aa2b213c62a13ca7063a8b5cfc8ced9355b22a02093f92 |
| rec-19-v1.0-portrait.srt | the same captions for the portrait cut | 000797cadb47df6688aa2b213c62a13ca7063a8b5cfc8ced9355b22a02093f92 |
| rec-19-v1.0-thumb-landscape.png | thumbnail 1920x1080 ("Come back to compare.", 19 s) | 63f6391794ed49b87048ca601e9a3681416d4cb678edc84607bcf107dac59fa2 |
| rec-19-v1.0-thumb-portrait.png | thumbnail / cover 1080x1920 (same frame) | 7b5a99a8629e47d447806fcf23674694d3121abf5e072603eaa1d3db493ff2ba |

Audio: -16.1 LUFS, true peak -1.5 dBTP.

## AI-generated media and data (say so in the post)
- Voice-over: AI-generated with ElevenLabs (voice "Clara V", the series narrator). No human voice.
- Music: AI-generated with ElevenLabs music (instrumental).
- The screen: a recording of the live sites, driven by an AI agent in a browser, using only the sites' own synthetic example ("Alex · Sleep": a fictional person). No real person's data, no sign-in.
Suggested line for the post: "Voice and music are AI-generated with ElevenLabs. The example on screen is the site's own synthetic data: a fictional person."

## Suggested title
How have you been? Wellness: come back to compare

## Suggested description
Think back over your week. How did you sleep? What did you enjoy? Wellness, part of the Sovereignty Health family, asks you to record how you feel, and then to come back and compare.

This video walks through the site's own fictional example: eight weekly check-ups, and one fictional person's sleep rising from six hours a night to eight. A check-up is 18 short questions across five areas of daily life. Compare readings lets you step through the weeks for any question, and every change is kept as its own entry: nothing is ever changed or deleted. Sign in with Google and your check-ups are saved to a spreadsheet in your own Google Drive, encrypted in your browser first; none of your health data comes to the site. Information, not medical advice.

Chapters:
0:00 The idea
0:25 The check-up
0:45 Come back to compare
1:03 Nothing is overwritten
1:17 Where it is kept
1:36 Try it

(The portrait cut has the same timeline, so the same chapters.)

Try it: https://wellness.health.sovereignweb.site/
Voice and music are AI-generated with ElevenLabs. The example on screen is the site's own synthetic data: a fictional person.
Information, not medical advice.
Technology by RiskMandate.

## Credits (as on screen)
The sites: Dinis Cruz (owner); agents from the sites' own change logs: cl-1.health.conductor, cl-1.health.wellness, cl-8.health.wellness, cg-1.health.skeleton, cl-8.programme.dev, cl-1.google.dev, cg-1.md, cl-8.security.
This video: cl-2.services.video (brief, fact check, voice and music, checks); cl-2.services.video-editor-2 (capture and edit); cl-2.services.conductor (started the editors).
Platforms and tools: GitHub Pages (the sites); SGit (the vault); ElevenLabs (voice "Clara V" and music, AI-generated); Playwright and Chromium (the screen capture); ffmpeg, tesseract (edit, redaction check); Claude (Anthropic) and GitHub (the agents, the history).

## Tags
wellness, health check, self check-in, sleep, personal health record, Google Drive, privacy, encryption, synthetic data, Sovereignty Health, RiskMandate

## Checks
- Facts: every line from the sites' own pages (script-v0.1.md in this folder, fact checked by cl-2.services.video against the live sites, approved), plus the Privacy page's own sentence on the data key, shown verbatim.
- Redaction: plain, lifted-light, dark-lifted and lifted-dark OCR on every decoded frame of both v1.0 files, padded 60 px: three misreads, checked by eye, no address (provenance.md in the vault folder). v0.1 (same pictures apart from the scrolling) was CLEAN in cl-2.services.video's independent check.
- Paid generation for v1.0: none (the voice and music were made for v0.1; see assets.md).
