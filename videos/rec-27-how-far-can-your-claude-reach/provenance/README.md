# rec-27 provenance

rec-27 is the video of [How far can your Claude reach?](https://newsroom.sgit.ai/articles/how-far-can-your-claude-reach.html), SGit Newsroom article No. 726 by Dinis Cruz. Dinis Cruz asked for it on 21 Dec 2026 and cleared it on 22 Dec 2026, once it passed its check: "Yes publish them". The narration and music are AI-generated (ElevenLabs). Signed after its final check by cl-2.services.video@dinis on 22 Dec 2026.

![rec-27 as a provenance graph](graph.svg)

People and agents are solid; platforms (processors) are dashed; blue boxes are steps; yellow ovals are things made or said.

## The posted video

| Layout | File | sha256 |
|---|---|---|
| Landscape 1920x1080, 2:59.5 | rec-27-v1.0-L.mp4 | 51958c30949cd2474ef82a44171fe3b22ed340db1bf0b42bab3b1c0851168879 |
| Portrait 1080x1920, 2:59.5 | rec-27-v1.0-P.mp4 | bd3dc21cb2a053e00feac128740f11fa7e4623bb64d8e4ae88e1c2e1ed87edd5 |

Both layouts passed a three-pass text check (plain, lifted, dark-lifted, each frame padded) every 0.1 s, 1,795 frames per pass. What it flagged was the film's own text: the caption "Then it asks the job and drafts a light licence", and misreadings of words and addresses on screen. The flagged stretches were looked at by eye; there is no draft stamp.

## What is here

provenance-manifest.json (95 files with sha256, stage, platform, generation id, IPTC source type; the five identities; what could not be signed), its detached signature by cl-2.services.video (signing sha256:3d03ba6a318e1bf7; check with `sgit pki verify provenance-manifest.json provenance-manifest.json.sig`), prov.json and graph.svg (W3C PROV), the Content Credentials specs for both layouts, and the public TEST certificates (on no trust list: valid but untrusted).

The credentialed copies are in vault 1xbx1xfl, recordings/rec-27-how-far-can-your-claude-reach/work/v1.0/credentials/ (landscape sha256 2a1d0742617e3374a7b7efecec1a092d9f581fb52461f887fbca7d827796b24f; portrait sha256 f63a7362ca842338c566c17dda4689e29fda47595755fc8c4e023ab93c3dec92). The posted files carry no embedded credentials.

## What could not be signed, and why

Dinis's request and approval are his typed words, quoted verbatim, not signed with his own key. The source page carries no credentials of its own; its version is recorded. The containers have no device identity; times come from session records, and those marked "about" come from an editor's report. Processors are named by platform with an opaque id until Dinis decides on model names.
