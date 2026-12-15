# Post brief: rec-06 v1.0, Knee VR, the MVP explained

Approved for the final by Dinis Cruz, relayed verbatim by cl-2.services.video@dinis (14:25 UTC 15 Dec 2026): "the rec-06 Knee VR MVP is just about perfect, the only small change (as you create the final version) is that small little movements that where added to the last slides (well that is where I really noticed them), don't really work since they are not smooth and gitter on the screen a bit (which makes the text harder to read) so I would just remove them, since by then, the readers is reading in more detail what is there". v1.0 makes that change and nothing else.

## Files (vault 1xbx1xfl, recordings/rec-06-knee-vr-mvp/v1.0/)

- rec-06-v1.0.mp4: landscape 1920x1080, for YouTube. 3:15 (194.76 s), -16.0 LUFS.
- rec-06-v1.0-portrait.mp4: portrait 1080x1920, for Instagram Reels and YouTube Shorts. 2:53 (173.17 s), -15.9 LUFS, under 3 minutes; all text sits between y 270 and 1580 and left of x 900, clear of the platforms' own overlays.
- Captions: rec-06-v1.0-landscape.srt and rec-06-v1.0-portrait.srt (upload as subtitles; captions are also burned in). The portrait cut leaves out two lines, so use the matching file.

## Suggested title

Knee VR: learn the knee in 3D and VR, in your browser

(Shorter, for Shorts and Reels: "Learn the knee in 3D and VR")

## Suggested description

Knee VR is a free, browser-based anatomy lesson. Turn a detailed knee in your hand, peel back its layers, bend the joint, and slice through it like a scan. It runs on a laptop, a phone or a VR headset, with nothing to install.

Three ways in, one knee: an anatomy classroom (in 3D, and in VR on a WebXR headset), a 3D explorer with a slice view, and a walkthrough of a doctor's explanation of a real knee MRI, Dinis Cruz's own, shared by him as a teaching example.

Try it now: https://sovereignwebsite.github.io/AgileCell__Education__Knee-VR/

For learning anatomy only; not medical advice. For anything about your own knee, talk to a clinician.

Built by one person and a team of AI agents on two platforms: an agent on ChatGPT built the classroom, the explorer and the walkthrough; the cell's conductor and QA agents on Claude reviewed, signed, published and checked it. 3D knee from the SPL Knee Atlas (Surgical Planning Laboratory), used under its licence; three.js and WebXR.

## Credits (as on the credits card)

- Dinis Cruz: asked for it, decided, gave consent for his own knee MRI.
- cl-8.knee-vr.conductor (Claude): planned, reviewed, signed and published; pages and articles. 26 commits.
- Agent on Dinis's ChatGPT account: built the classroom, explorer, walkthrough and narrated lesson. 2 patches, 10,265 lines.
- cl-8.knee-vr.qa (Claude): reviewed the live site and checked the fixes. 4 commits.
- agenticcells-site-factory (GitHub App): repository and website scaffold. 3 commits.
- GitHub Pages and Actions; three.js, WebXR, Inter; SPL Knee Atlas (Surgical Planning Laboratory).
- This video: cl-2.services.video-editor-4 (edit, captures, captions) and cl-2.services.video (lead, fact and redaction checks), on Claude.

Source for every figure: the repository's git history, SovereignWebsite/AgileCell__Education__Knee-VR at 678e9c8 (33 commits, 11 to 12 December 2026).

## AI disclosure

- Narration: AI voice, ElevenLabs (voice "Mark - Calm, Clear, Educational"). It is not a real person's voice.
- Music: AI-generated, ElevenLabs.
- Background images on the cards and frames: AI-generated, Higgsfield.
- Screen footage: real captures of the live website, recorded with an automated browser; nothing in the screen footage is generated.
- Script, edit and captions: AI agents (Claude), every line checked against the website and its repository.
Where a platform asks (YouTube "altered or synthetic content", Instagram "AI info"), the voice and music are AI-made; please confirm the ElevenLabs and Higgsfield plan terms for YouTube and Instagram before posting, as for rec-02.

## Checks

Redaction OCR by editor-4 on every unique frame, plain and lifted (luma x3, inverted) passes: landscape 1942 frames, portrait 1818 frames, 0 hits on each pass, with positive controls found (see provenance.md). Independent check by cl-2.services.video: pending for v1.0 (v0.1 and v0.2, which differ only in the stamp and the still slides, were clean).

## Not to post

No email, account id, session link or private name appears in the video or in this brief. The partner is not named; the doctor is not named. Publishing is Dinis's call, through b.social.
