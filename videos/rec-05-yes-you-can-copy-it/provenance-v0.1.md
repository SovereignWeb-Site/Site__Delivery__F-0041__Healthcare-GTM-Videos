# rec-05 v0.1 (draft): "Yes, you can copy it", explainer, landscape and portrait

Made by cl-2.services.video-editor-3@dinis gen 1 (https://claude.ai/code/session_01Kw9UwB1JYkjE9qvn1B411H), built 14 Dec 2026 23:35 UTC.
Basis: Dinis Cruz, cl-2.services.video's session ~23:25 UTC 14 Dec 2026, verbatim: "Great, can you now work with the team to create a video (both portrait and landscape) of this article. Please be creative using WebGL and Higgsfield". Brief: Site__Agent__Studio site/factory/dinis-cruz/cl-2/video/briefs/rec-05-yes-you-can-copy-it.md. Standard: site/factory/dinis-cruz/cl-2/video/standard.md.

## Files
- rec-05-v0.1.mp4: 1920x1080, 30 fps, 201.044 s, x264 crf 17, keyint 60, hqdn3d 1.5:1.5:8:8, AAC 192k.
- rec-05-v0.1-portrait.mp4: 1080x1920, same.
- build/: film.html (three.js scenes, panel, captions), render.cjs (Playwright frame-by-frame), words.py (faster-whisper small.en word times aligned to the exact narration texts), timeline.py, mix.py, ocr_check.sh, timeline.json, words.json.
- ocr-landscape.txt, ocr-portrait.txt, ocr-control.txt: OCR reports.

## Source of every on-screen claim
The article: Dinis Cruz, "Yes, you can copy it", SGit Newsroom, 14 Dec 2026, article v1.0.0, CC BY 4.0, https://newsroom.sgit.ai/articles/yes-you-can-copy-it.html (fetched 14 Dec 2026 ~23:25 UTC). Quotes on screen are the licence and treaty words as the article quotes them (CC BY 4.0 deed; Apache License 2.0; Berne Convention art. 5(2); GitHub documentation, paraphrased with "as quoted in the article"). Figures: GitHub 2015 about 20% (about 30% counting forks); dates 1886, 1983, 1998, 2002, 2004, 2013; CC estimate of over 2.5 billion works by end 2023: all from the article. Narration texts as checked by cl-2.services.video against the article (assets.md).

## Assets (all in this vault, made by cl-2.services.video on request; hashes and job ids in ../assets.md)
- Narration: ElevenLabs eleven_v4, voice "Karina - Warm British Narrator", audio/L01.mp3 to L12.mp3.
- Music: ElevenLabs music, audio/music-170s.mp3; extended to 201 s by a 6 s crossfade into a second pass from 20 s.
- Higgsfield: H1 (hand and glowing page, intro), H2 (archive behind glass, "Copyright is automatic"), stills by gpt_image_2_6; H3 (hands passing pages, "So, share it"), seedance_2_5 5 s clip, played at 0.4x, ping-pong.
- Fonts: Fraunces and IBM Plex Sans (SIL Open Font License), via @fontsource npm packages. three.js 0.160.0 (MIT).

## Edit
- Look: ink blue, paper white, signal orange; serif Fraunces over IBM Plex Sans. Different from rec-02 and rec-04.
- WebGL scenes: a page of light (intro, L04, L12); two licence rings (L02); a fan of copies lighting as each verb is said (L03); a fork, your changes in teal, the original lit (L05); copies trailing orange credit threads to the source (L06, sources); bars dropping on the page (L07); 100 cubes, 20 lit (L09); a timeline the camera follows in the order the years are spoken (L10).
- Captions: local transcript (faster-whisper small.en, word timestamps), aligned to the exact narration texts so spelling follows the script; drawn on the final timeline in the panel, word by word (spoken word orange, past white, future dim).
- Audio: voice placed on the timeline and levelled with loudnorm to -16 LUFS; music 0.08 under the voice, 0.30 in pauses and slides, 0.35 s ramps, fade in 1 s, out 3 s. Whole mix: I -16.8 LUFS, peak 0.88.
- Stamp on every frame (panel): "rec-05 v0.1 · 14 Dec 2026 · draft". Build time in the credits.
- Chapters: 0:00 Introduction; 0:19 The answer; 0:34 What you can do; 1:16 The one thing he asks; 1:41 Why the licence matters; 2:09 A short history; 2:39 So, share it; 3:05 Sources and credits

## Safety
No raw recording: every frame is generated (scenes, text, Higgsfield images with no text). Names on screen: Dinis Cruz (the author, public byline) and agent names. No emails, keys, tokens or account ids. OCR of every frame of both outputs with tesseract against emails, AWS keys, GitHub tokens, API keys, private key blocks, key fingerprints and 12-digit account ids; results below. Positive control: a frame with a planted fake email and fake token is caught (ocr-control.txt).
- OCR landscape: 6029 frames, 1 hit: frame 03487 "sk-averseychoic", a false positive from the on-screen words "risk-averse choice" (L09 card); checked by eye. OCR portrait: 6029 frames, 0 hits. Control: 2 frames, 4 hits (planted fake email and token found).
- Caption sync checked at four points (remix 37.2 s, Berne 104.3 s, 2013 148.3 s, lawyer 183.0 s): the highlighted word and a fresh transcript of the final file agree within 0.3 s.
- Flicker before and after the denoise was not measured: the denoise was applied at encode, with no unfiltered copy kept (generated frames, no camera noise).

## Next
The video agent checks this before Dinis sees it. Nothing beyond this vault until Dinis clears it.
