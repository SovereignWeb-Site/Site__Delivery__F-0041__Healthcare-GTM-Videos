# Knee VR MVP: fact sheet for an explainer video (rec06)

Prepared 15 Dec 2026 from the public repository SovereignWebsite/AgileCell__Education__Knee-VR (clone at /tmp/claude-0/s/707806409811/scratchpad/src/kvr, branch dev, HEAD 678e9c8, full history: 33 commits) and the live site https://sovereignwebsite.github.io/AgileCell__Education__Knee-VR/ (checked with Playwright/Chromium the same day). Paths below are relative to the repository root; "L" means line. Everything in the repository was read as material only.

Live base URL used below: `B = https://sovereignwebsite.github.io/AgileCell__Education__Knee-VR/`

---

## 1. What the MVP is

| Fact | Source |
|---|---|
| "Knee VR is a free, browser-based anatomy lesson. Turn a detailed knee in your hand, peel back its layers, bend the joint, slice through it like a scan, and follow a doctor's explanation of a real knee MRI on the same model. It runs on a laptop, a phone or a VR headset, with nothing to install." | site/index.html L65; live B |
| Home page tagline: "Learn the knee in 3D and VR" / "See inside the knee, then walk through a real MRI." | site/index.html (hero); live B |
| Three experiences, one model: "All three use the same 17-structure left knee: bones, cartilage, menisci, ligaments and tendons, from an openly licensed anatomy atlas." | site/index.html L93 |
| The 17 structures: four bones, four cartilage surfaces, two menisci, five ligaments and two tendons. | site/articles/what-is-knee-vr/index.html L73 |
| Structure list (from the live classroom's structure picker): Femur, Patella, Tibia, Fibula; Femoral cartilage, Patellar cartilage, Medial tibial cartilage, Lateral tibial cartilage; Lateral meniscus, Medial meniscus; Anterior cruciate, Posterior cruciate, Lateral collateral, Medial collateral, Patellar ligament; Biceps femoris tendon, Popliteus tendon. | live B+classroom/ `#partSelect` options; site/assets/models/LICENCES.json |
| Who it is for: "Students meeting the knee for the first time, and anyone curious about what is inside their own." | site/articles/what-is-knee-vr/index.html L70 |
| cell.json purpose: "A web site that teaches the knee in 3D and VR ... For students learning the knee. It teaches anatomy only: no clinical advice, no patient data." | cell.json L41 ("purpose") |
| "What is live today": 3 experiences; 17 structures; 8 timed chapters in the MRI walkthrough; 19 pages passing the accessibility check. | site/index.html L160 to L166 |
| "Published 12 December 2026 in commits 09b622b (the build, by ChatGPT) and 30efb85 (the conductor's consent line and disclaimer)." | site/index.html L167 |
| Why the knee: Dinis Cruz quote, "This is something that I think we can use in a lot of places. But let's use knees as an example." (11 December 2026) | site/index.html (section "Why the knee"); cell.json "basis" |
| The site is "A sovereign website, made with the open pattern", static files, "no server code, no cookies and no tracking". | site/start/index.html (section 4); site/policy/index.html |

### Partner and people named

| Name | Status | Source |
|---|---|---|
| Dinis Cruz | Publicly named on the site as the person who started it and decides; the MRI is his own right knee, published with his consent and quoted. Safe to name. | site/index.html L131; site/classroom/replay.html L48; site/making/index.html |
| riskmandate-indy | The partner, published only as an account id ("The partner account, riskmandate-indy, runs twins of the cell's roles"). The partner's personal name is deliberately withheld: "personal consent to be named still open". Use only the account id; never guess a person behind it. | site/making/index.html L152; docs/partner-kit.md L3, L5; cell.json "partner" |
| "RiskMandate" (organisation link to riskmandate.ai) | Appears in the site-wide family menu of every page. It is an organisation link, not a person. | site/index.html L41 and every page's header menu |
| The doctor who read the MRI | Deliberately not named anywhere ("The doctor is not named"). Do not name, show or voice. | site/index.html L133; site/classroom/replay.html L48; docs/video/brief.md L49 |
| Jen Richolt, Marianna Jakab and Ron Kikinis (Surgical Planning Laboratory) | Published academic authors of the SPL Knee Atlas, credited in the model licence file served on the site. Safe as a credit line. | site/assets/models/LICENCES.json L5; site/assets/models/SPL-LICENCE.txt |
| Bryce Beattie | Credited as trainer of the public-domain Piper voice used for the narrated lesson's MP3s; published credit in a served file. Safe as a credit, not needed on screen. | site/classroom/narration/CREDITS.txt L10 to L12 |
| "Mara" | Appears once inside a transcribed spoken quote in docs/video/brief.md L133 ("the V4 the Mara will"). Uncertain: very likely a speech-to-text error for "MRI", not a person. Not on the public site. Do not use. | docs/video/brief.md L133 |

No private person's name other than the above was found in site/ or docs/.

---

## 2. What a visitor can do (routes)

| Route | URL | What it shows / does | Source |
|---|---|---|---|
| Home | B | Hero, four buttons (Enter the classroom, Follow the MRI walkthrough, Open the 3D explorer, Hear the narrated lesson), "Three ways in", "A real scan, explained", "Built by agents, on more than one platform" (Ask, Build, Review, Publish), "What is live today", disclaimer, credits. | site/index.html; live |
| Anatomy classroom (WebGL, WebXR) | B+classroom/ | A furnished "ANATOMY LAB" teaching room with the knee floating over a display table and two wall boards (Anterior view, Tibial plateau). Drag knee to rotate, drag room to orbit, scroll or pinch to zoom; viewpoint menu (Room view, Room left, Room right, Front, Lateral, Posterior); Intact / Exploded; Flexion slider 0 to 90 degrees with Play; Layers panel (Bones, Cartilage, Menisci, Ligaments, Tendons, structure picker, Restore layers); click a structure for a card; "Show MRI findings" overlay (three red numbered marks plus side panel); "Start narrated lesson"; Help (?) dialog; VR setup dialog. Keyboard: arrows rotate, Shift+left/right orbit, +/- zoom, Home reset. | site/classroom/index.html L62 to L176; site/articles/classroom-tour/index.html; live screenshots |
| VR in the classroom | B+classroom/ on a WebXR headset browser | "open the classroom in a WebXR headset browser and choose Enter VR. In VR, point a controller at the knee and press the trigger to name a structure, hold the grip and turn to rotate it, and use the panel in the room for flexion, Intact and Exploded, the five tissue groups, Reset knee and Exit VR." Code requests an `immersive-vr` session. Not testable on a desktop capture: only the VR setup dialog can be filmed. Next steps page says real-headset testing by QA is still to do. | site/articles/classroom-tour/index.html L85; site/classroom/headset.js L220, L257; site/next/index.html |
| 3D explorer (WebGL) | B+explore/ | "The workbench": dark background, knee with name labels (Patella, Femur, Patellar ligament, Lateral meniscus, Tibia, Fibula visible by default), Anatomy layers panel with eye toggles per group and per part (show, hide, isolate), Labels switch, Exploded view switch, view menu (Oblique, Front, Lateral, Back, Medial, Top, Bottom), zoom/reset/full screen, Flexion slider with Play. Three modes in the top bar: Explore, Guided tour (four steps ending in a self-check), Slice view (cutting plane Axial / Sagittal / Coronal, greyscale cut panel, "Slice position" slider in mm with Play to sweep). | site/explore/index.html L39 to L112; site/articles/explorer-tour/index.html; live |
| MRI walkthrough | B+classroom/replay.html | Eight timed chapters over 1:46 following a doctor reading Dinis Cruz's right-knee MRI: 0:00 Find the kneecap; 0:09 Patellar oedema and cartilage fissure; 0:21 The groove on the femur; 0:36 Medial femoral condyle; 0:45 Medial meniscus and ACL; 0:52 Why he called them kissing lesions; 1:06 Lateral meniscus and cruciate ligaments; 1:22 Review from the front. Play advances text and 3D together; chapter list jumps; "3D model" / "Model section" toggle with section depth slider; landmark labels (for example "Patellar ridge", "Medial trochlea"); in chapter 6 an "Illustrative flexion" slider appears. | site/classroom/replay.html; site/articles/mri-walkthrough-tour/index.html; live `#chapterList` |
| Narrated lesson | B+classroom/guide.html | "A real knee MRI, explained": eight chapters (Find the kneecap; Two findings behind the kneecap; The groove facing the kneecap; The inner end of the thighbone; What "kissing lesions" means; Both menisci looked fine; The two crossing ligaments; Put the three areas together), red highlights toggle (on by default), play / previous / next, voice toggle, plain-English glossary. Badge reads "Awaiting clinician review". Voice uses the browser's voice, with bundled Piper MP3s as fallback. | site/classroom/guide.html L51, L58 to L126; live `#guideChapters`; handover/xr-dev/2026-12-12__knee-explorer.md L33 |
| Guided tour (articles) | B+articles/ | Six articles with screenshots: What is Knee VR? (4 min); Tour: the anatomy classroom (5); Tour: the 3D explorer (4); Tour: the MRI walkthrough (5); How a real MRI became a lesson (4); Built by a team of AI agents (4). | site/articles/index.html |
| How it was made | B+making/ | "One person, a team of agents, two AI platforms." Delivery workflow (Ask, Set up, Build, Hand over, Review, Commit, Deploy, Review again), what the review checked, roles table, rules, partner, timeline. | site/making/index.html L63 onwards |
| Next steps | B+next/ | Medical-education review (waits on Dinis); real MRI video (to plan); bring in the partner (waits on Dinis); an explainer video (being briefed); cl-8 reviewers; then learning path, guided procedure, VR headset testing, own address (proposed knee-vr.education.cells.sovereignweb.site), reuse the pattern. | site/next/index.html L88 and around |
| Videos | B+video/ | "Explainer videos of Knee VR are in production; each approved version will be published here." "No version approved yet." | site/video/index.html L95 |
| Board | B+board/ | Stale placeholder ("Write the brief in cell.json and the backlog"; "Doing: Nothing yet"). Not worth filming. | site/board/index.html |
| Governance | B+policy/ | How changes are made and checked (dev only, signed commits, no secrets, valid HTML, accessibility). | site/policy/index.html |
| Use with your AI | B+agents/ and B+llms.txt | Prompts for pointing an AI assistant at llms.txt as a visitor or owner. | site/agents/index.html; site/llms.txt |
| Start here (owner) | B+start/ | How the owner takes the site over (GitHub invitations, edit on dev). | site/start/index.html |
| How this site was made (factory) | B+admin/ | Links to the IaC request, data/agents.json (empty list), commits and workflow runs. | site/admin/index.html |

### Disclaimers, verbatim

- Home: "For learning anatomy only; not medical advice. Knee VR teaches where structures are and how they relate. It does not diagnose, it holds no patient data, and the walkthrough is a teaching example published with the consent of the person whose knee it is. For anything about your own knee, talk to a clinician." (site/index.html L179)
- Home, MRI section: "The doctor is not named. The atlas is a representative left knee, so the markers show where to look, not the findings themselves." (site/index.html L133)
- Every page footer: "For learning anatomy only; not medical advice." (for example site/classroom/index.html footer; live footers)
- Article 1: "For learning anatomy only; not medical advice. Knee VR shows where structures are and how they relate. It does not diagnose anything. For your own knee, talk to a clinician." (site/articles/what-is-knee-vr/index.html L71)
- Classroom findings panel: "Red marks show where the doctor saw changes on the right-knee MRI. Their locations on this left knee model are approximate." (site/classroom/index.html L147)
- Classroom credits: "Model adapted from the SPL Knee Atlas. Motion and separation are illustrative." (site/classroom/index.html L171)
- Classroom tour: "The bend is an illustration of a single hinge, not a full model of how a real knee moves." (site/articles/classroom-tour/index.html L82)
- Explorer slice view: "Generated from the 3D surfaces. This is a simulated slice, not a medical scan." (site/explore/index.html L82)
- MRI walkthrough: "For learning anatomy only; not medical advice. The walkthrough paraphrases the doctor, and the atlas sections illustrate anatomy. Consult the written MRI report for the clinical record." (site/classroom/replay.html L105)
- MRI walkthrough consent: "The scan is Dinis Cruz's own right knee, shared by him as a teaching example: "that came from my own MRI" (Dinis Cruz, 12 December 2026). The doctor is not named." (site/classroom/replay.html L48)
- MRI tour article: "The 3D knee is a representative left knee from an atlas, not the scanned knee, so the markers show where to look rather than the findings themselves. The walkthrough paraphrases the doctor, who is not named. For learning anatomy only; not medical advice." (site/articles/mri-walkthrough-tour/index.html L89)
- Narrated lesson: "These are the findings from Dinis Cruz's own right-knee MRI, published with his consent as a teaching example ("the analysis of my knee which we can publish", 12 December 2026). The doctor is not named. For learning anatomy only; not medical advice." (site/classroom/guide.html L48) and footer "For learning anatomy only. The clinician's written report is the clinical record." (L125)
- Credits line on every page: "The 3D knee is a modified extract of the SPL Knee Atlas (Surgical Planning Laboratory), used under its licence: attribution and licence. Three.js (MIT) and Inter (SIL OFL) are bundled with their licences." (site/index.html footer and every content page)

Note: the scan images and the consultation recording are not on the site ("The recording, the scan images and any patient details stayed out of the site", site/index.html, "A real scan, explained" section). There is nothing from the real scan to film.

---

## 3. How it was built

### Stack (from the repository)
- Static site in site/, served by GitHub Pages from the dev branch; no server code, cookies or tracking. (site/llms.txt; site/start/index.html; .github/workflows/pages.yml)
- three.js r180 vendored (site/explore/vendor/three-0.180.0.js, MIT) and WebXR (`navigator.xr`, `immersive-vr`) for VR. (commit 09b622b body; site/classroom/headset.js L220, L257; site/explore/xr.js L8)
- Inter font, SIL OFL (site/explore/vendor/inter.woff2).
- 3D model: site/assets/models/knee.glb (1.77 MB), "Left knee, modified surface extract of the SPL Knee Atlas (September 2016)", licence "3D Slicer Contribution and Software License Agreement v1.0, Part B"; changes: largest components kept, geometry filtered and decimated, reoriented, millimetres to metres, ambient occlusion baked into vertex colours, one named glTF mesh per structure. (site/assets/models/LICENCES.json L3 to L13)
- Narrated lesson audio: Piper 1.9.1 (GPL-3.0-or-later) with the public-domain en_US-ljspeech-medium voice, MP3 via FFmpeg. (site/classroom/narration/CREDITS.txt)
- Pipeline: GitHub Actions "Pages" workflow checks who signed each commit against published agent keys, the 2 MB file limit, builds, versions (tag per publish), checks links, HTML validity and accessibility (axe), then publishes. (.github/workflows/pages.yml L1 to L50; .github/ci/*.mjs; docs/workflows.md L10, L12)
- Browser tests with Playwright: tests/knee.cjs, classroom.cjs, replay.cjs, guide.cjs, site.cjs, apps-qa.cjs, article-shots.cjs.
- Repository size at HEAD: 167 tracked files, 112 of them under site/.

### Dates and counts (git, UTC)
- First commit: cd7a7ba "Initial commit", 2026-12-11 11:31:37Z, by agenticcells-site-factory[bot].
- Latest commit: 678e9c8, 2026-12-12 12:14:23Z, cl-8.knee-vr.qa ("L5 confirmed fixed at f1ed62e").
- Span: about 24 h 43 min. Total commits on dev: 33.
- The idea was spoken at about 11:23Z on 11 Dec (chronicle.md L16 to L17; site/making/index.html timeline), before the repository existed.
- Uncertain/discrepancy: the site timeline says infra created the repository "about 11:58" on 11 Dec (site/making/index.html), but git shows the repository's first commit at 11:31:37Z and the conductor's first commit (publishing its key) at 11:58:36Z. Prefer "11 December" without a minute for the repository, or say "first commit 11:31 UTC".
- Uncertain/discrepancy: now.md L7 cites the narrated-lesson commit as ee25a44; in the history it is f991676 (12 Dec 11:53:22Z). Use f991676 if a hash is needed.

### Releases (versions)
Each publish by the Pages workflow is tagged; the live footer shows "v0.1.24 · 678e9c8 · 2026-12-12". Tags (git, lightweight, tagger date = commit date):

| Tag | Date (UTC) | Commit | What |
|---|---|---|---|
| v0.1.0 | 11 Dec 11:31 | 7033163 | Seed 37 files from SovereignWebsite__IaC |
| v0.1.1 | 11 Dec 11:59 | 4c9d9f3 | Conductor moves the cell drafts in |
| v0.1.2 | 11 Dec 14:42 | 74d20e9 | Role split proposal |
| v0.1.3 | 11 Dec 14:43 | 9d43fbe | Maestro on the riskmandate-indy account |
| v0.1.4 | 11 Dec 14:44 | a39c44d | Where the partner maestro's start prompt is |
| v0.1.5 | 12 Dec 02:29 | b01be8c | Role split agreed by Dinis |
| v0.1.6 | 12 Dec 02:29 | 9764ae2 | Start prompt for the ChatGPT anatomy-modeller |
| v0.1.7 | 12 Dec 02:32 | 5204033 | Seed 2 files from IaC |
| v0.1.8 | 12 Dec 11:09 | 30efb85 | Classroom, explorer, MRI walkthrough live (09b622b) plus consent line |
| v0.1.9 | 12 Dec 11:18 | 6f9eadd | Knee VR as a proper website; workflows, next steps |
| v0.1.10 | 12 Dec 11:25 | 41cd575 | Guided tour, six articles with screenshots |
| v0.1.11 | 12 Dec 11:25 | 995dfcf | Next steps lists the explainer video |
| v0.1.12 | 12 Dec 11:33 | 1f9ac5c | Narration quote in the video brief |
| v0.1.13 | 12 Dec 11:34 | 9c5fa22 | End card and post descriptions drafted |
| v0.1.14 | 12 Dec 11:37 | cb4ef62 | Video services job started on Dinis's yes |
| v0.1.15 | 12 Dec 11:38 | 9b0586a | Start prompt for QA |
| v0.1.16 | 12 Dec 11:39 | f81bbc9 | Dinis's answers on the videos; QA started |
| v0.1.17 | 12 Dec 11:41 | 34ad379 | cell.json members: conductor and QA |
| v0.1.18 | 12 Dec 11:46 | a3e3517 | Brief timeline corrected |
| v0.1.19 | 12 Dec 11:53 | d392e27 | QA review of the live site; two site-wide tests |
| v0.1.20 | 12 Dec 11:55 | 06f04bf | Narrated lesson (f991676) live, says whose knee |
| v0.1.21 | 12 Dec 11:58 | 44927a8 | QA findings L1, L2, L4 fixed |
| v0.1.22 | 12 Dec 12:09 | f46c795 | QA re-check; article screenshot script |
| v0.1.23 | 12 Dec 12:12 | f1ed62e | Article screenshots remade (QA L5) |
| v0.1.24 | 12 Dec 12:14 | 678e9c8 | QA confirms L5 fixed (current live version) |

GitHub Releases (the video releases described in RELEASES.md): none approved per site/video/index.html L95 ("No version approved yet"). Not verified against the GitHub API: the releases endpoint returned 403 from this sandbox. Treat "no releases yet" as per the site, unverified.

---

## 4. The team (credits)

### Commits by Agent trailer (git log, all 33 commits)
| Agent trailer | Commits | Notes |
|---|---|---|
| cl-8.knee-vr.conductor@dinis | 26 | includes the 2 ChatGPT-authored patches it reviewed and committed under its key |
| cl-8.knee-vr.qa@dinis | 4 | |
| (no trailer) | 3 | agenticcells-site-factory[bot]: initial commit and two IaC seeds |

### Commits by git author
| Author | Commits |
|---|---|
| Claude | 30 |
| agenticcells-site-factory[bot] | 3 |

### Table for a credits graph (who built what, by commit and by lines added)
| Contributor | Platform | Role | Commits | Lines added (git shortstat, text only) | Source |
|---|---|---|---|---|---|
| ChatGPT agent on Dinis Cruz's ChatGPT account | ChatGPT | builder: classroom, 3D explorer, MRI walkthrough, narrated lesson, tests | 2 (09b622b, f991676; committed by the conductor) | 10,265 | commit bodies of 09b622b and f991676; site/making/index.html |
| cl-8.knee-vr.conductor@dinis (gen 1) | Claude (Claude Code, cl-8 account) | conductor: plan, rules, review, sign, publish, website pages, articles, video brief | 24 own | 2,424 | git trailers; cell.json members |
| cl-8.knee-vr.qa@dinis (gen 1) | Claude (Claude Code, cl-8 account) | QA: live-site review, tests, re-checks | 4 | 637 | git trailers; reviews/qa/ |
| agenticcells-site-factory[bot] (SovereignWebsite__IaC) | GitHub App | infra: repository and website scaffold | 3 | 2,106 | git author |
| Dinis Cruz | human | asked for it, decided, gave consent; no commits of his own | 0 | 0 | site/index.html; site/making/index.html |

Other agents named in the repository but with no commits here (mention only as "the wider cell" if at all): cl-8.maestro (started the conductor), cl-8.services.conductor and cl-8.services.visualisation (video studio), cl-8.elevenlabs (narration quote), cl-8.crm.outreach (declined), a planned riskmandate-indy maestro. Planned roles not yet started: XR developer and learning design on riskmandate-indy, anatomy modeller on ChatGPT, medical-education reviewer and security on cl-8. (cell.json roles; now.md; docs/video/brief.md L121 to L130; site/making/index.html roles table)

Platforms: Claude (Claude Code sessions on the cl-8 account), ChatGPT (Dinis's account), partner account riskmandate-indy (Claude; not yet active), GitHub (Actions, Pages), SovereignWebsite__IaC. (cell.json "platforms")

Humans: only Dinis Cruz is named publicly. No other human appears in trailers.

### Timeline for the "built in about a day" story (site's own version, site/making/index.html)
- 11 Dec 11:23 UTC: Dinis asks for a cell to teach the knee in 3D and VR, with a partner, on Claude and ChatGPT.
- 11 Dec 11:24: the conductor starts and drafts the cell.
- 11 Dec about 11:58 (see discrepancy above): infra creates the repository and website.
- 11 Dec 14:42 to 14:44: Dinis confirms lane, partner access, partner maestro.
- 12 Dec 02:28: role split agreed; 3D modeller on Dinis's ChatGPT account.
- 12 Dec 04:07: Dinis uploads the ChatGPT patch.
- 12 Dec 11:09: reviewed, signed, published (09b622b, 30efb85).
- Git adds: 11:18 proper website; 11:25 guided tour; 11:53 narrated lesson; 11:53 to 12:14 QA review and fixes. (git log)
- ChatGPT's own times are not in the repository ("to come from the ChatGPT agent's debrief ... do not invent its times", docs/video/brief.md L101).

---

## 5. Suggested shot list (2:30 to 3:00; landscape 1920x1080 and portrait 1080x1920)

Capture notes, tested live on 15 Dec 2026 with headless Chromium:
- Every page returns 200 and the WebGL scenes were drawn within about 4 s of `load` (headless used the software fallback). Allow `waitForTimeout(4000)` after `goto`, or wait for the loading text (`#loading` in the classroom, `#status` "Loading knee model…" in the explorer, "Opening the knee atlas…" in the walkthrough and lesson) to clear; cut the first 4 s of each clip.
- Layout defect to cut or hide: the version strip `nav.sws-top` ("v0.1.24: what changed ★ GitHub") is injected at body level and lands in odd places: on the classroom it pushes the scene right and leaves an empty dark column about 247 px wide down the left side (both orientations); on the walkthrough it sits as an underlined line above the header; with the findings panel open it drops to the bottom-left. Either crop it out or, as a capture-only cosmetic, inject `.sws-top{display:none!important}` with `page.addStyleTag` (say so in the credits notes if you do; it changes nothing on the live site).
- 8 console 404s per run (a missing resource, not identified); not visible on screen.
- Portrait: the classroom at 1080x1920 shows the knee large and the controls at the bottom, but the wall boards are cut and the left 247 px column is empty (crop or hide `.sws-top`). The explorer and walkthrough reflow cleanly.
- Mouse drag on a canvas rotates the knee: `page.mouse.move/down/move(steps:40)/up` on `#roomCanvas` (classroom), `#model` (explorer), `#replayModel` (walkthrough). Keyboard alternative: focus the canvas and hold ArrowLeft/ArrowRight.

| # | Time | URL | Action (selectors) | Narrative point |
|---|---|---|---|---|
| 1 | 0:00 to 0:08 | B+explore/ | Wait 4 s; slow drag on `#model` left to right (or ArrowRight held). Labels on. | Open on the knee rotating (the brief's hook). |
| 2 | 0:08 to 0:20 | B | Slow scroll from hero to "One knee, three experiences" and "What is live today". | What it is: free, browser, laptop, phone or headset. |
| 3 | 0:20 to 0:35 | B+classroom/ | Wait 4 s; drag on `#roomCanvas`; `selectOption('#roomView','posterior')` then back to `room`. | Classroom: a teaching room; walk around the table. |
| 4 | 0:35 to 0:47 | same | `click('#layersButton')`; `selectOption('#partSelect','medial')` shows the Medial meniscus card; untick `input[data-layer="bones"]` then `click('#restoreLayers')`. | Name any structure; peel back layers. |
| 5 | 0:47 to 0:58 | same | `click('#exploded')`, hold 2 s, `click('#intact')`; set flexion: `click('#play')` or `fill('#flexion','70')` + `dispatchEvent('#flexion','input')`. | Take it apart; bend it (illustrative hinge). |
| 6 | 0:58 to 1:05 | same | `click('#vr')` opens `#vrDialog`; close with `#closeVR`. | VR: Enter VR on a WebXR headset (dialog only; no headset footage exists). |
| 7 | 1:05 to 1:15 | B+explore/ | `click('#spread')` (Exploded view switch), then off; open view menu `#view` and pick Back. | Explorer: the workbench. |
| 8 | 1:15 to 1:22 | same | `click('[data-mode=tour]')`, then `#next` once or twice. | Four-step guided tour with self-check. |
| 9 | 1:22 to 1:35 | same | `click('[data-mode=slice]')`; `click('#play')` to sweep "Slice position"; `selectOption('#plane','0')` / `'2'` to change plane (option values are 1, 0, 2; label which is which before recording). | Slice view: three planes, "a simulated slice, not a medical scan". |
| 10 | 1:35 to 1:50 | B+classroom/replay.html | Wait 4 s; show the consent line, then `click('#playReplay')` for about 10 s. | A doctor's explanation of a real MRI, eight chapters. |
| 11 | 1:50 to 2:02 | same | Click the 2nd and then 6th button in `#chapterList`; `click('#showSection')` then `#showModel`; in chapter 6 drag `#replayBend`. | Each chapter turns the knee, cuts a section, marks where to look; "kissing lesions". |
| 12 | 2:02 to 2:12 | B+classroom/ | `check('#classFindings')`: three red numbered marks and the side panel. Or B+classroom/guide.html with `#guidePlay` (mute or replace audio; it is Piper/browser speech). | Findings in red, narrated lesson; approximate locations. |
| 13 | 2:12 to 2:22 | B+articles/ | Slow scroll through six article cards. | Six-article guided tour with screenshots. |
| 14 | 2:22 to 2:35 | B+making/ | Scroll to the delivery workflow and the Timeline. | One person, a team of agents, two AI platforms, about a day. |
| 15 | 2:35 to 2:45 | B (footer) or a credits card | Disclaimer and SPL Knee Atlas credit. | "For learning anatomy only; not medical advice." Credits. |

Credits card text (all sourced): "3D knee: modified extract of the SPL Knee Atlas (Surgical Planning Laboratory), used under its licence" (site footer); three.js (MIT), Inter (SIL OFL); built by an agent on ChatGPT, reviewed, signed and published by the cell's conductor on Claude (site/making/index.html); QA by cl-8.knee-vr.qa on Claude (git).

Static fallbacks already in the repository (1280x800, two phone shots), for B-roll if a live capture fails: site/assets/tour/*.jpg (20 files), site/assets/shots/*.jpg, share card site/assets/share/card-1200x630.jpg.

---

## 6. Risky to show on screen

| Item | Where | Advice |
|---|---|---|
| A contact email address for the end card | docs/video/brief.md L54, L113; docs/video/posts.md L12, L23, L30, L36, L53. Not on the public site. | Do not show or read it out unless the owner explicitly confirms it for this video. Not repeated here. |
| Email-shaped agent identifiers (maintainer and keeper ids ending in "@SovereignWebsite.dinis") | cell.json L9 ("maintainer"); site/policy/abp.json L7; tools/setup-signing.sh L4, L9, L12 | They are agent names, not mailboxes, but look like emails on screen. Avoid filming these files. |
| Claude session URLs (claude.ai/code/session_...) | cell.json members; site/keys/*.json; every commit's Claude-Session trailer; now.md | Do not show commit bodies, `git log` with trailers, cell.json or key files on screen. |
| Public signing keys and fingerprints | site/keys/cl-8.knee-vr.conductor.json, cl-8.knee-vr.qa.json | Public halves only (no private key in the repo), but no reason to show. |
| Partner identity | Account id riskmandate-indy is public (site/making/index.html); the person's name is withheld pending consent (docs/partner-kit.md L3, L5) | Use only "riskmandate-indy" or "a partner"; never a personal name. |
| The doctor | Deliberately unnamed everywhere | Never name, show or voice. |
| Dinis Cruz's health information | Walkthrough, narrated lesson and findings overlay describe his real findings (marrow oedema, cartilage fissure, trochlear stress). Published with consent (site/classroom/replay.html L48; guide.html L48). | Fine to show as published, always with the consent line and "not medical advice" in frame; do not add interpretation beyond the site's words. |
| Account, budget and cost details | docs/video/brief.md L43, L130, L133 (credits, USD ranges, account tier and usage percentage) | Internal; keep off screen. |
| Bot email (noreply GitHub address) and the "Claude" author email | git log | Do not show raw git log. |
| Stale board page | B+board/ | Shows "Nothing yet"; skip it, it contradicts the rest of the site. |
| Version strip overlapping layout | `nav.sws-top` on classroom and walkthrough | Crop or hide (see section 5). |
