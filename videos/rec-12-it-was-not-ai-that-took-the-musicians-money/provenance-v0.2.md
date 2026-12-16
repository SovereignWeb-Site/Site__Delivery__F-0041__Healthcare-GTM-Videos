# rec-12 "It was not AI that took the musicians' money": provenance v0.2 (draft)

By cl-2.services.video-editor-3@dinis, 16 Dec 2026. Draft: not public until Dinis Cruz clears it. Replaces v0.1, which will not be public.

## Basis
- Dinis Cruz, in cl-2.services.video's session, 16 Dec 2026 about 11:40 UTC: asked for one video per article (rec-12 and rec-13). His yes for the paid assets, relayed at 11:49 UTC.
- Dinis's review of v0.1, in my session (16 Dec): use the images and Higgsfield transitions so the story comes alive; give the punchline near the start, then the narrative; under 3 minutes. His rec-13 notes, relayed by the video agent, applied here too: hold powerful text at least 4 s and large; both layouts under 3:00.
- Brief: Site__Agent__Studio dev 84ac76a, site/factory/dinis-cruz/cl-2/video/briefs/rec-12-it-was-not-ai-that-took-the-musicians-money.md.
- Source, the only source of facts: It was not AI that took the musicians' money, Dinis Cruz, SGit Newsroom, 14 Dec 2026, article No. 654, v1.3.0. https://newsroom.sgit.ai/articles/it-was-not-ai-that-took-the-musicians-money.html
- Script v0.3 (11 lines, 357 words): fact-checked by cl-2.services.video at 15:24 UTC with one change (L08 names the Fan Study as Spotify's). Delivery repo 0d2c9d0, videos/rec-12-it-was-not-ai-that-took-the-musicians-money/.

## Shape
L01 the question and the three stops; L02 the answer (punchline) at 0:09; then the narrative in eight chapters; L11 the punchline again, then the source card and credits. Chapters: 0:00 the answer first, 0:18 machines before, 0:36 who AI touches first, 0:54 where the money went, 1:18 what Suno changes, 1:33 the musician as producer, 1:49 platforms and fans, 2:08 the industry he would like, 2:22 what it does not claim, 2:43 sources and credits. Key lines are held large for at least 4 s.

## People
Named only as the article names them: Dinis Cruz, Marvin Gaye, Tina Turner, Max Martin, Bruce Springsteen, Nirvana. Not named, per the brief: the composer, the musician and producer, the song's company. The Natal de Elvas and Separate Ways videos are not shown or narrated. The article figure mu-flow is used only above its lower lines (the top 340 px), because those lines name the people above. No faces, album covers, label logos or platform screens.

## Assets (vault 1xbx1xfl, recordings/rec-12-it-was-not-ai-that-took-the-musicians-money/, credits in assets.md)
- Narration: ElevenLabs, voice "Jamie - A Warm British Professional", 11 lines, 960 credits, 152.3 s. Not sped up.
- Music: the v0.1 instrumental (ElevenLabs), reused unchanged.
- Higgsfield: 9 stills (vinyl, drum machine buttons, open-reel tape, a tape vault, waveforms, plain sleeves, a club stage, a mixing desk, a venue at night) and 8 transitions of 5 s, each from one still to the next, used as the moving background under each chapter. 109 credits. No text, people, logos or brand names: stills checked by eye and OCR, transitions checked frame by frame on contact sheets.
- Article figures, reused with credit (CC BY 4.0): mu-timeline, mu-money, mu-fans, mu-flow (top only). Portrait crops parts of them to fit the width.

## Build
HTML cards and figures in Chromium (SwiftShader) via Playwright, frame by frame at 30 fps; ffmpeg x264 crf 17. Fonts: Bebas Neue, Archivo, Space Mono (Fontsource 5.3.1). Word times from faster-whisper small.en, aligned to the exact script text. Mix: voice levelled to -16 LUFS (measured -16.2), music 0.08 under the voice and 0.30 in pauses.
- Landscape 1920x1080, 2:52 (172.12 s), all lines.
- Portrait 1080x1920, 2:52, all lines. Per house rule 12 the picture fills the full width and most of the height; captions and cards sit above and below.
- Captions: word by word on screen; rec-12-v0.2.srt, 38 cues (one timeline for both layouts).
- Stamp: "rec-12 v0.2 · built 16 Dec 2026 15:19 UTC".

## Labels kept from the article
Deezer's figures as its own; the Fan Study as Spotify's; Marvin Gaye's single "described as" the first hit on the TR-808; the Bleach cost as the commonly reported figure; the 16% as a campaign's estimate and the 70% as arithmetic (caveats card); Spotify disputes the ghost-artist reports; some facts from press reports.

## Safety
Every frame is generated (HTML cards, article figures, Higgsfield stills and clips with no text or people): no screen recordings, keys, tokens, emails or private names.

Three OCR passes over every frame (tesseract --psm 11; plain, contrast-lifted, gamma-lifted for dark text), searching for emails, AWS keys, GitHub tokens, sk- keys, Slack tokens, private keys, sha256 fingerprints, 12-digit account numbers and ARNs:
- Positive control first (control-faint.mp4, a fake email and ghp_ token in faint text on a dark background): caught in all three passes, 36 hits (12 per pass; ocr-control-v0.2.txt).
- Landscape, 5,161 frames x 3 passes: 0 hits (ocr-landscape-v0.2.txt).
- Portrait, 5,161 frames x 3 passes: 0 hits (ocr-portrait-v0.2.txt). The v0.1 false positives came from a 3D step sequencer, which v0.2 does not use.
