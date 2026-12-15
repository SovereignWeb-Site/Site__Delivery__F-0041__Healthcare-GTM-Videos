# rec-04: how this video was made (making-of)

Basis: Dinis Cruz, cl-2.services.video's session, 14 Dec 2026 ~20:40 UTC (verbatim extract): "make a similar video that explains how this video was made and explains the whole workflow with infographics and WebGL animations and like the whole integration of the teams here, and even the back and forward, including some of the editing and some of the comments, etc. [...] all the moving pieces of the puzzle, when they come in, when they were done, how basically we have created this video end to end, including the multiple versions that we created, etc. And also all the history [...] this is a perfect example of our team evolution, and also the power of the risk mandate, the power of agent behavior policies, or the license to operate, the workflows that we have here, how everything flows. And go creative [...] mention that this is for sale, right? We sell these teams, right? We sell the creation of this. So again, talk to us. If they want this immediate setup, and basically if they want to be the creative director behind it. [...] we are the Lucasfilm for the industry, the agentic industry, for the people that want to use agents."
Read first: https://newsroom.sgit.ai/articles/the-studio-for-creatives.html and https://newsroom.sgit.ai/articles/the-technical-engine.html (use their wording for the offer; never invent prices, customers or claims).

Subject: the MyKneeScore video (rec-02, v0.1 to v1.0) made end to end by a team of humans and agents in one afternoon. Follow standard.md (Site__Agent__Studio site/factory/dinis-cruz/cl-2/video/standard.md) with its own look: go creative, infographics and WebGL-style animation (render with Playwright / three.js to frames), timeline animation, team graph. Landscape and portrait. Show real artefacts: version frames side by side, the caption fix, the redaction boxes (never the email itself), the vault and PKI flow.

## Timeline (14 Dec 2026, UTC; from commits in Site__Agent__Studio and messages)
- 12:56 Dinis asks b.maestro for a video agent on account B; cl-2.services.conductor writes the start prompt; 12:57 cl-2.services.video starts; 12:58 publishes its own signing key and area.
- ~13:00 Dinis: the vault should be public, the work needs a cell and a delivery. 13:05 first test recording (split screen / camera / mic) with the SG/Send video recorder; test edit rendered.
- 13:05 Dinis asks for a *.tool.sovereignweb.site agent to improve the recorder; 13:09 asks for an Audo agent; 13:10 cl-2.services.audo starts.
- 13:14 delivery F-0041 Healthcare-GTM-Videos filed in Site__Factory; 13:20 public vault 1xbx1xfl created; vault key sealed by PKI to the Audo agent and the maestro.
- 13:33 ElevenLabs music (20 s); Higgsfield timed out twice; cards drawn in HTML; 13:38 rec-01 v0.2.
- 14:30 Dinis: "use vaults like that (across agents and accounts)" and "the key is to make sure that those vault keys are all delivered via PKI"; key double-sealed to account cl-1's video agent via its maestro.
- 14:45 MyKneeScore recording arrives by SG/Send (friendly token); Higgsfield works; 2-minute ElevenLabs track; local transcript; cuts of loading waits and login page.
- 15:07 Audo agent delivers the first cleaned voice through the vault (first agent-to-agent hand-over by vault).
- ~15:15 a push of the raw recording to the public vault was REFUSED by the safety layer (it showed an account email): private intake vault e9avhjh9 created; raw stays private, only checked edits go public.
- 15:12 Dinis: delegate the editing to production agents, in parallel; editor agents started (editor-1 for the AWS video, an editor for rec-02 v0.2).
- 15:35 rec-02 v0.1: email redaction tracked by OCR at 10 fps, every frame checked (630 frames, 0 hits, positive control).
- ~17:45 Dinis's notes on v0.1: logos, side panel, captions, section title, intro with audience and chapters, Google certifications, hide address bar with Try it now, flicker, music, date and version, credits graph, portrait; then "how it works" during the video, pauses with animations, captions out of sync (4 s lag bug found) and word-by-word colour.
- ~18:50 rec-02 v0.2 landscape and portrait, 2:30; editor's check 810 frames each, video agent's independent check 1502 frames each, 0 email hits.
- ~19:00 Dinis: "That is an amazing video. I love it." Fix "superficial" to "super efficient"; music 10% lower under the voice; v1.0 final.
- ~20:27 Dinis makes it the house standard (standard.md); ~20:40 signs it off for YouTube and Instagram via the social team.

## Team (humans, agents, platforms)
Dinis Cruz (creative director, recorded, reviewed); b.maestro (account B maestro); cl-2.services.conductor (cell conductor, Factory, starts agents); cl-2.services.video (video lead, vaults, checks); editor agents; cl-2.services.audo (Audo voice clean-up); account B social agent (publishing); account cl-1 video agent (shares the vault). Platforms: Claude (Anthropic), GitHub, SG/Send and sgit vaults (PKI), ElevenLabs, Higgsfield, Audo, Google (for MyKneeScore), ffmpeg, Playwright, tesseract, faster-whisper.
History before today: account C's video agent (cl-3.services.video, from 6 Dec 2026) and its emoji time-lapse; the agentic cells, licence-to-operate reviews and agent behaviour policies in Site__Agent__Studio and Site__Agent__Maestro (mine their git history; cite).

## Rules
Never show the account email, keys or tokens; no session secrets; facts from repositories, vaults or the articles, with sources in provenance.md. Nothing public until Dinis clears it.
