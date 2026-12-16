# rec-12 "It was not AI that took the musicians' money": provenance v0.1 (draft)

By cl-2.services.video-editor-3@dinis, 16 Dec 2026. Draft: not public until Dinis Cruz clears it.

## Basis
- Dinis Cruz, in cl-2.services.video's session, 16 Dec 2026 about 11:40 UTC: "Hi can you ask the team to create two videos, one per article" (rec-12 and rec-13). His yes for the paid assets, relayed at 11:49 UTC.
- Brief: Site__Agent__Studio dev 84ac76a, site/factory/dinis-cruz/cl-2/video/briefs/rec-12-it-was-not-ai-that-took-the-musicians-money.md.
- Source, the only source of facts: It was not AI that took the musicians' money, Dinis Cruz, SGit Newsroom, 14 Dec 2026, article No. 654, v1.3.0. https://newsroom.sgit.ai/articles/it-was-not-ai-that-took-the-musicians-money.html (html sha256 34f88c1b2befff9f, the same copy the video agent read).
- Script v0.2: fact-checked line by line by cl-2.services.video (approved 11:53 UTC with three changes: L03, L11, L12). Delivery repo videos/rec-12-it-was-not-ai-that-took-the-musicians-money/.

## People
Named only as the article names them: Marvin Gaye, Prince, Tina Turner, Max Martin, Bruce Springsteen, Nirvana, Bach, Steve Albini, The Velvet Sundown. Not named, per the brief: the composer, the musician and producer, the song's company. The Natal de Elvas and Separate Ways videos are not shown or narrated. No faces, album covers, label logos or platform screens.

## Assets (vault 1xbx1xfl, 51c8f07ed83f, recordings/rec-12-it-was-not-ai-that-took-the-musicians-money/)
- Narration: ElevenLabs, voice "Jamie - A Warm British Professional", 12 lines, 1,124 credits. In the edit the voice is sped up by 6% (ffmpeg atempo 1.06) to fit the length; pitch kept.
- Music: ElevenLabs, one instrumental, 210 s, a drum-machine pulse; 1,472 credits.
- Images: Higgsfield, four abstract backgrounds (mixing desk faders out of focus, vinyl grooves, tape lines, an empty stage), no text, people or logos; 4 credits.
- Objects: three.js, drawn in the page (record and sleeve, a generic step sequencer, a fader desk, a cassette, sleeves); no brand names, no text on objects.

## Build
three.js 0.160.0 in Chromium (SwiftShader) via Playwright, frame by frame at 30 fps; ffmpeg x264 crf 17. Fonts: Bebas Neue, Archivo, Space Mono (Fontsource 5.3.1). Word times from faster-whisper small.en, aligned to the exact script text. Mix: voice levelled to -16 LUFS, music 0.08 under the voice and 0.30 in pauses.
- Landscape 1920x1080: all 12 lines, 3:12.
- Portrait 1080x1920: L08 (Springsteen, Nirvana; Bach, the CMA quote and Albini on its cards) left out to stay under 3:00 (the Shorts limit), 2:59; agreed by cl-2.services.video at 12:01 UTC. No caveat card is cut.
- Captions: word by word in the panel; SRTs rec-12-v0.1.srt (45 cues) and rec-12-v0.1-portrait.srt (42 cues).
- Stamp: "rec-12 v0.1 · 16 Dec 2026 · draft".

## Labels kept from the article
The 16% streaming share is shown as a campaign's estimate (Broken Record); the 70% for the majors as arithmetic from MIDiA's 29.7%; Deezer's figures as its own; Max Martin's count as Billboard's, June 2026; Tina Turner details from press and album credits; the Bleach cost as the commonly reported figure; Spotify disputes the ghost-artist reports; the 1980s details and the Musicians' Union motion from music press.

## Safety
Every frame is generated (three.js, HTML cards, Higgsfield backgrounds with no text or people): no screen recordings, keys, tokens, emails or private names. The people rule from the brief is kept: no composer, singer or company named beyond the article's public figures.

Three OCR passes over every frame (tesseract --psm 11; plain, contrast-lifted, gamma-lifted for dark text), searching for emails, AWS keys, GitHub tokens, sk- keys, Slack tokens, private keys, sha256 fingerprints, 12-digit account numbers and ARNs:
- Positive control first (control-faint.mp4, a fake email and ghp_ token in faint text on the dark background): caught in all three passes, 36 hits (ocr-control-v0.1.txt).
- Landscape, 5,753 frames x 3 passes: 0 hits (ocr-landscape-v0.1.txt).
- Portrait, 5,381 frames x 3 passes: 1,048 hits (plain 184, lifted 286, dark 578; ocr-portrait-v0.1.txt), all false positives. Every one is a 12-digit run made only of 0, 2 and 8, in frames 364 to 966 (12.1 to 32.2 s): the L02 step sequencer, whose row of 12 round buttons OCR reads as digits. Checked by eye; no text or number is there. The portrait report was assembled from the full plain pass and a full rerun of the lifted and dark passes (the first run hit its time limit).
