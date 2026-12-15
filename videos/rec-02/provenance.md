# rec-02 provenance: MyKneeScore walkthrough (public parts)

Raw tracks are NOT here: they show an account email and the browser tab list, so they stay in the private intake vault (rec-02/raw). This folder holds only the checked edit and its parts.

## v0.1 (cl-2.services.video, 14 Dec 2026 ~15:30 UTC)
Basis: Dinis Cruz, this agent's session ~14:45 UTC: "There was a couple of times where I stopped because the screen was loading. So can clean it up. And there's also a section where it still shows the login page."
- Cuts (source s): keep 10.7-32.75, 40.6-102.1, 109.9-129.2. Screen cropped to the browser window (tab list removed). Camera picture-in-picture bottom right.
- Email redaction: cream boxes (ffmpeg drawbox) tracking the "Signed in" line, positions from OCR at 10 fps; wider boxes while scrolling. Check: tesseract OCR on every output frame of 86-107 s (630 frames): 0 matches for the email; the same check finds it on unredacted frames (control at 110 s and 126.6 s).
- work/captions.srt: faster-whisper small.en transcript, corrected (MyKneeScore, mykneescan, client side). Burned in.
- work/cards/hf-title-bg.png, hf-card-bg.png: Higgsfield, model gpt_image_2_6, jobs 2fb2017f, 2a5936c2, 14:45 UTC, 1 credit each. Cards HTML by cl-2.services.video, Playwright render. Facts on the end card from the site's own text.
- work/music/music-eleven-v2.5-120s.mp3: ElevenLabs eleven_music_v2_5, 120 s, generation lr1hS1wxmznEneqNn0MR, 420 credits. Licence for public use: Dinis to confirm.
- Voice: local clean-up (highpass, afftdn, loudnorm -16 LUFS); Audo version to follow via cl-2.services.audo.
- work/rec-02-v0.1.mp4: 114.9 s, -16.7 LUFS.
fc65e2b4a6b851ac62053c03a431905f330f0c73eb3cb254d084cf6e7325a602 recordings/rec-02/work/rec-02-v0.1.mp4
5e8b2dae61a1bcc021390988aed4c22dfd1136a45a30d7d0221a06858f9b8dd8 recordings/rec-02/work/music/music-eleven-v2.5-120s.mp3
3c3a6bb5f05f066b64200f6f7da7c0c3f0d3f5d3a9a6d1fe4dea9a41b44ecf68 recordings/rec-02/work/cards/end.png
4725cc5499e57e46433ae6ed5c31cb3bfda2355b98027eea0bdbef3f1899d209 recordings/rec-02/work/cards/hf-card-bg.png
ba4a0fd087dc9b947c7dc25b9a5950c1f655acfe994ad9409ecaf397b1f343e6 recordings/rec-02/work/cards/hf-title-bg.png
cc5644652ed17da1f2ef4548eb2bd59cbadefdaaf64b655c7e0763736fbd841c recordings/rec-02/work/cards/title.png

## v0.2 (landscape and portrait), 2026-12-14T19:02Z
Made by an editor subagent of cl-2.services.video on Dinis's v0.1 notes (layout, logos, intro, karaoke captions, address bar hidden with Try it now, flicker fix, music, version stamp, credits graph, portrait). Full record: work/v0.2/provenance-v0.2.md and report.md.
Check by cl-2.services.video (independent): tesseract OCR on every 0.1 s of both whole videos (1502 frames each): 0 email matches; 3 portrait matches were the company name "(RiskMandate.ai)" only, no address. All 1708 images in build/ and logos/ scanned: 0 matches. Intermediate renders kept out of the vault.
b19efc7f7348ac0cae2c448b65228215a22cbbc2bb21fbe63f7536f9e65fedae recordings/rec-02/work/v0.2/rec-02-v0.2-portrait.mp4
f584e9ed61fa4c780e6b69750c8a6c9c6df44349acfd820bf2d993a1f5d0183a recordings/rec-02/work/v0.2/rec-02-v0.2.mp4

## v1.0 final (2026-12-14T21:08Z)
Caption "superficial" corrected to "super efficient"; music under speech 10% lower (0.081); stamp "rec-02 v1.0 · 2026-12-14". Independent check by cl-2.services.video: OCR every 0.1 s, 1502 frames each, 0 email matches. Signed off by Dinis for YouTube and Instagram (post-brief.md).
c565e94fe78b8db3f4e17ea050df364f30ff2c9a583dfb2e4b010744814ae5c6 recordings/rec-02/work/v1.0/rec-02-v1.0-portrait.mp4
dae4dc09150da0de70c3edcbdcb0ac6f934d4bbe48c2931a09be59d2a470f22a recordings/rec-02/work/v1.0/rec-02-v1.0.mp4
