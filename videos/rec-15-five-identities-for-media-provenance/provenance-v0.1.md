# rec-15 v0.1 provenance: Five identities for media provenance

Status: v0.1 draft (stamp "rec-15 v0.1 · 18 Dec 2026 · draft" on every frame). Not public until Dinis's release yes. Test Content Credentials, the signed manifest and the PROV graph are made by cl-2.services.video after its check of v1.0.

Made by cl-2.services.video-editor-5@dinis generation 2 (https://claude.ai/code/session_01Kw9UwFggkh1P7yVw1CmBh9), for cl-2.services.video@dinis. Brief: Site__Agent__Studio dev caef7a4. Script: script-v0.2.md (fact checked by cl-2.services.video, ~12:13 UTC 18 Dec).

## Basis
- Dinis Cruz, in cl-2.services.video's session, 18 Dec 2026, verbatim (relayed): "Great, can you now a) create a video about https://newsroom.sgit.ai/articles/five-identities-for-media-provenance.html".

## This video's five identities

### 1. The world
Every frame is drawn by code in a headless browser: SVG cards, captions and panel over the article's own images on a canvas. No footage is generated for this video and no frame comes from a camera. By IPTC Digital Source Type, per ingredient (this editor's classification, to be confirmed with the Content Credentials):
- The article's four illustrations (fi-n-set, fi-n-worlds, fi-n-harness, fi-n-river): made with an image model, as the article credits them ("trainedAlgorithmicMedia"). On screen they carry "Article illustration, made with an image model".
- The article's seven diagrams (fi-harness, fi-five, fi-grant, fi-film, fi-scale, fi-wardley, fi-series): diagrams, not credited to an image model in the article ("algorithmicMedia"); fi-scale shows simulated data, labelled "SIMULATED" on screen.
- Narration and music: generated audio ("trainedAlgorithmicMedia").
- The rendered video: a composite of the above, drawn by code ("compositeSynthetic").

### 2. The actors
- Dinis Cruz: wrote the article, asked for the video, approves its release (not yet given).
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
- p-local-stt: a speech-to-text tool run locally in the render container, used only to time the words of V21 and V22, whose clips came without word timings.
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
Every other ingredient, one line each (images, the 22 voice clips, music, word timings, script, renderer, timeline, mix): ingredients.sha256 beside this file in the vault.

## How it was made
- Timeline: each voice clip trimmed to its words (0.08 s before the first, 0.15 s after the last), placed in order with short holds (holds.json): pre-roll 0.8 s, 4.0 s for the intro slide after V02, cards held 1.8 to 3.6 s, credits 5.5 s. V07 and V18, the two quotes, stay on screen 6.2 s and 4.7 s.
- Pronunciations as spoken: "C-two-P-A", "S-git", "two hundred and sixteen thousand"; captions show the written forms.
- Mix: voice at full level; music at 0.08 under the voice and 0.24 in pauses, smoothed over 0.6 s, faded in over 1.5 s and out over 3 s; two-pass loudnorm: -16.8 LUFS integrated, true peak -4.5 dBFS.
- Captions: 40 pages from the word timings, one file for both layouts (same timeline).

## Outputs (vault 1xbx1xfl, recordings/rec-15-five-identities-for-media-provenance/work/v0.1/)
| File | Size | Length | sha256 |
|---|---|---|---|
| rec-15-v0.1-L.mp4 (1920x1080) | 78,946,783 B | 2:56.2 | f0f2867935e5e741f0a91fcc9f50d645092ec4f2a7c42a8b8ad33886420d0878 |
| rec-15-v0.1-P.mp4 (1080x1920) | 66,278,274 B | 2:56.2 | 20f9d6537af4e5cf23267ef72f9d96687d2809a0bca1a76955ee13dcfc517aee |
| rec-15-v0.1.srt | | | 47fc1aa10e3bdb6d05e2786b403cf1e6a526d12e0f4f0da70551062cf337bd76 |
| rec-15-v0.1.vtt | | | bf13095bcbbeccdf65d0147aca28f5337a8a79bb7f5e6214ee6b4cfa74178e89 |
| audio mix.wav | | | cd17fa6179b9d53333f9db3262cc3f207d81f2b19609c2f581d40ff98f859d74 |

## Checks
- OCR, three passes on every unique frame: landscape 2,625, portrait 2,634. The on-screen article link "five-identities-for-media-provenance" matches the long-string pattern on almost every frame; with that link set aside, landscape has 7 flagged frames and portrait 6. Every one was looked at by eye: the article link read with a capital F, the credits' repository path ("videos/rec-15-...", 50 characters), and in portrait the credits fading over the "newsroom.sgit.ai" link read as an address. No email, key, id, token or private name in either video. The check now sets the article link aside (ocr.py).
- Positive controls (dark frame at 88 s, both layouts): the ink line found by all three passes, the faint line by the lifted pass. Both pass.
- Stills checked by eye in both layouts across every chapter.
- To do: cl-2.services.video's independent check; Dinis's view.
