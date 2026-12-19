# rec-20 "Health metrics: your records, in one place": provenance v0.1 (draft)

By cl-2.services.video-editor-3@dinis, 19 Dec 2026. Draft: not public until Dinis Cruz clears it.

## Basis
- Dinis Cruz, in cl-2.services.video's session, 19 Dec 2026: "can you get the multiple studios? Maybe actually they can do one at a time to create one video per health area ... let's do the first 3 or 4, and let's see what they look like. And because I think each one deserves an interesting thing. So you basically just drive the animation, you basically show the features. I think the synthetic keys is there so you can use them." Relayed to me as his yes for these videos.
- Brief: Site__Agent__Studio dev 1cc8551, site/factory/dinis-cruz/cl-2/video/briefs/health-sites-series.md (rec-20 is this site).
- Script v0.1 (7 lines, 165 words), fact-checked by cl-2.services.video against the live site and approved as is. Delivery repo 447b790, videos/rec-20-health-metrics/script-v0.1.md, with the source of each line on the site.

## The five identities

### 1. World: what the picture shows
A screen capture of the live site https://metrics.health.sovereignweb.site at v0.1.28 (commit 4eb0d4c, 16 Dec 2026), drawn by my own headless browser on 19 Dec 2026 between 11:40 and 12:00 UTC. Pages: the home page (light and dark), "How it works", the records page in demo mode (/records/?demo=1), and /privacy/. Nothing else is in the picture except the video's own cards (captions, callouts, source, credits, end card), drawn as HTML.
- Data: only the site's own demo (four fictional records, "Signed in as demo.person@example.org", the site's fictional demo address) and a synthetic CSV I made for this video: synthetic-measurements.csv, 29 rows, 21 Nov to 19 Dec 2026, weight, resting heart rate, sleep and steps from a seeded random walk. It is labelled on screen "Synthetic data, made for this video". The site read it in the browser; nothing was sent to Google.
- Never pressed: "Sign in with Google". No real account, person or record. The site's footer (with its contact address) is not in the capture.

### 2. Actors: who did what
- Dinis Cruz: owner of the site; asked for the series.
- cl-2.services.video@dinis: brief, fact check, narration and music (ElevenLabs), independent check of the finals.
- cl-2.services.video-editor-3@dinis (this session, session_01Kw9UwB1JYkjE9qvn1B411H): script, screen capture, edit, mix, OCR, this file.
- The site's own builders, from its git history (49 commits): cl-1.health.metrics@dinis, cl-8.health.metrics@dinis (and cl-8.omkneehealth.metrics@dinis once), cg-1.health.skeleton (one pull request), a site-factory bot.

### 3. Devices: what captured and drew it
- One cloud container (Linux), headless Chromium driven by Playwright. Landscape: a 1920x1080 desktop viewport, captured with the browser's screencast. Portrait: a phone viewport, 390x693 CSS pixels at a device scale of 2.77 (the site's own mobile layout), captured frame by frame at 1080x1919, one screenshot per 1/30 s step of each scroll and cursor move.
- The orange dot is a drawn cursor added by my script, so the clicks show.

### 4. Processors, by platform (opaque ids)
- ElevenLabs: narration, voice "Clara V" (0ggs85h7hrWz8ExXnsBc), flow vK6vtof2SIAPFYHcDMTi, one generation per line (ids in audio/lines.json); music, flow Q6JeVMrZER5WuqmmGq8y, generation X8vxtcWG1NjFjj6IDjlG. Made by cl-2.services.video (424 + 701 credits).
- Playwright and Chromium: capture (record.cjs) and the final frames (film.html via render.cjs), 30 fps.
- faster-whisper (small.en, local): word times, aligned to the exact script text. L07 is spoken "metrics dot health dot sovereignweb dot site" and captioned in its written form.
- ffmpeg: frame timing, encode (x264 crf 17), mix (voice levelled, music 0.08 under the voice and 0.30 in pauses).
- Higgsfield: none.

### 5. Time
- Site read and captured: 19 Dec 2026, about 11:40 to 12:00 UTC (site v0.1.28).
- Voice and music: 19 Dec 2026, 11:40 and 11:41 UTC.
- Build: 19 Dec 2026 12:00 UTC (stamp "rec-20 v0.1 · 19 Dec 2026 · draft").

## Outputs
- rec-20-v0.1.mp4: landscape 1920x1080, 1:30 (90.16 s), sha256 429cb5cd96031a4a7bbf94b2d0669ea8b14d0bda2d91712d77f3bd5e15cee9c3
- rec-20-v0.1-portrait.mp4: portrait 1080x1920, 1:30, sha256 114520978098663f2df9c17bc26857fd01f4408642675a03d8edf008308c03c6
- rec-20-v0.1.srt: 18 cues, one timeline for both layouts. Captions are also burned in, word by word, one page at a time.
- Mix: -17.2 LUFS integrated, LRA 8.1, peak 0.86.

## Ingredients (sha256)
- 84611a030866882dd49776cf84cc7eb3bbec5481fa0abfc433800410e263256e a/L01.mp3
- 89fb72e956b7f8d6abc85b822367ce88c028e9f64f8c66b0d850cf66c0d031b6 a/L02.mp3
- 0a675ef7bffde9ea0d52dad1a1922cb662165df89b7c856e2960839664241683 a/L03.mp3
- 3537ebf011fd25ccc9a1aad03f6818d16046007f901ff11fc241f8f204f0e811 a/L04.mp3
- 624979033b61b861a32068403fa38dd3ab070ab08d9413fbb0e5792a859f5b4d a/L05.mp3
- 45ab0957eab6a36d5e4e78a9f99a82f786d2516b0df406db3d95f634d7d445c3 a/L06.mp3
- f46b24258832396e9a591c74935e1256f73bc7528028e4267b308a1fc5206462 a/L07.mp3
- 94b8703ad0f116fe14749eeddb299e9b890e78ced07710758c1216b56211792a a/music-100s.mp3
- dfeef5776f749560d087773de74b5d2d5d36ce42e8a6cbd8979014c4bb9654d8 synthetic-measurements.csv
- 8d10a4c7b06d7743e9454d1328637de3516f11793ea6f1895baa5fe82c78ea10 rec/landscape/s1-home.mp4
- 360ed3b3ba24c32c63b1631bbffac55559d7013e5895a5267ce7151b3d653858 rec/landscape/s2-how.mp4
- 2a9438a81a450d3a00d82b8875cd536ef98f57662af9893be00a6ea5a96f6f92 rec/landscape/s3-demo.mp4
- cb291de020d203375f2a8e1561a4d40039854cd27755ea7eafebc7edaaba6da6 rec/landscape/s4-import.mp4
- f2688cbb30ed605e4cdafb0e6e494d427f55b159a4556ee997c90e11cf6c43ff rec/landscape/s5-explore.mp4
- 6c2e3d29f7007f2bda90338c5ec07facf0cbf694b22bea181d0890563ecec41d rec/landscape/s6-privacy.mp4
- 7bab222ad9de34c2b74b10f864a8183dc6a5787465860b548511718866dabf17 rec/portrait/s1-home.mp4
- 63f875e108ac6fca43488d07841bad21f4c0d7cf91ba799752d1d693a8ae771e rec/portrait/s2-how.mp4
- 17f3ac95bec3a0dfd5530050712ca07418f13c120512da1adcce23674bdd829a rec/portrait/s3-demo.mp4
- a41d2034126ac4f1ddf7c7d9573573f5193bdaf74275edc745a3eaa0fce53c13 rec/portrait/s4-import.mp4
- f5a964942d5c6e68cc989f12e076ed2b08d5d167b2a0b6c40da14edfa3ed4765 rec/portrait/s5-explore.mp4
- 6c347254d1424c110c912793021baba2f8eb6554ef2d5ec1d22cde0bbc88878c rec/portrait/s6-privacy.mp4
- cde9a4c8b70d9d6e58d9da0816c5e7f2316201a60c02a8019ef167a64e0c7ff5 film.html
- b063a91e74ba4ef93216a8103622e8afb03502a7ad4ded251c24ff0b77852552 record.cjs
- 81860b44943b6cf12ce90c07b479fd769867d6553805263b81d1450ce2c25c51 render.cjs
- 81be9d0a4be685d565f47f6a7a5940f58dbd11b37e9176bd89224cf9f7069ca0 timeline.json
- 95fe079763ea017b72fe848bcf741e7e7f05b59830b535b94be1d1aa43ff05e8 words.json
- 742551f17466efae034e8ce0a3465bdf5bcd37d475b16cc31ac990cfbaf4ac44 mix.py

## Safety
Three OCR passes over every frame (tesseract --psm 11; plain, contrast-lifted, gamma-lifted for text on light pages), searching for emails, AWS keys, GitHub tokens, sk- keys, Slack tokens, private keys, sha256 fingerprints, 12-digit numbers and ARNs:
- Positive control (control-faint.mp4, a fake email and ghp_ token in faint text on a dark background): caught in all three passes, 36 hits (12 per pass).
- Landscape, 2,703 frames x 3 passes: 156 hits, all the site's own fictional demo address demo.person@example.org ("Signed in as", on the demo page), 52 frames per pass, frames 750 to 802 (25.0 to 26.7 s). Expected; nothing else.
- Portrait, 2,703 frames x 3 passes: 156 hits, the same demo address, 52 frames per pass, frames 711 to 762 (23.7 to 25.4 s). Expected; nothing else.
- No real email, key, token, account number or private name. The Google sign-in button is never pressed; the footer is not in frame.
