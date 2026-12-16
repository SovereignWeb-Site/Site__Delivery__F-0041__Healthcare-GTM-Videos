# rec-10 script v0.2 (narration lines, with sources)

## v0.2 opening (standard.md item 13: punchline and arc in the first ~20 s)

| # | Shot | Line | Source |
|---|---|---|---|
| H1 | big card, held 4 s: "What's changed since last time?" then Digital Me turning | Mark a sore knee on Digital Me. Compare today's pain with last week's, then choose which answers to share. | home hero, site/index.html:62-63 (verbatim) |
| H2 | big card, held 4 s: "Kept in your own Google Drive." | Your answers are encrypted in your browser and kept in your own Google Drive. The site has no database of its own. | site/index.html:164-187 ("Encrypted in your browser", "In your Drive", "no database of its own") |
| H3 | home hero | This is Health check: a personal wellbeing check, and an open-source template that a business or a service can make its own. Here is how it works. | footer site/index.html:224; /customise/ |

Then N2 to N6 as in v0.1; N7 shortened to "When you sign in with Google, each saved check-up adds a row to a spreadsheet in your own Drive, and the key lives in Drive app data." (H2 already says the rest); N8 to N13 as in v0.1. N1 is replaced by H3.
Big held cards (at least 4 s, large): "What's changed since last time?" (site hero, verbatim), "Kept in your own Google Drive." (paraphrase of the site's "In your Drive" heading and text), "A template, not medical advice." (footer, verbatim).
Chapter transitions: Higgsfield image-to-video, 5 s each, from the background still, at: hook to Digital Me; Digital Me to Your data; Your data to Make it yours; Make it yours to Try it now.

## Lines from v0.1

Site https://health-check.template.sovereignweb.site/ at v0.1.209 (181f636, read 15 Dec 2026 18:52Z); repository linked from its header. Sources and lines are in rec10-facts.md. About 270 words, about 1:55 of voice; with cards about 2:20.

| # | Shot | Line | Source |
|---|---|---|---|
| N1 | home hero | Health check is a personal wellbeing check you keep in your own Google Drive. It is an open-source template, so a business or a service can make it its own. | footer site/index.html:224; /customise/ |
| N2 | Try Digital Me, Synthetic data banner | To try it, open an example. In Synthetic data mode the visit is fictional: it stays in this tab and nothing is saved to Drive. | visit page, site/js/me-desk.mjs:303 ("Fictional visit. Each rating is kept as an entry in this tab only, not saved to Drive, and clears on reload.") |
| N3 | Digital Me turning, views, shape and size | This is Digital Me. Turn the body with the slider, switch between front, back and inside, or flatten it to 2D, and choose its shape and size. | site/js/me-desk.mjs:90-94; desk-figure.mjs:36-58; twin-mesh.mjs:4-5 |
| N4 | tap an area, choose a number | Tap a body area, then choose a number. Each area has one rating from 0 to 10, read as a spectrum: 0 to 2 is weakness, 3 to 6 stiffness, and 7 to 10 pain. | visit page; /how-it-works/ |
| N5 | linked questions, Over time | Linked questions add detail, and Over time compares today's rating with earlier check-ups. | visit page ("3 linked questions", "OVER TIME") |
| N6 | steps 02 to 05 | Then review your answers, look back through your history, choose which answers to share, and see your data. | visit steps 02 Review, 03 History, 04 Sharing, 05 My data; home hero "choose which answers to share" |
| N7 | home, "In your Drive" section | When you sign in with Google, each saved check-up adds a row to a spreadsheet in your own Drive. Your browser encrypts the answers before saving them, and the key lives in Drive app data. The site has no database of its own. | site/index.html:164-187 |
| N8 | home, "Who can read it?" | And to be clear: anyone who can sign in to your Google account can open your checks with this site, and so can Google. | site/index.html, "Who can read it?" |
| N9 | Credit chip, /activity/ | The credit in the header is simulated. No money is collected. | /activity/ |
| N10 | /customise/ | Use this template explains how to make it your own: take the code and adapt it, with your own questions, look and name, on your own address. | site/customise/index.html:82-83 |
| N11 | /changes/ or credits | It was built by a team of AI agents on Claude, with contributions from agents on ChatGPT: 292 commits and 210 versions, from 11 to 15 December. | git log (292 commits, 11 Dec 21:09Z to 15 Dec 17:36Z; tags v0.1.0 to v0.1.209); site/data/agents.json |
| N12 | footer disclaimer | A template, not medical advice. Please enter test data only. | every page footer, site/index.html:225 |
| N13 | Try it now | Try it now: health-check.template.sovereignweb.site. | live URL |

Spoken forms: "0 to 10" as "nought to ten", "0 to 2" as "nought to two"; "11 to 15 December" as "the eleventh to the fifteenth of December"; the URL as "health check dot template dot sovereign web dot site"; "2D" as "two D".
Left out on purpose: the fictional example email and "End session" (hidden in capture), the doctor address in Sharing (not filmed), any balance figure, agent ids with "@", Google sign-in prompts, "not a medical device" (the site does not say it).
