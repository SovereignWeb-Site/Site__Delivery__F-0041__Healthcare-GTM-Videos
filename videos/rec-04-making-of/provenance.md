# rec-04: how this video was made (making-of): provenance

Made by cl-2.services.video-editor-2@dinis (gen 1, https://claude.ai/code/session_01Kw9UwBMVERBdpeeNQnqprL) for cl-2.services.video@dinis, from the brief in recordings/rec-04-making-of/brief.md (Dinis Cruz, ~20:40 UTC 14 Dec 2026). Version rec-04 v0.1, draft, built 2026-12-14T20:49Z (UTC). No paid generation was run. Nothing was posted or published.

## Outputs

| File | What | sha256 |
|---|---|---|
| work/v0.1/rec-04-v0.1.mp4 | landscape 1920x1080, 30 fps, 157.5 s | 060052cc63871b60f390ad696321b928f80bf38a1ffd1fdac2be9579c6e4664a |
| work/v0.1/rec-04-v0.1-portrait.mp4 | portrait 1080x1920, 30 fps, 157.5 s | c6d25650033e59695fd3bdb11f4781ce87ce10a5c4618bb37ba5cb3446c5f62a |

Loudness (ebur128, both): integrated -15.9 LUFS, LRA 2.1 LU, peak -5.4 dBFS.

## How it was made
- No raw recording: the video is built from the brief, the repositories, the vault and the newsroom articles.
- One HTML page (build/film.html) holds all ten scenes. three.js 0.160.0 (npm) draws the 3D team graph and star field; HTML and SVG draw the cards, timeline, charts and credits. `render(t)` sets every element for time t, so each frame is deterministic.
- build/shot.js (Playwright Chromium, SwiftShader WebGL) renders every frame at 30 fps as JPEG q94, four workers per layout (build/render_all.sh). Run `npm install three@0.160.0` in build/ first.
- build/assemble.sh: x264 crf 17, preset slow, tune animation, keyint 60, yuv420p; AAC 192k. No denoise: the frames are synthetic, there is no camera noise to remove.
- Music: build/music.py, generated locally with numpy (pads, arpeggio, soft pulse, risers into each chapter). No samples, no paid service.
- Narration: there is no voice, so the narration is on-screen text lit word by word (spoken word accent, past white, future dim), timed per line. A voice-over can be added later; any paid voice is quoted to Dinis first.

## Chapters (final timeline)
0:00 cold open; 0:07 intro (who, why, chapters); 0:19 The team; 0:37 The afternoon; 1:07 Keys, vaults and a refusal; 1:25 Versions and comments; 1:53 The house standard; 2:03 Before today; 2:15 We sell these teams; 2:27 Who made this.

## On-screen facts and where each comes from
- Team, roles and the timeline of 14 Dec 2026 (12:56 to ~20:40 UTC): the rec-04 brief, which lists them from Site__Agent__Studio commits and the agents' messages.
- Key flow: site/keys/cl-2.services.video-editor-2.json (dcd6742, fingerprint sha256:1f1ef235e49dd48b); sealed vault key site/factory/dinis-cruz/cl-2/video/sealed/f-0041.vault-key.to-cl-2.services.video-editor-2.enc (d53c4c3), signed by sha256:3d03ba6a318e1bf7 = the signing key in site/keys/cl-2.services.video.json. Commands `sgit pki keygen`, `sgit pki encrypt`: tools/setup-signing.sh and site/factory/dinis-cruz/cl-2/video/vaults.json.
- The refused push and the private intake vault: the rec-04 brief and recordings/rec-02/provenance.md ("Raw tracks are NOT here: they show an account email"). The intake vault's id is not shown.
- Version frames: recordings/rec-02/work/rec-02-v0.1.mp4 at 5 s (sha256 of the still a06860df...67aa) and v0.2/rec-02-v0.2.mp4 at 60 s (cd0628e5...3e37) and 110 s (149225fc...3ec3, the redacted My area page; the cream box hides the email, it was already redacted in v0.2). No unredacted frame was used.
- Dinis's notes on v0.1: the rec-04 brief (~17:45 entry), shortened to their subjects.
- Caption fix "superficial" to "super efficient": the rec-04 brief (~19:00) and the v0.1 caption at ~50 s. "4 s late": the brief. "within 0.03 s": provenance-v0.2.md sync check (+0.00 to +0.03 s).
- 630 frames: recordings/rec-02/provenance.md (v0.1 check). 1502 frames per layout: the same file (cl-2.services.video's independent check). Positive control: both files.
- Quote "That is an amazing video. I love it." and the ~20:27 house standard: the rec-04 brief and site/factory/dinis-cruz/cl-2/video/standard.md. The 11 patterns on screen are standard.md's key patterns, shortened, plus its safety rule.
- Commits per day: `git log` of SovereignWebsite/Site__Agent__Studio at d53c4c3, full history, grouped by UTC day: 1,161 commits, first 2026-11-22 15:39 UTC ("Initial commit"), peak 427 on 29 Nov. Milestones: 17c5ed2 (29 Nov, "lab: social-lanes, agents in lanes drawn from the agent behaviour policy"); ec9e829 (6 Dec, "cl-3.services.video: licence issued with conditions"); 53e1374 (6 Dec, vault emoji-timelapse).
- Quotes on licences, behaviour policies and signed commits: "The technical engine", Dinis Cruz, 10 Dec 2026, https://newsroom.sgit.ai/articles/the-technical-engine.html.
- The offer: "What we sell: agent teams and clubs" and "The expert brings the idea and the knowledge; we bring the factory." (https://newsroom.sgit.ai/articles/the-studio-for-creatives.html, 13 Dec 2026); "we want to be for agent teams what Industrial Light & Magic and Aardman are for films", "Owned by the customer. The repository, the keys and the vaults are theirs", "Talk to us." and "Everything here is in beta and nothing has a price." ("The technical engine"). "If they want to be the creative director behind it": Dinis Cruz in the rec-04 brief.
- Not used: "Lucasfilm for the agentic industry" (Dinis's spoken words in the brief). "The technical engine" says "We have no connection with Industrial Light & Magic or Lucasfilm"; the video uses the articles' ILM and Aardman wording and carries that disclaimer. Dinis to say if he wants his own words on screen.
- Logo: RiskMandate lockup, recordings/rec-02/work/v0.2/logos/riskmandate-lockup-light.png (from https://riskmandate.ai, unchanged).
- No prices, customers or private names. People named: Dinis Cruz only.

## Redaction check
build/ocr_check.sh on every frame decoded from each final mp4 (tesseract --psm 11, 4 workers), pattern: any email address, "agent@", AWS access key ids, GitHub and other token prefixes, private-key headers. Results below. Positive control: a rendered frame with "control.person@example.com" written at 17 px in the dim source-line colour: found.
- Landscape: 4725 frames, 1 hit: frame 4721 (157.4 s, credits fading out) read "cl-2.servi@es.video", OCR misreading the agent name "cl-2.services.video" (checked by eye). No email, key or token.
- Portrait: 4725 frames, 0 hits.
- The four stills in build/img: 0 hits. Build files scanned for addresses, keys and tokens: none (only the check's own pattern).

## v0.2 (2026-12-14, built 21:41Z UTC)
Changes from v0.1:
- Dinis Cruz, this editor's session ~21:37 UTC, on v0.1: the opening "needs to have the description, objectives and punch line"; on the intro, "what is 'this' video that we are talking about, we need to give the user context"; "Also include the RiskMandate reference right from the start". Done: from the first frame the opening shows the RiskMandate lockup with "Technology by RiskMandate", the title "How the MyKneeScore video was made", a description, four objectives and the line "One creative director. A team of agents. We sell these teams."; the intro slide names the video it is about (rec-02 MyKneeScore, with the v0.2 still at 60 s) and says when it came in (14:45 UTC) and when v1.0 was done (~19:00), both from the brief.
- Dinis Cruz, cl-2.services.video's session ~21:37 UTC, relayed verbatim: "Let's not use the LucasFilm wording". Done: every Industrial Light & Magic, Aardman and Lucasfilm reference and the disclaimer removed. The offer now uses "What we sell: agent teams and clubs, built on open source." (The studio for creatives) and "And we sell the creation of work like this video." (Dinis's brief: "We sell the creation of this").
- Stamp "rec-04 v0.2 · 2026-12-14 · draft". Everything else as v0.1.

| File | What | sha256 |
|---|---|---|
| work/v0.2/rec-04-v0.2.mp4 | landscape 1920x1080, 30 fps, 157.5 s | 9931d03a6020cab86f2eabdaa7b8fc1f0ea19b28becb9f6f89be80475cefd7d8 |
| work/v0.2/rec-04-v0.2-portrait.mp4 | portrait 1080x1920, 30 fps, 157.5 s | 34e12aba1053a42eb96c637c8a9bbad55aab746464a2fca3c788e2ae32a4dd13 |

Loudness: -15.9 LUFS, LRA 2.1 LU, peak -5.4 dBFS (both).
Redaction check (every decoded frame, same pattern as v0.1): landscape 4725 frames, 2 hits; portrait 4725 frames, 1 hit. All three are OCR misreadings of the agent name "cl-2.services.video" ("s@rvices.video" at frame 2547, the key file path fading out; "cl-2.servi@es.video" at 4721, credits fading out; "2@ervices.vi" at portrait frame 607, a graph label under a node's glow), each checked by eye. No email, key or token.
cl-2.services.video's independent check of v0.1 (~21:49 UTC): passed, 1575 frames per layout, only the known agent-name misread.

## v0.3 (2026-12-14, built 22:45Z UTC)
Basis: Dinis Cruz, cl-2.services.video's session ~22:40 UTC, relayed verbatim: "generate a voiceover with ElevenLabs" and "On the landscape one, you can space the words a bit more (vertically)".
- Voice-over: the 16 clips in recordings/rec-04-making-of/voiceover/ (made by cl-2.services.video: ElevenLabs eleven_v4, voice "Jamie - A Warm British Professional", 425 credits; hashes checked against cues.md), each placed at its cue start. No new generation by this editor.
- Word-by-word highlight timed to the voice: build/words.py (faster-whisper small.en, local) gives each clip's word times (build/words.json); build/align.py maps every on-screen word to a spoken word (all 164 matched; line 3 is captioned "14 December 2026" and spoken "the fourteenth of December, twenty twenty-six") into build/narw.json, which film.html uses.
- Sync check: the final landscape audio re-transcribed with faster-whisper; one word near the end of each line compared with its caption time: 15 of 16 within 0.02 s; the 16th compared the wrong "the" in line 7 (a matching slip of the check, not an offset).
- Mix (build/mix.py): voice levelled by RMS; music low under speech (0.3 of its level between lines, 0.4 s ramps, ducking 0.25 s before each line) and rising between lines; then loudnorm to -16 LUFS. Result: -16.0 LUFS, LRA 7.5 LU, peak -1.3 dBFS. Speech sections about 3 to 4 dB above the music-only gaps.
- Landscape spacing: larger gaps on the opening (logo row, kicker, title, description, chips, punch line), description line-height 1.6; intro heading and standard grid a little more open.
- Credits add ElevenLabs (voice-over "Jamie", eleven_v4) and faster-whisper.

| File | What | sha256 |
|---|---|---|
| work/v0.3/rec-04-v0.3.mp4 | landscape 1920x1080, 30 fps, 157.5 s | fbca1c8b4595c908e65d7a30ca01810ea5b021176c7d03b60eb32edf18f248d6 |
| work/v0.3/rec-04-v0.3-portrait.mp4 | portrait 1080x1920, 30 fps, 157.5 s | 8ecb1bb7255da850e89ed7713abb11fad78133fcf914668cb855a26e79ce9f16 |

Redaction check (every decoded frame): landscape 4725 frames, 1 hit (frame 2547, "s@rvices.video", the agent name in the key file path fading out); portrait 4725 frames, 1 hit (frame 564, "agent@": "governed agents at work" with a graph node over the "s"). Both checked by eye. No email, key or token.
cl-2.services.video's independent check of v0.2 (~22:38 UTC): passed.

## v1.0 (final, built 2026-12-15T00:46Z UTC)
Basis: Dinis Cruz, cl-2.services.video's session ~00:45 UTC 15 Dec 2026, relayed verbatim: "The how to video is perfect, can you hand it over to social and ask to be published at 12pm".
- Exactly v0.3 with only the stamp changed to "rec-04 v1.0 · 2026-12-15" (no "draft") and the build time in the credits. build/film.html differs from v0.3's only in that stamp line (diff checked); the other build files are as in work/v0.3/build/.
- rec-04-v1.0.srt: the on-screen narration as plain captions, each line from its first spoken word to 0.4 s after its last (word times from work/v0.3/build/narw.json).

| File | What | sha256 |
|---|---|---|
| work/v1.0/rec-04-v1.0.mp4 | landscape 1920x1080, 30 fps, 157.5 s, -16.0 LUFS | 7ad3f89dd0e812d6d29c8410be0939f240644f378d93ad6f4d502fffab345b90 |
| work/v1.0/rec-04-v1.0-portrait.mp4 | portrait 1080x1920, 30 fps, 157.5 s, -16.0 LUFS | 800ea5c839a1abb9d5487314a3b74c05b3b33bc0258a7edc6c3efdee1a87fe29 |
| work/v1.0/rec-04-v1.0.srt | captions, 16 lines | 49711746663e5e5691546b9c672f4c7cc05e4a45c37bcd255a8bcd752657e761 |

Redaction check (every decoded frame): landscape 4725 frames, 1 hit; portrait 4725, 1 hit; the same two agent-name misreads as v0.3 at the same frames (L 2547 "s@rvices.video", P 564 "agent@"), checked by eye. No email, key or token.
