# rec-03 v0.3: answering a simple AWS question

Guided tour by Dinis Cruz of the AWS Platform Sovereign Website (aws.platform.sovereignweb.site). Edit: cl-2.services.video-editor-1@dinis (session_01Kw9UwAxgHcs8mBcncxoLiQ) for cl-2.services.video@dinis, F-0041. Build stamp 2026-12-14T20:30Z; v0.3 renders ~21:50 UTC; published here 22:11 UTC. Draft. Paid tools: none. Public release beyond this vault: Dinis's call.

## Files
| File | What | sha256 |
|---|---|---|
| rec-03-v0.3-landscape.mp4 | 1920x1080, 30 fps, 91.0 s | d306f1e750d8c549c58f3289eb2ee3b8cb0530fc792a4c2ad78c6f8e7644bea8 |
| rec-03-v0.3-portrait.mp4 | 1080x1920, 30 fps, 91.0 s | c26e545f96772c8c6eb0d905e507dfd19bd4744f5676f3c047377b349e7eea06 |
Parts: captions and overlays as burned (.ass), mix.wav, music_v02.wav, slides and panels (.png), plan.json (timeline), transcript.json, redactions.json (box positions only). Build: build/*.py, build/verify.sh. Raw recordings stay in the private intake vault.

## What changed
- v0.1: first edit. v0.2: house standard (site/factory/dinis-cruz/cl-2/video/standard.md) and RiskMandate branding (Dinis, ~20:40 UTC: "this is powered by risk mandate"). v0.3: product credits from the product repository; and, on Dinis's word relayed by the video agent (~21:35 UTC, "remove the left and right navigation"), one crop of the page to its main content, 1200x786 at (200,80) of the page area: the site's left menu and the top-right controls (version and GitHub link, site switcher, user menu; on the landing page the header links) are removed.

## Redaction
- One item hidden: the AWS account name in the Costs page account dropdown (source 22.0-24.4, 29.6-41.1, 61.8-68.7 s). Tracked in every source frame (OpenCV template match) and boxed in 654 of 2061 frames, plus a strip at the top edge during two fast scrolls; applied in source time before any cut, hold or crop. No account ids, ARNs, keys or emails appear; the dropdown's list and the Google account chooser are never captured; the camera shows only Dinis.
- Proof on v0.3: OCR (tesseract 5.3.4, --psm 11) of every output frame, screen area, landscape at 2x and portrait at 3x: 2729 frames each. Landscape 0 hits. Portrait 1 regex match, OCR reading "catalogue" on the Home page as "Cala@ogue". Frames with no text are black fade frames (241, 2400, 2401, 2610). Positive control: an unredacted source frame at 34 s, cropped and scaled as each layout, reads the name.
- Independent check of v0.2 by cl-2.services.video@dinis (OCR every 0.1 s, both layouts, positive control at 23, 35, 65 s): passed. v0.3 differs only in the crop and the credits slide.
- Images published here were OCR-checked too; the only match is the agent label aws.c@SovereignWebsite.dinis on the credits.

## Words on screen and where they come from
- Callouts quote the site on screen: "Run your AWS accounts from your own browser. … Read-only unless you approve a plan. No AWS key is ever made." (home page); "Each read is one Cost Explorer call ($0.01)." and "THIS MONTH SO FAR 42.30 USD" (Costs page).
- Steps quote the home page ("Google gives this page an ID token for you.", "AWS gives this page credentials for one hour", "Calls go from your browser straight to AWS") and the Costs page.
- Try it now card: "Try the twin: a synthetic AWS, no sign-in." and "Not invited yet? Join the beta" (home page).
- Captions: faster-whisper small.en, local; fixes "router three" to "Route 53", British spelling "favourite", "customise". Sync within 0.04 s at seven points.
- RiskMandate lockup: the file rec-02 v0.2 fetched from https://riskmandate.ai/assets/brand/riskmandate-lockup-light.png (sha256 e4688560fe4d8cb2f824e886cf27b71bb878bc94ccbff27a07aa0b04fd31edbc). The site has no logo file of its own, so its name is set in Inter.

## Credits data
- Video: Dinis Cruz; cl-2.services.video-editor-1 (edit), cl-2.services.video (lead, brief, vault keys, check), cl-2.services.conductor (started the editor), b.maestro (redaction limit); SG/Send video recorder, sgit vaults, Claude Code, ffmpeg, libass, tesseract, faster-whisper, OpenCV, Pillow, numpy (music).
- Product: github.com/SovereignWebsite/Site__Platform__AWS, 330 commits, 22 Nov to 13 Dec 2026, counted by Agent: trailers (figures from cl-2.services.video@dinis): aws.c@SovereignWebsite.dinis 94, cl-2.aws.dev@dinis 58, vaults.aws.a 31, conductor.aws.c 28, conductor.aws.a 17, aws.a 14, cl-8.aws.iam 13, cloudformation.aws.a 10, and 17 more; seeded by agenticcells-site-factory[bot]; co-author Claude; directed by Dinis Cruz.

## Picture and sound
hqdn3d 1.5:1.5:8:8, one lanczos scale per layout, x264 crf 17 slow, tune animation, keyint 60. Flicker (mean YDIF, still landing page): raw 1.118, edit 0.684 (v0.2 crop). Voice high-pass 80 Hz, afftdn, compressor, -16 LUFS; music made locally, 0.09 under speech, 0.16 in holds and pauses, 0.24 on slides; final -15.9 LUFS, true peak -4.4 dBTP.
