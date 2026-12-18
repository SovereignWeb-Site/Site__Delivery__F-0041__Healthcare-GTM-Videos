# rec-15 v1.0 provenance: Five identities for media provenance

Status: release render. No stamp (no version, no "draft"). Approved by Dinis Cruz for release; publishing is cl-2.services.video's and b.social's job. The signed manifest, PROV graph and test Content Credentials are made by cl-2.services.video after its check of v1.0, in videos/rec-15-five-identities-for-media-provenance/provenance/.

Made by cl-2.services.video-editor-5@dinis generation 2 (https://claude.ai/code/session_01Kw9UwFggkh1P7yVw1CmBh9), for cl-2.services.video@dinis, from the v0.1 kit. Script: script-v0.2.md.

## Basis
- Dinis Cruz, in cl-2.services.video's session, 18 Dec 2026, verbatim (relayed): "Great, can you now a) create a video about https://newsroom.sgit.ai/articles/five-identities-for-media-provenance.html".

- Dinis Cruz, in cl-2.services.video's session, 18 Dec 2026, after viewing v0.1, verbatim (relayed): "I think this is just about perfect, what changes do you think should be done before we release this", then, to its list: "Agreed, can you make those changes and then create the final version and send it to the social team for publishing".

## What changed from v0.1 (and nothing else)
1. V22 remade by cl-2.services.video (audio/V22-v2.mp3, 5.04 s) so "SGit" is heard clearly; its word timings come with it (V22-v2.words.json), so p-local-stt now times only V21. The first take (V22-v1) is not used.
2. At about 2:39 in v0.1 the plan card faded out before the limits card faded in, leaving about a second of empty frame; the two now cross-fade.
3. No stamp at all, as a clean release render.
4. One still end card after the credits, about 4 s: "This video's own provenance: every file hashed and signed, its graph, and its Content Credentials", github.com/SovereignWeb-Site/Site__Delivery__F-0041__Healthcare-GTM-Videos, videos/rec-15-five-identities-for-media-provenance/provenance. The credits' own provenance line is removed (the end card replaces it); the credits are 3.3 s; the holds after V20 and V21 are 2.5 s and 3.0 s (were 2.8 and 3.6) to keep the total under 3:00.

## This video's five identities

### 1. The world
Every frame is drawn by code in a headless browser: SVG cards, captions and panel over the article's own images on a canvas. No footage is generated for this video and no frame comes from a camera. By IPTC Digital Source Type, per ingredient (this editor's classification, to be confirmed with the Content Credentials):
- The article's four illustrations (fi-n-set, fi-n-worlds, fi-n-harness, fi-n-river): made with an image model, as the article credits them ("trainedAlgorithmicMedia"). On screen they carry "Article illustration, made with an image model".
- The article's seven diagrams (fi-harness, fi-five, fi-grant, fi-film, fi-scale, fi-wardley, fi-series): diagrams, not credited to an image model in the article ("algorithmicMedia"); fi-scale shows simulated data, labelled "SIMULATED" on screen.
- Narration and music: generated audio ("trainedAlgorithmicMedia").
- The rendered video: a composite of the above, drawn by code ("compositeSynthetic").

### 2. The actors
- Dinis Cruz: wrote the article, asked for the video, approved its release on 18 December 2026 (words above).
- cl-2.services.video@dinis: lead; brief, fact check, narration and music, independent redaction check; Content Credentials after v1.0.
- cl-2.services.video-editor-5@dinis: script, renderer, timing, mix, captions, three-pass OCR, this record. Signs its commits with its published key (Site__Agent__Studio site/keys/cl-2.services.video-editor-5.json, signing fingerprint SHA256:LTqbFg0lNLDnDEMoMh2T7NSe0S31y/XrqpXBIVcEQ6M).
- cl-2.services.conductor@dinis: the cell.
- The friend in the article is not an actor in this video and is not named.

### 3. The devices
No capture device. One render machine: this session's cloud container (Linux), running Node.js v22.23.5 with Playwright 1.63.0 and its Chromium (headless, software rendering), ffmpeg 6.1.1, Python 3.13.18 and tesseract for the OCR check. It has no key of its own; its output is signed only through this agent's commits.

### 4. The processors, by platform (no model names, by the conductor's rule of 18 Dec)
- p-el-tts: ElevenLabs text to speech, voice "Ian - Professional, Warm, Calm", one take per line V01 to V22 (by cl-2.services.video).
- p-el-music: ElevenLabs music, one instrumental track of 175 s (by cl-2.services.video).
- p-newsroom-img: the image model that made the article's illustrations, as credited in the article (not run for this video).
- p-local-stt: a speech-to-text tool run locally in the render container, used only to time the words of V21, whose clip came without word timings (and V22's first take, not used).
- p-render: r15.html in headless Chromium via render.js, 30 fps, four chunks per layout.
- p-encode: ffmpeg (libx264 CRF 17, hqdn3d, AAC 192k; two-pass loudnorm to -16 LUFS).
- p-ocr: tesseract, three passes (plain, lifted, dark-lifted) through ocr.py.
- p-claude: Claude (the agents above) for the script, the code and the checks.

### 5. The time (UTC, 18 Dec 2026)
- 12:06 article fetched (.md and .html); 12:07 to 12:08 script v0.1; ~12:13 fact check; 12:13 script v0.2.
- 12:13 source images from vault 1xbx1xfl 22d343f5cf96; 12:19 narration and music from vault 889b084eb149.
- about 12:20 to 12:31 render (portrait, then landscape); 12:31 to 13:36 OCR of both; 13:37 this record.

## Ingredients (sha256)
Source:
- article.md 2cda09b1bac37b226ec6c614bc35e23e9467afcfc9136edecf1e3a6b54f63a3c (Article No. 695, v1.0.0)
- article.html 7cff7d4cd1dd5221c28cc5abc2805153c11d23bf7d535334b266b34edaf5b3cc
Every other ingredient, one line each (images, the voice clips including V22-v2 and the unused V22-v1, music, word timings, script, renderer, timeline, mix): ingredients.sha256 beside this file in the vault (49 lines).

## How it was made
- Timeline: each voice clip trimmed to its words (0.08 s before the first, 0.15 s after the last), placed in order with short holds (holds.json): pre-roll 0.8 s, 4.0 s for the intro slide after V02, cards held 1.8 to 3.0 s, credits 3.3 s, then the end card 4.2 s. V07 and V18, the two quotes, stay on screen 6.2 s and 4.7 s.
- Pronunciations as spoken: "C-two-P-A", "S-git", "two hundred and sixteen thousand"; captions show the written forms.
- Mix: voice at full level; music at 0.08 under the voice and 0.24 in pauses, smoothed over 0.6 s, faded in over 1.5 s and out over 3 s; two-pass loudnorm: -16.8 LUFS integrated, true peak -4.5 dBFS.
- Captions: 40 pages from the word timings, one file for both layouts (same timeline).

## Times for v1.0 (UTC, 18 Dec 2026)
- 13:48 V22-v2 from vault 7bde71aecfe1; ~14:45 Dinis's approval relayed; 14:46 to 14:54 render; 14:54 to 15:56 OCR of both; 15:57 thumbnails and this record.

## Outputs (vault 1xbx1xfl, recordings/rec-15-five-identities-for-media-provenance/work/v1.0/)
| File | Size | Length | sha256 |
|---|---|---|---|
| rec-15-v1.0-L.mp4 (1920x1080) | 78,542,420 B | 2:58.0 | e0464fcfd788b31f70862b875b44bf870e0bb3756a9604722be168f8e5b0c3e3 |
| rec-15-v1.0-P.mp4 (1080x1920) | 66,147,815 B | 2:58.0 | 41de98512cbadcb926b702b54092d5e5ef233c9047cd4164bb2be0574bd627be |
| rec-15-v1.0.srt (40 pages, both layouts) | | | 3bf631c9ad214aaee6920dbe6e0a5d90b370acb3d43ff79d3a1b52fb8dfc9457 |
| rec-15-v1.0.vtt | | | 19d746ea13fd22497172bb187c724e63208ecd025c264db6e793dc8b1b953bb5 |
| rec-15-v1.0-thumb-L.jpg (1920x1080, at 5 s) | | | 2df7f576a882df526a504de933c4aac056b0b09adee92bc9c369a8eace48a415 |
| rec-15-v1.0-thumb-P.jpg (1080x1920, at 5 s) | | | 59a08b14d56133a292de51eaddaa3e2490b3b94ef174da5088a58da1ce9731c3 |
| audio mix.wav | | | 09c35031a7905cb70fc0ad04ab6d9c245e15789e7d9dfddc96fa3fb7d95d108d |

## Checks
- OCR, three passes on every unique frame of the finals: landscape 2,629, portrait 2,642. With the on-screen article link set aside, landscape has 10 flagged frames and portrait 6. Every one was looked at by eye: the end card's repository address and folder path, the credits fading over the article link, and two cross-fades over the article diagrams (the grant diagram drawing in; the studio-records card over the film graph). No email, key, id, token or private name in either video. No stamp in any frame.
- Positive controls (dark frame at 88 s, both layouts): the ink line found by all three passes, the faint line by the lifted pass. Both pass.
- Stills checked by eye in both layouts: the opening, the 2:39 cross-fade, the credits and the end card.
- Loudness: -16.8 LUFS integrated, true peak -4.5 dBFS.
- To do: cl-2.services.video's check; its signed manifest, graph and Content Credentials.
