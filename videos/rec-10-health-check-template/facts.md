# rec10 facts: Health check template ("Digital Me")

Site: https://health-check.template.sovereignweb.site/
Read signed out, fresh Playwright contexts, 15 Dec 2026 between 18:52 and 18:56 UTC.
Repo: https://github.com/SovereignWebsite/Site__Template__Health-Check (cloned to /tmp/claude-0/s/707806409811/scratchpad/src/hc, HEAD 181f636, 2026-12-15 17:36:20 UTC). Repo code was read, never run.

Live reads: "LIVE <url>". Repo reads: "REPO <path>:<line>". UNCERTAIN marks anything not confirmed.

## 0. STOP NOTICE (hard safety rule triggered)

On the Synthetic data visit page (https://health-check.template.sovereignweb.site/visit/?example=sam, which redirects to /example-digital-me/?example=sam), the header session panel shows "Example visit", the sample name "Sam" and an **email-shaped placeholder** (a fictional address on the reserved example.org domain; not reproduced here).
- DOM: `header.mast > div#session > div.profile > div.who > p.email > span` (two spans: local part and "@domain"), at about x=1125, y=90 at 1920x1080, appears roughly 3 to 4 s after load (rendered by JS).
- Source: REPO site/api/latest/rehearsal.mjs:10 defines the synthetic owner (sub 'synthetic-demo', name 'Test Person', a placeholder email on example.org); REPO site/js/visit.mjs:506-534 renders `#session` as "Signed in" (live), "Example visit" (example) or "Offline rehearsal", then name and email spans. REPO site/api/latest/rehearsal.mjs:8 also defines a fictional doctor recipient address on example.org, likely shown in the Sharing step (UNCERTAIN, not seen live).
- It is fictional, but the rule says to stop on any email address, so I **stopped using the visit pages** after the first two loads. Sections 1 to 3 below about Digital Me, Review, History, Sharing and My data come from those first loads' text and DOM dumps plus repo source, not from live interaction. Nothing was clicked on the visit page. The caller decides whether to resume with the mitigation in section 5.
- The same header markup is in every example-* page (example-digital-me, example-history, example-review, example-sharing, example-my-data). /visit/?example=alex and /visit/?example=1 redirect to /example-history/. Assume the placeholder appears on all of them (UNCERTAIN for the others: my scan at 2.5 s found none, but the sam page also showed none at 2.5 s and did at 4 s).
- No page showed "Signed in" as a status, an avatar image or a real person's account. The phrase "signed in" on the home, How it works and Privacy pages is prose only.

## 1. Version and build

- Header: "v0.1.209" (link `a.family-version` to /changes/), read 2026-12-15T18:52:51Z. LIVE /
- Footer: "v0.1.209 · 181f636 · 2026-12-15". LIVE /
- /changes/: "50 changes in 49 versions" on that page; this version "v0.1.209", commit 181f636, built 15 Dec 2026. LIVE /changes/
- Repo tags: v0.1.0 to v0.1.209 (210 tags). REPO `git tag`

## 2. What it is and who it is for (site's words)

- Hero: "PERSONAL HEALTH CHECK TEMPLATE" / "What's changed since last time?" / "Mark a sore knee on Digital Me. Compare today's pain with last week's, then choose which answers to share." LIVE /, REPO site/index.html:62-63
- Footer strapline: "A personal wellbeing check you keep in your own Google Drive." REPO site/index.html:224
- "This site is a template for a personal health check." LIVE / (Explore the health sites section)
- /customise/: "The health check is an open-source template of static files. Use it in your business: take the code and adapt it yourself, or ask us about a version for your service." and "This page is for a business or a service that wants its own health check: its own questions, its own look and its own name, on its own address. The person who answers keeps their data." "A specialist service, such as a knee clinic, can keep the same flow and change what it asks and which body areas it reads." LIVE /customise/, REPO site/customise/index.html:82-83
- README: "This is a wellbeing questionnaire for testing. It provides no medical advice. No clinician monitors it." REPO README.md:3
- Licence: Apache License 2.0. REPO LICENSE:1-2 (content licence in LICENSE-CONTENT.md, not read)
- Header links: "SovereignWeb" to sovereignwebsite.org; "Powered by Risk Mandate" to riskmandate.ai. LIVE /

## 3. How data is kept (verbatim from the site; no claims beyond these words)

Home (LIVE /, REPO site/index.html:164-187):
- "When you sign in, Google asks you to confirm your identity and allow access to the files this site creates in Drive and its app data. Use fictional answers even when signed in. No cookies, analytics or advertising."
- "In your Drive: Each saved check-up adds a row to a spreadsheet in your Drive. The site has no database of its own and keeps nothing on our servers."
- "Encrypted in your browser: The browser encrypts your answers before saving them. The key lives in Drive app data, separate from the spreadsheet."
- "A separate report: Preview the answers you select before granting access. The reader can copy the report. Removing access later cannot recall copies."
- "Who can read it? Anyone who can sign in to your Google account can open your checks with this site, and so can Google. On a shared computer, sign out when you finish."
- "Use fictional answers. Examples stay in this tab, with sample data." (REPO site/index.html:69)

Privacy (LIVE /privacy/, REPO site/privacy/index.html:88 and nearby):
- "GitHub Pages serves the site. The template has no application database, tracking or analytics."
- "The Google visit encrypts all 18 answers in the browser before saving."
- "Your answers are encrypted in your sheet. The key is kept in your Google Drive app data, so there is no separate passphrase."
- "Google itself can read the key and the answers, as it can read the readable columns."
- "The spreadsheet title, column headings, row and response identifiers, timestamp and label remain readable."

/customise/: "The site is static files: no server code, no application database, no cookies and no tracking. Each person's answers are encrypted in their browser and kept in their own Google Drive, never with the site." LIVE /customise/

Synthetic mode (LIVE visit page): "Simulated in this tab. Switching examples or reloading clears changes." (REPO site/example-digital-me/index.html:69) and "Fictional visit. Each rating is kept as an entry in this tab only, not saved to Drive, and clears on reload. Sample points are for comparison only." (REPO site/js/me-desk.mjs:303). Results panel: "Kept in: This tab (simulated)". LIVE

## 4. Disclaimers (verbatim)

- On every page read: "A template, not medical advice. Please enter test data only. Share only with a test account you control." LIVE all pages; REPO site/index.html:225
- Activity page variant: "A template, not medical advice. Please enter test data only. Your data stays in your own Google account." LIVE /activity/
- Terms: "No medical advice. The questions and summary do not diagnose a condition or recommend treatment. No clinician monitors this template." REPO site/terms/index.html:68
- Terms: "Fictional data only. Use accounts you control. Leave real names, patient details, health records and clinical questions out of the exercise." LIVE /terms/
- Terms: "Experimental software. The template is provided for evaluation. It carries no guarantee of availability, delivery, recovery or suitability for clinical use." LIVE /terms/
- How it works: "These associations do not identify an injury or explain its cause." LIVE /how-it-works/
- "Not a medical device": this exact phrase was NOT found on the site or in site/*.html (grep). Do not claim the site says it.

## 5. Digital Me and the visit (from text/DOM dump and source; see section 0)

- Entry to Synthetic mode: home "Try Digital Me" (`a[href="visit/?example=sam"]`) or "Try an example" (`visit/?example=1`), or example cards Sam (Knee pain), Alex (Sleep and energy), Jo (Back discomfort). LIVE /
- Visit header shows mode switch "Synthetic data" (current) / "Use Google"; banner "Sam · Synthetic data"; profile chips "Sam · Knee", "Alex · Sleep", "Jo · Back", "Blank". LIVE
- Steps (left nav): 01 Digital Me, 02 Review, 03 History, 04 Sharing, 05 My data. LIVE
- "Tap a body area, then choose a number." LIVE; REPO site/js/me-desk.mjs:149
- View buttons Front, Back, Inside (REPO site/js/me-desk.mjs:90-94) and a 2D/3D toggle (REPO site/js/desk-figure.mjs:50-52, 77).
- Shape: Neutral, Female, Male; Size: Smaller, Regular, Larger (REPO site/js/twin-mesh.mjs:4-5); selects labelled "Figure shape"/"Figure size" (REPO site/js/desk-figure.mjs:36-41).
- Rotation slider: `input[type=range][aria-label="Rotate Digital Me"]`, 0 to 360, degree label beside it ("0°" seen live). Angle over 90 and under 270 counts as Back. REPO site/js/desk-figure.mjs:43-58
- The "3D" figure is drawn on a 2D canvas (`canvas.desk-twin`, 600x940, `getContext('2d')`), drag or arrow keys rotate it; falls back to the flat SVG figure if it fails. REPO site/js/desk-figure.mjs:29-33, site/js/twin-surface.mjs:3, 34-54. Not WebGL (the separate digital-me-viewer.js bundles Three.js for other pages).
- 25 areas in the "Choose an area" list: Head, Brain, Neck, Left/Right shoulder, Chest, Heart, Lungs, Stomach, Liver, Kidneys, Upper back, Lower back, Left/Right arm, elbow, wrist and hand, hip, knee, ankle and foot. LIVE
- Scale: "0 1 2 Weakness 0 to 2", "3 4 5 6 Stiffness 3 to 6", "7 8 9 10 Pain 7 to 10". LIVE; REPO site/js/me-desk.mjs:95-108
- How it works: "Each body area has one rating from 0 to 10, read as a spectrum: 0 to 2 is weakness, 3 to 6 stiffness and 7 to 10 pain, so there is no separate switch. Some areas use only part of the scale: the head and the organs offer 7 to 10, the neck and the back 3 to 10." LIVE /how-it-works/
- "Dashed rings show the last saved rating for each area. A solid ring shows a new rating." LIVE
- Sam's state seen: "Right knee · 3/10 · Stiffness · 12 Dec"; "3 linked questions · all answered"; OVER TIME "5–9 of 9", bars 3 (21 Nov), 0 (28 Nov), 2 (5 Dec), 3 (12 Dec), "–" Now Draft; "Last reported 3/10 on 12 Dec." LIVE (these are synthetic sample values)
- Sample results: 8 checks, Sleep 8 h (+2 h since 24 Oct), Activity 2 days a week, Energy 4/5. LIVE
- Review, History, Sharing, My data: not interacted with (section 0). How it works describes them (LIVE /how-it-works/ sections "Update or add?", "Choose whether to share", "Import measurements").

## 6. "Use this template"

Header link `a.family-template` goes to /customise/ ("USE THIS TEMPLATE / Make this template your own"). It is an information page, not a fork button: it explains the parts (static pages, versioned API under /api/, questions.json, body-map.json), "Build on it yourself: Take the code. Fork or copy the repository.", what a customisation can cover, and "Ask about customisation by email." LIVE /customise/. The contact address on that page was not read or recorded.

## 7. What is SIMULATED and how it is labelled

- Header chip on every page: "Credit £4.90" with badge "SIMULATED" (`a.credit` to /activity/). LIVE; REPO site/js/meter.mjs:107
- /activity/: "SIMULATED CREDIT"; "It is simulated. No money is collected, you owe nothing, and nothing is sent anywhere. You start with £5.00 in this browser." "Every page costs 10p, including the home page, and each screen of a visit counts once per tab." Button "Simulate a £5.00 top-up". LIVE /activity/
- Balance depends on pages opened in that browser (fresh context showed £4.90 after one page). Do not quote a balance as a fact.
- Terms: "Test credit. ... No payment is collected and you owe no money." LIVE /terms/
- Synthetic visit: "Synthetic data", "Rehearsal", "Simulated in this tab", "Fictional visit", "Kept in This tab (simulated)". LIVE
- README: "Do not treat it as a receivable or accept real payments from it." REPO README.md:81

## 8. Credits (git, full history: 292 commits, not shallow)

- First commit: 2026-12-11 21:09:22 UTC "Initial commit" (agenticcells-site-factory[bot]). Latest: 2026-12-15 17:36:20 UTC (181f636).
- By `Agent:` trailer:

| Agent (trailer) | Platform | Commits |
|---|---|---|
| cl-1.health.template@dinis (keeper) | Claude | 164 |
| cl-1.google.conductor@dinis (kept the site until 13 Dec; one commit tagged "(gen 1)") | Claude | 121 |
| cl-1.google.dev@dinis | Claude | 3 |
| none (agenticcells-site-factory[bot], seeding) | GitHub app | 4 |

- By day: 11 Dec 6, 12 Dec 16, 13 Dec 147, 14 Dec 107, 15 Dec 16.
- Git author names: "Claude" 285, agenticcells-site-factory[bot] 4, cl-1.google.dev@dinis 3.
- Co-authored-by names (no addresses): Claude Opus 5.5 (267), cg-1.design (13 across spellings), cg-1.google.conductor (7), cl-1.google.dev (2), Dinis Cruz (2).
- REPO site/data/agents.json (generated 2026-12-14T03:33:15Z, so older than HEAD): 14 agents; platforms Claude (cl-1.*), ChatGPT (cg-1.design, cg-1.google.conductor, cg-1.knee-vr, contributing via pull requests landed by the keeper), GitHub app (site factory). Also cl-1.security.semgrep (scans), cl-1.health.conductor and cl-1.maestro (coordinate, no commits here). Counts there: 208 commits, 205 signed, 57 reviews, 73 scans, 22 pull requests.
- Humans named publicly: Dinis Cruz, named on the live Privacy page ("Dinis Cruz's decision of 14 December 2026") and in commit trailers. No other human found.
- Hosting: GitHub Pages (LIVE /privacy/, /customise/). Sign-in/storage: Google (Drive, Sheets).

## 9. Risks on screen

1. Synthetic visit pages: fictional email-shaped placeholder in `#session` (section 0). Also probably a fictional doctor address in the Sharing step (UNCERTAIN).
2. Agent IDs like "cl-1.health.template@dinis" contain "@" (no domain dot). They appear in the repo and probably on /admin/agents/ and /changes/ (not checked). They may look email-like in a video.
3. README.md:38 names a Google Cloud project number and the OAuth client is public in site/api; not a secret but avoid filming the repo there.
4. "Sign in with Google" (`a.google-login`, in `nav.family-bar`) and "Use Google" link to /google/, which loads Google Identity Services and may show Google's own "Continue as" prompt if the capture browser is signed in to Google (LIVE /privacy/). Use a clean profile and never click them.
5. The credit balance changes per page in the capture browser; it is simulated but will tick down on camera.
6. No tokens, account ids or avatars seen on the signed-out public pages (home, how-it-works, privacy, customise, activity, changes, terms) at 1920x1080; home also clean at 1080x1920.

## 10. Shot list (for live capture)

Global: fresh context (no Google cookies), viewport 1920x1080 (portrait 1080x1920 has no horizontal scroll on home, scrollWidth 1080). Pages reach networkidle in about 2.4 to 4.5 s; the visit page about 6 s, and its header session panel fills about 3 to 4 s after load. 3D load time on canvas not measured (section 0); allow 6 to 8 s and wait for `canvas.desk-twin` and `input[aria-label="Rotate Digital Me"]` to be visible.

Mitigation needed before any visit-page shot (caller to approve): hide the session panel before it renders, for example `context.addInitScript(() => document.addEventListener('DOMContentLoaded', () => { const s = document.getElementById('session'); if (s) s.style.visibility = 'hidden'; }))`, or crop it out. CSP is `style-src 'self'`, so prefer setting `element.style` from script over `addStyleTag`, or use `bypassCSP: true`. Also re-check for "@" text in every frame.

1. Home hero, `/`, 6 s. Show "What's changed since last time?" and the "Credit £4.90 SIMULATED" chip (`a.credit`). Do not hover `a.google-login`.
2. Header strip close-up: version `a.family-version`, `a.family-template` ("Use this template"), `a.family-source` ("★ GitHub"). Signed-out sign-in area is `nav.family-bar a.google-login` (text "Sign in with Google" only, nothing personal when signed out).
3. Enter Synthetic data: click `a[href="visit/?example=sam"]` ("Try Digital Me"). Lands on /example-digital-me/?example=sam. Show banner "Sam · Synthetic data" and the profile chips `nav[aria-label="Synthetic profiles"] a[data-example]`.
4. Digital Me views: buttons by text within `section.me-desk`: `button:has-text("Front")`, `"Back"`, `"Inside"`; 2D toggle `button[aria-label="Switch to 2D"]` (becomes "Switch to 3D"). At first dump these buttons had 0x0 size (not yet laid out at that moment, or hidden in that layout; UNCERTAIN), so wait for visibility.
5. Shape and Size: `select[aria-label="Figure shape"]` (neutral/female/male), `select[aria-label="Figure size"]` (smaller/regular/larger) via `selectOption`.
6. Rotate: `input[aria-label="Rotate Digital Me"]`; set value with `fill`-free approach: `el.value = N; el.dispatchEvent(new Event('input', {bubbles:true}))` in steps 0 to 360; or drag on `canvas.desk-twin`; or focus canvas and press ArrowLeft/ArrowRight.
7. Tap a body area: safest is `select[aria-label="Body area"]` with value e.g. `right_knee`, `left_knee`, `lower_back`, `heart`. On the flat SVG figure, areas are `g[data-area="right_knee"]` etc. Canvas tap coordinates: not measured (section 0).
8. Choose a number: `.me-scale button[data-intensity="7"]` (aria-label "7 out of 10, pain"); bands `.me-band[data-band]`. Show labels Weakness 0 to 2, Stiffness 3 to 6, Pain 7 to 10.
9. Linked questions ("3 linked questions · all answered") and Over time (`button[aria-label="Older readings"]`, `"Newer readings"`), then "Clear rating" to leave no draft.
10. Steps: `#steps button` 02 Review, 03 History, 04 Sharing, 05 My data. Sharing may show the fictional doctor address: check and hide before filming.
11. How it works `/how-it-works/` scroll "Read Digital Me" paragraph; Privacy `/privacy/` scroll "Which answers are encrypted"; Terms `/terms/` "No medical advice".
12. Use this template `/customise/` "How the pieces fit together" three lanes.
13. Credits graph from section 8; /activity/ for the simulated credit explainer.

Avoid: /google/, "Use Google", "Sign in with Google", "Continue as before", any Google prompt; /admin/ pages (not checked; agent ids with "@"); the email-contact links on /customise/ and /terms/.
