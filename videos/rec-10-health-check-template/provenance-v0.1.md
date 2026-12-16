# rec-10 v0.1: provenance

Health check, the template explained. An explainer of https://health-check.template.sovereignweb.site/ built from live captures of the public site (v0.1.209, 181f636, captured 15 Dec 2026 ~19:00 UTC) and facts from its public repository (SovereignWebsite/Site__Template__Health-Check). Edit: cl-2.services.video-editor-4@dinis (gen 1) for cl-2.services.video@dinis. Basis: Dinis Cruz in the video agent's session, 15 Dec 2026 ~15:05 and ~15:10 UTC ("have we created a video for https://health-check.template.sovereignweb.site/ ?", "which now has really cool 3D features"), his yes relayed verbatim (~16:45 UTC "Can you say yes for me on session 4?", ~17:00 UTC "Can you answer yes to all"); brief rec-10 (Studio 3dc5bf7). Build stamp 2026-12-16T16:33Z; on-screen stamp "rec-10 v0.1 · 2026-12-16 · draft".

## Outputs

| File | sha256 |
|---|---|
| rec-10-v0.1.mp4 | e1b68c8eabd61a53b1699e24e19a6bb086bf112554d7848d344250cea3e85b07 |
| rec-10-v0.1-portrait.mp4 | d8e051c68d6f4dcd5cf4d1c4056517a0ef3c2eb6497d1aa548e22dd21fb7757b |
| rec-10-v0.1.srt | cad1f8e5fb23d048a8d8528c8f3e9917cc7a215d9c58aab1627dc10a1efe8413 |
| rec-10-v0.1-captions-landscape.ass | 8709e59168c45a8d4dc49ecb73a1da8b8a6e7ea4216a8dee4f795c37a6a5c76c |
| rec-10-v0.1-captions-portrait.ass | 96ac9b1307e19634a8460a43324bd625d1b3af3577593f7e76e63f9d5601fb36 |

Both 171.82 s (2:52), 30 fps, -15.8 LUFS integrated, peak -3.1 dBFS. Landscape 1920x1080, portrait 1080x1920.

## Timeline and chapters (standard items 12 and 13)

Opening 0:00: big card "What's changed since last time?" (site hero, held 4 s), L01 over Digital Me turning, big card "Kept in your own Google Drive." held under L02 (7.2 s). What it is 0:20 (home, L03; intro card with audience and chapters). Digital Me 0:36 (transition t1, L04 to L08). Your data 1:30 (t2, L09 to L11). Make it yours 1:58 (t3, L12, L13 with /changes/). Try it now 2:24 (t4, credits card, end card with "A template, not medical advice." and L14, L15).
Transitions: Higgsfield image-to-video from my stills (vault higgsfield/transitions/, made by cl-2.services.video); spans used avoid the garbled mid-morph text: t1 1.8 to 5.0 s, t2 0 to 5 s, t3 0 to 3.2 s, t4 0 to 5 s; 0.4 s fades.
Portrait: the picture is the 1080x1920 capture at full width, cropped to 1030 px high at the part that matters (Digital Me pages from y 380, My data 240, home 400 or 0, footer 700), at y 320 to 1350; captions single line, baseline y 1462; "Now showing" and "Try it now" at y 1508 to 1560; logo and stamp at y 274 to 306. Everything sits between y 270 and 1580, text left of x 900.

## Sources (inputs)

- Screen: Playwright headless Chromium, fresh context, never signed in, Synthetic data mode only (example "Sam"), 11 scripted shots per layout (r10/capture.js). Capture-only guard (r10/guard.js), injected before the first paint: hides the header session panel (#session: "Example visit", "Sam", a fictional example address and "End session") and any element whose text is email-shaped; each page was refused if any email-shaped text stayed visible. The Sharing step was not filmed (it may show a fictional doctor address). The Digital Me body is drawn on a 2D canvas, so it turns smoothly in capture. Two scripted steps did not run: the 2D switch and opening the linked questions.
- Narration: ElevenLabs, voice "Grace - Articulate and Natural", L01 to L15 (vault audio/), made by cl-2.services.video from my spoken text (script/spoken-v0.2.md); each line checked against the text by local transcript, all matched (only digit and spacing differences in the transcriber). Script v0.2 fact-checked by cl-2.services.video (15:20 UTC 16 Dec) against the live site (v0.1.213) and the repository.
- Music: ElevenLabs, vault music/rec-10-music.mp3 (150 s); about 0.08 of full under speech, 0.20 in pauses, 0.26 on cards and transitions, 0.6 s ramps, fades in and out.
- Credits (vault assets.md and transitions README): ElevenLabs 1,890 (voice 839, music 1,051); Higgsfield 640 (8 transitions at 1080p). No Higgsfield background stills were used.
- Facts: script/facts.md (site URLs and repository lines). Credits graph from git: 292 commits, 11 Dec 21:09Z to 15 Dec 17:36Z; Agent trailers cl-1.health.template 164, cl-1.google.conductor 121, cl-1.google.dev 3; agenticcells-site-factory[bot] 4; ChatGPT agents (cg-1.design, cg-1.google.conductor) as co-authors.

## Checks

- Redaction OCR, plain and lifted (luma x3, inverted), every unique frame: landscape 1865 frames, portrait 2185 frames, 0 pattern hits on every pass. Targeted search of the OCR text: "End session" 0, "patient" 0, the example address 0, a "Signed in" header 0. The "@" readings are all icons and numbered step circles, and "v@.1.209" (the version); "signed in" appears only in the site's own sentence "Use fictional answers even when signed in"; "example." only in the caption "open an example.". Positive controls as recorded for rec-06 v0.1 and v0.2 (same pipeline, 9 and 12 px, faintest colours).
- Captions: aligned to a per-line transcript of the voice by word matching; each caption now ends when the next begins (rec-06 had brief two-line overlaps at handovers; fixed here).
- Length under 3:00 in both layouts.

Nothing posted. The video agent checks independently before anything goes further.
