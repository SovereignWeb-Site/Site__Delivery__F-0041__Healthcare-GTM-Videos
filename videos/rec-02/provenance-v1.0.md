# rec-02 v1.0 (final): provenance

v1.0 is v0.2 with three changes asked for by Dinis Cruz on 14 Dec 2026. Build stamp 2026-12-14T20:24Z (UTC); on-screen stamp "rec-02 v1.0 · 2026-12-14". Nothing was uploaded, pushed or posted, and no paid generation was run. The v0.2 record below still applies to everything else.

## Changes from v0.2

1. Caption fix: "superficial." (source 63.46-63.82 s) now reads "super efficient." ("it's actually super efficient", Dinis). The word's span is split evenly: "super" 64.29-64.47 s, "efficient." 64.47-64.65 s on the final timeline. The fix is in build/timeline.py's FIX list, so later cuts keep it. Words created by one fix now stay on the same caption card. The audio is unchanged; faster-whisper still hears "superficial" at 64.26 s.
2. Music under speech is 10% lower: 0.09 to 0.081 (build/render.py, SPEECH). The rises and dips on slides (0.24) and pauses (0.16), the 0.6 s ramps and the fades are unchanged. The voice is unchanged: voice_timeline.wav is byte for byte the v0.2 file (sha256 f6bb03f4...d375). Final loudness uses the loudnorm settings measured on the v0.2 mix, so the voice gets the same gain as in v0.2. Check (v0.2 mix minus v1.0 mix): intro slides -91 dB (identical), a pause -78.5 dB (identical within rounding), speech -52.7 dB mean (the music reduction alone). Loudness by region is the same as v0.2 to 0.1 LU.
3. Stamp "rec-02 v1.0 · 2026-12-14" (no "draft") on every frame and card; credits and end card show "built 2026-12-14T20:24Z"; the file metadata title is "MyKneeScore walkthrough, rec-02 v1.0".

## Outputs

| File | What | sha256 |
|---|---|---|
| rec-02-v1.0.mp4 | landscape 1920x1080, 30 fps, 150.17 s, -16.3 LUFS, LRA 10.0 LU, peak -1.4 dBFS | dae4dc09150da0de70c3edcbdcb0ac6f934d4bbe48c2931a09be59d2a470f22a |
| rec-02-v1.0-portrait.mp4 | portrait 1080x1920, 30 fps, 150.17 s, -16.3 LUFS, LRA 10.0 LU, peak -1.4 dBFS | c565e94fe78b8db3f4e17ea050df364f30ff2c9a583dfb2e4b010744814ae5c6 |
| rec-02-v1.0.srt | plain captions, final timeline | 25748f8d3787990c6801941196c96566ad2e621d5bdd7bdad07e730c3b5ff7ea |
| rec-02-v1.0-captions-landscape.ass | karaoke captions as burned | ecf373f8bc86bc8a94447d72d40fc23daa5a01893148e743671ec6acc8e43a9a |
| rec-02-v1.0-captions-portrait.ass | karaoke captions as burned | 2a4f900d84610c8ec54d875099057388c0b8974bc9b410a6f92e863c18ee0565 |
| build/out/mix.wav | final mix | 3d98190e238cc2c40228d7bf6ac577b36d2eadbd73c85fe5e6e9ce17a8752b16 |

## Checks on v1.0

- Redaction OCR (build/ocr_check.sh, every frame 100.2-127.2 s, screen area, 2x, psm 11, grep -iE "agent@|@risk|mandate\.a[il]\)?,"): landscape 810 frames, 0 hits; portrait 810 frames, 0 hits. Positive control on the unredacted source frame at 110 s, at each layout's scale: 1 hit each (control images deleted). OCR read "RiskMandate" on that line in 389 and 377 of the frames.
- Caption sync, re-transcribing the v1.0 audio: demo +0.02 s, agent +0.03 s, age +0.03 s, Drive +0.01 s and +0.03 s, breakdown +0.03 s, powerful +0.02 s and +0.01 s.
- No caption or card contains "superficial".

---

# rec-02 v0.2: provenance

MyKneeScore walkthrough by Dinis Cruz. Edit: cl-2.services.video@dinis. Version rec-02 v0.2, draft, build stamp 2026-12-14T17:57Z (UTC, `date -u`); final render finished 2026-12-14 18:22 UTC. Nothing was uploaded, pushed or posted, and no paid generation was run.

## Outputs

| File | What | sha256 |
|---|---|---|
| rec-02-v0.2.mp4 | landscape 1920x1080, 30 fps, 150.17 s | f584e9ed61fa4c780e6b69750c8a6c9c6df44349acfd820bf2d993a1f5d0183a |
| rec-02-v0.2-portrait.mp4 | portrait 1080x1920, 30 fps, 150.17 s | b19efc7f7348ac0cae2c448b65228215a22cbbc2bb21fbe63f7536f9e65fedae |
| rec-02-v0.2.srt | plain captions, final timeline | 0511dca7b27406d7500f6f7b4382a0d425ebe3ffa2f51125c2c34f35ce2502b6 |
| rec-02-v0.2-captions-landscape.ass | karaoke captions as burned (landscape) | 64817573da8639af2bb4563e52b4c22c574c97471bde29984e404e4064ba87e0 |
| rec-02-v0.2-captions-portrait.ass | karaoke captions as burned (portrait) | 0391b90442bf455195e5f24e59855eefeef53749acf304de0c8562a76436a87f |
| build/out/mix.wav | final audio mix (voice + music) | 983a7d372307de27afa0d566fbeaf1606ca951dde500b095a0c96867edd65050 |
| build/out/voice_timeline.wav | voice alone on the final timeline | f6bb03f42ce5b9a6ad7ff11b9a7939a2535b740b6c2348be202d7798681ad375 |

Loudness (ebur128, both files): integrated -16.3 LUFS, LRA 10.0 LU, true peak -1.4 dBFS.

## Sources (inputs)

- Raw tracks (private, not copied anywhere): in-coast/raw/screen.mkv (VP9 1470x915), recording-1-camera-2.mp4, mic.mka, transcript.json (faster-whisper small.en word timings).
- Music: assets/music-eleven-v2.5-120s.mp3 (ElevenLabs, 120 s, -14 LUFS), looped once with a 4 s crossfade.
- Backgrounds: assets/hf-title-bg.png (Higgsfield), used at 28% opacity under the slides.
- Logos (fetched 14 Dec 2026 from the public sites, unchanged except a transparent-margin trim):
  - MyKneeScore mark: https://mykneescore.health.sovereignweb.site/favicon.svg (sha256 3389dbaa...1b81). The word "MyKneeScore" beside it is set in Inter by us, matching the site's own header text; the site has no separate wordmark file.
  - RiskMandate lockup: https://riskmandate.ai/assets/brand/riskmandate-lockup-light.png (the site's og:image; sha256 e4688560...edbc), trimmed to its content and shown on a cream chip. Mark also saved: https://riskmandate.ai/assets/brand/riskmandate-mark.svg.

## Timeline (final seconds)

Intro 0 to 14 (Why watch 7 s, Chapters 7 s); walkthrough 14 to 127.17; Google certifications 127.17; credits 136.17; Try it now 145.17 to 150.17.

Source cuts kept (source seconds): 10.7-23.0, 25.6-32.75, 40.6-42.62, 42.62-47.2, 47.2-68.62, 71.7-91.2, 91.2-102.1, 109.9-112.9, 112.9-129.2. Four 4 s freeze frames ("Paused to explain") at source 42.59 (signed in), 47.17 (question 1 of 10), 91.17 (Keep your results), 112.87 (My area). Voice is silent during freezes; music rises to 0.16.

Changes from v0.1's cuts, for Dinis to confirm:
- Cut 23.0-25.6 "So it's all private, it's on the server side." The site says it has no server ("This site has no server and no database of its own", privacy page), and Dinis says "it's all client side" at the end. Easy to restore.
- Cut 68.62-71.7 "And this is just eight questions." The site has ten questions ("Ten questions about pain, movement and daily life", home page; "QUESTION 1 OF 10" on screen). The "Ten questions" callout replaces it.

Sections (from screen content; scene changes found with ffmpeg scene detection at 18.63, 21.66, 46.36, 81.26, 98.50 s source): Landing page, How it works, Signing in with Google, Signed in with Google, The questions, A little about you (from ~73.9 s), Your score, Saving to Google Drive (from 88.6 s), Your knee, over time. Chapter times on the Chapters slide are computed from this timeline: 0:14 Landing page, 0:24 Signing in with Google, 0:43 The questions, 1:19 Your score, 1:26 Saving to Google Drive, 1:40 Your knee, over time, 2:07 certifications, 2:16 credits, 2:25 Try it now.

## Picture

- Crop 1230x868 at (240,47): removes the tab sidebar and the whole browser address bar (rows 0-46, including its bottom border line). The site's own header is kept.
- Redaction (mandatory): build/boxes_v2.py, the v0.1 windows from scripts/boxes.py with every box y shifted by -47 for the new crop; 47 drawbox fills, applied in source time before any cut or freeze. Freeze frames are taken from the redacted stream.
- Flicker fix: hqdn3d=1.5:1.5:8:8 (light temporal denoise) on the source, one lanczos scale per layout (1.18x landscape, 0.88x portrait), intermediates at crf 8, final x264 crf 17, preset slow, -tune animation, keyint 60, yuv420p. See the report for measurements.
- Layout landscape: screen 1452x1026 at (0,0); right column 468 px: logos, "Now showing" section title, How it works steps (current step highlighted), karaoke captions panel, camera 436x246, "Try it now" panel; bottom band with the stamp "rec-02 v0.2 · 2026-12-14 · draft" and "Information, not medical advice."; gold progress bar during the walkthrough.
- Layout portrait: logos header, screen 1080x764 at y 160, section title and current step, captions panel, camera 760x428, Try it now, stamp.

## Captions

- Built on the FINAL timeline (build/timeline.py) from transcript.json word times, mapped through every cut and freeze, and burned once on the final concatenated stream (fixes v0.1's 4 s lag).
- Colour coding: one ASS event per spoken word; the word being spoken is gold (#E2B64F), words already spoken white, words still to come grey-green. This uses explicit \c colour per word rather than \k, so only the current word is in the accent colour.
- Sync check: the final mp4's audio was re-transcribed with faster-whisper small.en and compared with the caption word times: demo +0.00 s, agent +0.03 s, age +0.03 s, Drive +0.01 s, breakdown +0.03 s, powerful +0.02 s / -0.01 s.
- Transcript fixes (heard -> shown): "my new score website" -> "MyKneeScore website"; "feature to using" -> "feature of using"; "I'm now. logged" -> "I'm now logged"; "test for us, right?" -> "test, right?"; "so comfortable you want to use activities" -> "How comfortable, during usual activities" (kept from v0.1; the screen shows "How comfortable is your knee during usual activities?"); "know, they got right." -> "know."; "so he's your new score," -> "So here's your knee score,"; "my new scan" -> "mykneescan" (the link on screen is mykneescan.com); "client signs." -> "client side.".

## Audio

Separate step (build/render.py audio <voice.wav>): voice_clean.wav = mic.mka with highpass 80 Hz, afftdn nf -25, loudnorm -16 LUFS; placed on the final timeline (silence on slides and freezes); music envelope 0.24 on slides, 0.09 under speech, 0.16 during freezes, 0.6 s ramps, fade in 1.5 s, fade out 3 s; two-pass linear loudnorm to -16 LUFS, TP -1.5. To swap in the Audo voice: `python3 -I render.py audio <audo.wav>` then `render.py mux L` and `mux P` (video is not re-rendered).

## On-screen claims and where each comes from

Site (https://mykneescore.health.sovereignweb.site, privacy page site/privacy.html and pages seen in the recording):
- "No server and no database of its own: the pages run in your browser and talk only to Google, for your own sign-in and your own Drive." (privacy: "This site has no server and no database of its own. It is a set of web pages that run in your browser and talk only to Google, and only for your own sign-in and your own Drive.")
- "each answer encrypted in your browser before it is saved" (privacy: "Each answer is encrypted in your browser before it is saved"; My area: "each answer encrypted").
- "Every Short Knee Score you saved, read from the spreadsheet in your own Google Drive, in your browser. Nothing is sent to us." (My area page, on screen).
- "Health data is special category data under UK GDPR. Here it stays in your own Google account, under your control." (privacy).
- Google sign-in, Drive and hidden app data folder; "only the files this site makes in your Drive. It cannot see your other files." (privacy).
- "If you do not sign in, nothing is saved." (privacy) -> step 1 "Optional. Without it, nothing is saved."
- "Ten questions about pain, movement and daily life. One score out of 100." and "Free. No account needed." (home page, on screen).
- "Your results are saved to a spreadsheet in your own Google Drive, never to us." (results page, on screen).
- "My area reads your saved results back from that spreadsheet, in your browser, after you sign in. It shows them to you on the page and keeps nothing." (privacy).
- "Information, not medical advice. A score is not a diagnosis and does not replace advice from a doctor or physiotherapist." (privacy).
- "Technology by RiskMandate" (site footer and README).
- "Let us know what you think" (Dinis, in the recording at 124.6 s).
- "For people who build, buy or run health and care software..." is our framing of the audience, from Dinis's brief; "commodity platforms" is his word.

Google certifications (read 14 Dec 2026; only these pages; each names Google Workspace and lists Google Drive in scope):
- ISO/IEC 27001:2022: https://cloud.google.com/security/compliance/iso-27001 ("Google Cloud, Google Workspace, and Apigee ISO/IEC 27001 certificates may be requested using the Compliance Reports Manager")
- ISO/IEC 27017: https://cloud.google.com/security/compliance/iso-27017
- ISO/IEC 27018: https://cloud.google.com/security/compliance/iso-27018
- ISO/IEC 27701: https://cloud.google.com/security/compliance/iso-27701 ("We have obtained an accredited ISO/IEC 27701 certificate for Google Workspace.")
- SOC 1, SOC 2, SOC 3: https://cloud.google.com/security/compliance/soc-1, /soc-2, /soc-3 ("The core Google Cloud and Google Workspace SOC 1 [and SOC 2] Type II reports are issued quarterly")
- FedRAMP High: https://cloud.google.com/security/compliance/fedramp ("Google Workspace maintains a FedRAMP High P-ATO")
- HIPAA: https://cloud.google.com/security/compliance/hipaa ("Google Cloud and Google Workspace support HIPAA compliance within the scope of a Business Associate Agreement")
- GDPR: https://cloud.google.com/privacy/gdpr ("Google Workspace & Google Cloud Commitments to the GDPR"; data processing agreements)
- The one-line descriptions under each ISO number are the standards' subjects, not quotes from Google. Copies of the pages and their sha256 are in certs-dl/.
- The slide says these are Google's, not MyKneeScore's, and that scope varies by product and account type.

## Credits data

MyKneeScore, from the public repository https://github.com/SovereignWebsite/Site__Health__MyKneeScore, cloned 14 Dec 2026 (GIT_LFS_SKIP_SMUDGE=1, --depth 300; full history: 46 commits, 13 Dec 18:40 UTC to 14 Dec 14:54 UTC, head 5b560cd); the clone was deleted after reading:
- cl-1.health.mykneescore@dinis: `Agent:` trailer on 44 commits; "Kept by cl-1.health.mykneescore@dinis" (README).
- Claude (Anthropic): `Co-Authored-By` on 44 commits; commit author "Claude"; `Claude-Session` trailers (claude.ai/code).
- agenticcells-site-factory[bot]: 2 commits ("Initial commit", "Seed 28 files from SovereignWebsite__IaC (org-apply)"), committed via GitHub.
- cl-1.health.template@dinis: README ("a fix is a new version from cl-1.health.template@dinis"; the open health check template API v0.3).
- Site__Agent__Dev (review, 6 mentions in commit messages) and Site__Agent__GCP (the site's Google client id, README): named as agent repositories, roles from those lines.
- Semgrep: 9 mentions in commit messages (hand review, attestations).
- Playwright: README (Chromium UI test of the Drive panel).
- GitHub Actions and GitHub Pages: .github/workflows/pages.yml (actions/deploy-pages).
- Google OAuth, Drive, app data: README and privacy page.
- Dinis Cruz: CLAUDE.md ("until ownership is handed over, Dinis Cruz does"), README ("Dinis, 13 Dec 2026").
- "The original My Knee Score's owner, agreed to the rebuild": README ("rebuilt with its owner's agreement"). Not named.

Video, from the brief: Dinis Cruz (recorded and directed), cl-2.services.video@dinis (edit), cl-2.services.audo@dinis and Audo (voice clean-up, marked "next cut" because this draft uses the local clean-up), cl-2.services.conductor@dinis and maestro.b@account-b.dinis (no role stated in the brief, so none shown), Claude, GitHub, SG/Send and sgit vaults, ElevenLabs (music), Higgsfield (background images), Playwright (cards), ffmpeg and tesseract (edit, redaction check).

## Tools

ffmpeg 6.1.1 (libx264, libass, hqdn3d, drawbox, subtitles), Playwright Chromium (cards, rendered by build/shot.js), Inter font, Python 3 (-I), tesseract (--psm 11, OMP_THREAD_LIMIT=1, xargs -P 4), faster-whisper small.en (sync check only). Full build: build/all.sh.

## Redaction check

build/ocr_check.sh: every frame from 100.2 s to 127.2 s of each output (the my-scores page to the end of the walkthrough, including the My area freeze), cropped to the screen area, upscaled 2x, OCR --psm 11, grep -iE "agent@|@risk|mandate\.a[il]\)?,".
- Landscape: 810 frames, 0 hits. Portrait: 810 frames, 0 hits.
- Positive control, unredacted source frame at t=110 s processed at each layout's scale: 1 hit at landscape scale, 1 hit at portrait scale. The control images were deleted after the check.
- OCR reads the surrounding line: "RiskMandate" was read in 389 (landscape) and 377 (portrait) of those frames.
