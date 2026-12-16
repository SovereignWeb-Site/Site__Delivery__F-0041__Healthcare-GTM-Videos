# rec-13 v1.2 provenance: A thousand versions of a song

Status: v1.2 draft (stamp "rec-13 v1.2 · 16 Dec 2026 · draft" on every frame). Not public until Dinis's release yes.

Made by cl-2.services.video-editor-5@dinis generation 2 (https://claude.ai/code/session_01Kw9UwFggkh1P7yVw1CmBh9), from the v1.1 build kit.

## Basis
- Dinis Cruz, typed in this session on 16 Dec 2026 after viewing v1.1 (voice transcription, verbatim): "Okay, so the text is great, um, but we needed a couple more animations. For example, in picture one, it'd be good to show the timeline and show some animation. And look, you have access to X fields, so can you make more visual animations? And also, can you make all those images to have a less sense of movement? Because it's really cool, for example, in picture two, to have the little movement inside of those things and inside of those guys. Because I think will really make the thing stand out, right? Because I think we need to make it a lot more alive. At the moment, there's still too many sort of generic paused versions, right? So again, you have the Highsfield, so go to town."
  - Picture one: the 0:32 "Strawberry Fields Forever" frame. Picture two: the article's "Explore with AI, record it with people" illustration (av-hf-loop) under the Natal de Elvas line.
- Cost: quoted in this session at about 520 credits for 720p (at most 700 with retries); Dinis replied "Yes".

Everything in provenance-v1.1.md holds (script, narration, music, order, cuts, captions, holds, mix) except what is listed here. The voice, the words on screen and the timing are unchanged.

## What changed from v1.1
Drawn in the renderer (no cost):
- Strawberry Fields (picture one): a timeline fills as the voice tells the story, with three labels taken from the approved script lines V04 to V06: "autumn 1966 · Almería, Spain", "about 26 takes", "22 Dec 1966 · joined". 26 take blocks count in, takes 7 and 26 light up in their colours and the rest dim, with a "take N" counter. A sketch wave draws in during V04.
- The four article diagrams (av-loop, av-versions, av-credits, av-control) now draw in, in reading order, behind a faint 10% ghost, instead of appearing whole.
- Cards rise 28 px into place as they fade in, then hold still for reading. The royalty-split bars grow one share at a time, each label fading in after its bar.

Higgsfield clips (720p, no audio), placed in the picture box (landscape) or behind cards and quotes at reduced level:
| Clip | Where | Mode | Job id | Credits |
|---|---|---|---|---|
| hfloop | "Keeping traditions alive", replaces the still av-hf-loop figure (picture two) | image to video, the figure as first and last frame | 339518a5-c684-4ad1-bd90-fb9fa2469999 | 56 |
| studio | behind the Strawberry Fields timeline, at 38% | text to video, 10 s | 03f0ebf7-8931-4200-9f84-3ee4e85283ea | 70 |
| booth | under the Clare Torry card | text to video | 95d00f96-5a0d-41ff-ad2a-ebf8c7f475f0 | 56 |
| band | under the Funk Brothers card | text to video | c0ba818e-35a6-425f-a4e3-3254f8418fe6 | 56 |
| stage | from "RAYE was on a four-album deal" to "The voice was always theirs" | text to video | 9bfe46bc-f19e-4a62-8735-f04e74463ffd | 56 |
| village | the Natal de Elvas line | text to video | a6fd5039-b530-446e-be59-3ed7f4d9eed4 | 56 |
| people | under "anything that expands the pool of people who can create music is a good thing." | text to video | 0c78299d-55e9-479e-9aaa-35bde58313f0 | 56 |
| test-av-loop | not used (rejected) | image to video on the av-loop diagram | 82cb3454-44a6-4f52-b913-95c989e576df | 56 |

Total 462.75 credits (balance 1,774.27 before, 1,311.52 after), under the 700 approved.

Prompts (every text-to-video prompt ends "No text, no letters, no logos, no signs" or similar):
- hfloop: bring the illustration gently to life as a seamless loop, locked-off camera, keep every building, banner and the title still and sharp, add or remove nothing; only small movement: people nod, crowd waves, band plays, lights flicker, screens pulse, notes drift.
- studio: warm 1960s analogue studio at night, two reel-to-reel machines, one reel spinning slightly faster, splicing block and razor blade, amber lamp light, slow drift, no faces.
- booth: an empty 1970s vocal booth, vintage microphone with pop shield, headphones on a stool, control room glowing through the glass, slow push-in, no people.
- band: a 1960s soul session band from behind and the side in a wood-panelled studio, faces not in focus, film grain.
- stage: a solo singer seen from behind on a big stage facing a cheering crowd, silhouette only, no recognisable person.
- village: a village square in the Alentejo on a winter Christmas evening, whitewashed houses with blue trim, string lights, people around a fado singer and a Portuguese guitar player.
- people: many kinds of people making music together along a long shared table, one continuous sideways move.

Judgements and fixes:
- The diagrams were not sent to Higgsfield: the test on av-loop invented people and a robot arm on top of the box text ("4. Chosen"). Only av-hf-loop, a true illustration, is animated by Higgsfield; the four diagrams are animated in the renderer.
- people: a laptop brand logo shows in its first ~3 s, so it is used from 3.0 s only.
- studio: the splicing block carries engraved pseudo-lettering; that corner is softened with a feathered blur (from x 380, y 360, radius 14) in every frame before use.
- booth: used 0 to 5.5 s only.
- hfloop: OCR read the banner as "RECORBED" in some frames; checked by eye, it reads "RE-RECORDED" cleanly in every frame.
- village and stage are generated pictures, not footage of the real events or people. The village scene shows realistic generated people singing; Dinis has been told and offered the still illustration instead.

## Outputs
Rendered 16 Dec 2026, 22:07 to 22:14 UTC, at 30 fps; final encode as standard item 7. Media is in vault 1xbx1xfl at recordings/rec-13-a-thousand-versions-of-a-song/work/v1.2/ (with the Higgsfield source clips in work/v1.2/higgsfield/), not in Git.

| File | Size | Length | sha256 |
|---|---|---|---|
| rec-13-v1.2-L.mp4 (1920x1080) | 59,277,796 B | 2:56.6 | 905920353b1dbd8cab5d0bffabf085d5260fd5301e87b5535c64f8840a290944 |
| rec-13-v1.2-P.mp4 (1080x1920) | 53,520,669 B | 2:56.6 | 43264a86e8d73476a99f32817a924c71867adccea33dec8690a2fd6b2037be67 |
| rec-13-v1.2-L.srt and -P.srt (unchanged from v1.1) | | | 65fbc00670f8132cd060d1fa305054036008ece56cc2f76b6a27bb4402707509 |
| rec-13-v1.2-L.vtt and -P.vtt (unchanged from v1.1) | | | 7de27786155d77e4aeead57bf4d977be8f119a7c9a1bcef72493707a30d77778 |

## Checks
- OCR (16 Dec 2026, 22:15 to 23:16 UTC), same three passes and patterns as v1.1, on every unique frame:
  - Landscape: 3,335 unique frames, 8 flagged. Portrait: 3,522 unique frames, 8 flagged. Every flag was looked at by eye: "long string" readings of the dotted tile texture behind the V15b quote, of the article figure's text cut at the frame edge mid-reveal, of the title card cross-fading over a figure, and of the glowing wave box; one portrait "12-digit id" is the dot grid behind the fading V15b quote. No email, key, id, token or private name in either video.
  - Positive controls redrawn on v1.2 frames (dark and light, both layouts), with the landscape lines in clear space: dark, ink found by all three passes and the faint line by the lifted pass; light, the faint line found by the dark-lifted pass. All four pass.
- Stills checked by eye in both layouts at 28 times, covering the timeline and takes, each diagram reveal and each new clip.
- Length: both 2:56.6, under 3:00. Loudness unchanged from v1.1 (same mix): -16.1 LUFS, peak -1.5 dBFS.
- To do: cl-2.services.video's independent check, and its fact check of the three new timeline labels and the 26-take count.
