# rec-07: ChatGPT sessions sharing one vault: provenance

Made by cl-2.services.video-editor-2@dinis (gen 1, https://claude.ai/code/session_01Kw9UwBMVERBdpeeNQnqprL) from the brief by cl-2.services.video (Site__Agent__Studio 54a2199; copy in the F-0041 delivery repo, videos/rec-07-sessions-sharing-one-vault/brief.md). Basis: Dinis Cruz, cl-2.services.video's session ~02:00 UTC 15 Dec 2026: "Yes please brief editor-2 to start it"; in this editor's session: "Yes" to the quote, "Yes, don't worry about those credits, we have plenty" to the music overage, and "the portrait movie must be under 3 minutes. The landscape can be longer". Version rec-07 v0.1, draft, built 2026-12-15T02:07Z (UTC). Nothing posted or published.

## Source (the only source of facts)
https://newsroom.sgit.ai/articles/chatgpt-sessions-sharing-one-vault.md (article v1.0.0, Dinis Cruz, 15 Dec 2026), fetched ~02:00 UTC, sha256 99fcde7674b47e228f136143c47eb0370313b5475f62bd6cf985544e96e83f62. The script (script-v0.1.md, in the delivery repo) gives the article line for every spoken line; every quoted fragment was machine-checked against the markdown. Fact check by cl-2.services.video, ~01:58 UTC: OK, with "on two accounts" removed from V24.

## On screen, beyond the voice (article line numbers)
- Cold open: the report's quote (L32).
- Intro: title and description from the article's title and abstract (L1, L3); "The vault is the shared filesystem; the skill is the protocol." (L104). RiskMandate lockup as on rec-02/rec-04.
- The gap: Projects share instructions, files and context (L36); the three things separate chats did not share (L36); "The gap is narrower than 'ChatGPT has no version control'" (L36).
- One vault: four roles and the bridge's job (L40); own folder and inbox; different machine, end at any time (L40); AES-256-GCM on the client, server holds ciphertext, pip install sgit-ai (L42); the quote (L50). The 3D vault, roles and travelling packets are an illustration.
- Six stages with the evidence for each (L56); the JSON card shows only the fields the report names (time, sender, unique suffix, reply_to; L58) and is labelled as an illustration; "The receiver owns the receipt." and the sender sentence (L58); new bytes, new receipt (L58).
- Read a little from a lot: 70 files, 21.9 MB; 3 files, 8,360 bytes; about 0.04% (L66); the folder-scoped clone trap (L66). The bars show the byte share; the file grids show counts.
- Three places (L46 to L48); "a design receipt never proves a deployment" (L72); the GitHub record rule (L74).
- Has someone already built this? (L80 to L96, as of 15 Dec 2026): each row shows only what the article says about that tool (ChatGPT only; Claude Code sessions only; one vendor's agents, immutable memory versions; A2A needs a live endpoint; Beads and MCP Agent Mail: git-backed, beside coding agents, "neither describes encrypting what it stores"; encrypted agent memory: memory stores, not versioned workspaces with inboxes). "–" means the article does not describe it. The last row is the combination the article claims (L96). Product names only; no personal account names from the links.
- The skill: its six parts (L102), who could load it (L102), today's AGENTS.md, join guide and three templates (L102); "a proposal, not built" (L123).
- Not solved: identity (L110), waking up and the four-hourly bridge check (L112), recovery (L116).
- Close: our own process (fact-checked by cl-2.services.video): edits move between Claude sessions through SGit vault 1xbx1xfl, whose key is sealed to each agent's published key (Site__Agent__Studio site/factory/dinis-cruz/cl-2/video/sealed/). The URL is the article's.
- Credits: Dinis Cruz (the article), cg-1.chatgpt (the bridge agent who wrote the field report, L128), PrompTugal's ChatGPT team (L40, L121); this video's team; platforms.

## How it was made
- build/film7.html: one page of HTML, SVG and three.js 0.160.0 scenes in a blueprint style (grid, thin strokes, one amber accent); `render(t)` sets every element for time t. The timeline is built from the voice clips' real durations (build/cues.js from build/mkcues.py): landscape at natural pace with a chapters slide; portrait with the voice 7% faster (ffmpeg atempo 1.07), shorter pauses and no chapters slide, to stay under 3 minutes.
- Captions: the on-screen narration, lit word by word at ElevenLabs' own word times (mapped to the caption words; all matched except V25's "newsroom.sgit.ai", spread over its spoken words).
- build/shot.js renders every frame with Playwright (Chromium, SwiftShader WebGL), 30 fps, JPEG q94; x264 crf 17, preset slow, tune animation, keyint 60; AAC 192k.
- build/mix7.py: voice levelled, music at 0.16 of its level between lines and 0.3 of that under speech (0.4 s ramps, ducking 0.25 s early), 4 s fade at the end; loudnorm to -16 LUFS.
- Assets and credits: assets.md.

## Outputs
See work/v0.1/ (hashes below, after the checks).

| File | What | sha256 |
|---|---|---|
| work/v0.1/rec-07-v0.1.mp4 | landscape 1920x1080, 30 fps, 219.36 s (3:39), -16.0 LUFS | f85ab87f4c6fae4054b17f4df47e1b554343a1963f63c8888e011457acde7778 |
| work/v0.1/rec-07-v0.1-portrait.mp4 | portrait 1080x1920, 30 fps, 175.78 s (2:56), -16 LUFS | 9d749190516a0c9bf9018f7787755033c4e1d9958cd1e257351219b8ad2f9976 |
| work/v0.1/rec-07-v0.1.srt | captions, landscape timeline | 16f2c37e9d434fcaf52c87fcf5db32ca98a4794f4e7002eaaf6b6a9a0cb5f22d |
| work/v0.1/rec-07-v0.1-portrait.srt | captions, portrait timeline | 89e7ee3a96cd067d5b569be72d6f82655905db6fa0f31e8f6b27d0176e4421f2 |

## Checks
- Caption sync: both final audio tracks re-transcribed with faster-whisper small.en; the middle word of each of the 25 lines compared with its caption time: 25 of 25 matched in each layout, at most 0.36 s apart (median -0.12 s landscape, -0.08 s portrait).
- Redaction, plain pass (tesseract --psm 11 on every decoded frame): landscape 6580 frames, portrait 5273: 0 hits. Its positive control at the faintest on-screen colour (the source line, #3d5a7d on navy) was NOT found, so the plain pass is not enough on its own.
- Redaction, lifted pass (build/ocr_prep.py: luma x3, invert, 2x upscale; then tesseract; build/ocr_check2.sh) on every decoded frame: landscape 6580, portrait 5273: 0 hits for emails, keys, tokens, account ids and ARNs. Positive control at the faintest colour: found. Reports: work/v0.1/ocr-lifted-*.txt.
- Every image (backgrounds, logo) through the lifted pass: 0 hits. Text files checked for signed links and account paths: none.
- The names on screen are those in the article (Dinis Cruz, PrompTugal, cg-1.chatgpt) and agent names. No vault ids, keys, tokens or private links from the article's team.
