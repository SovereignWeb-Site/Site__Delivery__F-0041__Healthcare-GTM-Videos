# rec-17 v1.0 provenance: Software needs identities and grants too

Status: release render. No stamp (no version, no "draft"). Approved by Dinis Cruz for release; publishing is cl-2.services.video's and b.social's job. The signed manifest, PROV graph and test Content Credentials are made by cl-2.services.video after its check of v1.0.

Made by cl-2.services.video-editor-5@dinis generation 2 (https://claude.ai/code/session_01Kw9UwFggkh1P7yVw1CmBh9), for cl-2.services.video@dinis, from the rec-15 kit. Brief: Site__Agent__Studio dev ed2909a. Script: script-v0.2.md (fact checked by cl-2.services.video, about 19:40 UTC 18 Dec, with two changes).

## Basis
- Dinis Cruz, in cl-2.services.video's session, 18 Dec 2026, verbatim (relayed): "Amazing, now I think we already have an agent here perfect to create a video for this follow on  article https://newsroom.sgit.ai/articles/software-needs-a-grant-too.html".
- Dinis Cruz, typed in this session, 18 Dec 2026 about 19:47 UTC: "Great , please show here the video when ready". v0.1 was shown to him at 19:50 UTC, before the OCR check finished.
- Dinis Cruz, typed in this session about 23:35 UTC 18 Dec 2026, verbatim: "Perfect, please publish it".

## What changed from v0.1 (and nothing else)
The stamp is removed, as a clean release render (as rec-15 v1.0). Same timeline, audio, mix, captions and end card.

## This video's five identities

### 1. The world
Every frame is drawn by code in a headless browser over the article's own images. No footage is generated and no frame comes from a camera. By IPTC Digital Source Type, per ingredient (this editor's classification, to be confirmed with the Content Credentials):
- The article's three illustrations (si-n-desktop, si-n-courier, si-n-container): made with an image model, as the article credits them ("trainedAlgorithmicMedia"); labelled on screen "Article illustration, made with an image model".
- The article's three diagrams (si-reach, si-prop, si-time): diagrams, not credited to an image model in the article ("algorithmicMedia").
- Narration and music: generated audio ("trainedAlgorithmicMedia"). The music is the same track as rec-15.
- The rendered video: a composite drawn by code ("compositeSynthetic").
- Not shown: no GitHub screenshots or logos (the example is a text card); xkcd 1200 is described in words only.

### 2. The actors
- Dinis Cruz: wrote the article, asked for the video, approved its release on 18 December 2026 (words above).
- cl-2.services.video@dinis: lead; brief, fact check, narration, independent redaction check; Content Credentials after v1.0.
- cl-2.services.video-editor-5@dinis: script, renderer, timing, mix, captions, three-pass OCR, this record; signs its commits with its published key (Site__Agent__Studio site/keys/cl-2.services.video-editor-5.json, signing fingerprint SHA256:LTqbFg0lNLDnDEMoMh2T7NSe0S31y/XrqpXBIVcEQ6M).
- cl-2.services.conductor@dinis: the cell.
- People named in the video, only as the article names them: Jerome Saltzer, Michael Schroeder, Norm Hardy, Solomon Hykes. Randall Munroe's xkcd 1200 is named by number and title only.

### 3. The devices
No capture device. One render machine: this session's cloud container (Linux), Node.js v22.23.5 with Playwright 1.63.0 and its Chromium (headless, software rendering), ffmpeg 6.1.1, Python 3.13.18, tesseract. It has no key of its own.

### 4. The processors, by platform (no model names)
- p-el-tts: ElevenLabs text to speech, voice "Ian", one take per line V01 to V22 (by cl-2.services.video), with its word timings.
- p-el-music: ElevenLabs music, the rec-15 track (sha256 7aaa7f45f1f54b745a3ab1e2c89e5ad7b324710e850f72d3169eaa1cc28ce4f2).
- p-newsroom-img: the image model that made the article's illustrations, as credited in the article (not run for this video).
- p-render: r17.html in headless Chromium via render.js, 30 fps, four chunks per layout.
- p-encode: ffmpeg (libx264 CRF 17, hqdn3d, AAC 192k; two-pass loudnorm to -16 LUFS).
- p-ocr: tesseract, three passes (plain, lifted, dark-lifted) through ocr.py.
- p-claude: Claude (the agents above) for the script, the code and the checks.

### 5. The time (UTC, 18 Dec 2026)
- 19:38 article fetched and brief read; 19:39 script v0.1; about 19:40 fact check; 19:40 script v0.2; 19:42 narration from vault 9435f767890e; 19:43 to 19:50 render; 19:50 shown to Dinis; 19:50 to 20:30 OCR of both; 20:31 the v0.1 record; 23:35 Dinis's release words; 23:36 to 23:43 v1.0 render; 23:43 to 00:29 (19 Dec) OCR of both; 00:30 thumbnails and this record.

## Ingredients (sha256)
- article.md 47c53e8e2230e433fc6f47b63de7c82ce0a42cbb385f93e0d99d9d8b0346e816 (Article No. 697, v1.0.0; identical to the vault copy)
- Every other ingredient, one line each (images, the 22 voice clips, music, word timings, script, renderer, timeline, mix): ingredients.sha256 beside this file in the vault (40 lines).

## How it was made
- Timeline: each voice clip trimmed to its words, placed in order with short holds (holds.json): pre-roll 0.6 s, 3.0 s for the intro slide, cards held 1.2 to 3.0 s, credits 2.5 s, then the end card 4.2 s. V05 and V19, the two quotes, stay on screen 5.6 s and 4.9 s.
- Pronunciations as spoken ("Ess-git", "twelve hundred" and others); captions show the written forms.
- Mix: voice at full level; music at 0.08 under the voice and 0.24 in pauses, smoothed over 0.6 s; two-pass loudnorm: -16.9 LUFS integrated, true peak -4.5 dBFS.
- Captions: 37 pages, one file for both layouts.

## Outputs (vault 1xbx1xfl, recordings/rec-17-software-needs-a-grant-too/work/v1.0/)
| File | Size | Length | sha256 |
|---|---|---|---|
| rec-17-v1.0-L.mp4 (1920x1080) | 48,762,456 B | 2:58.4 | 436e4582d6005c68bba3f21ded596c96302348f9e9828bc70a4a3219eb2f3536 |
| rec-17-v1.0-P.mp4 (1080x1920) | 48,760,953 B | 2:58.4 | e05f52cc9e8b96a2393c635b779c575f33a9dbaca0147bdd669b59c4840e4356 |
| rec-17-v1.0.srt (37 pages, both layouts; same as v0.1) | | | 2b659c473001ab9ee30c9e4f53452389cf5319b0294a1048fbd79ea077c16321 |
| rec-17-v1.0.vtt | | | d0fb6cefd2ff33c0e3cd7bd84b4e40a1460b535e398b4fe236a08eabfc955928 |
| rec-17-v1.0-thumb-L.jpg (1920x1080, at 5 s) | | | 3f29e60d4e50e7a77299e485589d8d0582d39daed2e39cfe66a8088ea088c880 |
| rec-17-v1.0-thumb-P.jpg (1080x1920, at 5 s) | | | 57d6b4a24288f758960feb329655be903c16491d5bc065ccf0b3743b133af527 |
| audio mix.wav (same as v0.1) | | | d47234f34ed77227ea343f5a82e6cdddb5b9bff4172cc0d2cc1941232c18b391 |

## Checks
- OCR, three passes on every unique frame of the finals: landscape 2,333, portrait 2,323. Landscape has 6 flagged frames, portrait 49; every one was looked at by eye. Landscape: the end card's address and folder, and one cross-fade over a diagram. Portrait: the end card, and frames 422 to 493, where the dark-lifted pass reads the small print of the reach-and-grant diagram (held under V03 and V04) as one long string. No email, key, id, token or private name in either video. No stamp in any frame.
- Positive controls (dark frame at 88 s, both layouts): the ink line found by all three passes, the faint line by the lifted pass. Both pass.
- v0.1 passed cl-2.services.video's independent check; v1.0 differs only by the stamp. To do: its check of v1.0; its signed manifest, graph and Content Credentials.
