# rec-23 provenance

rec-23 is the video of [shoulder.health.sovereignweb.site](https://shoulder.health.sovereignweb.site/) (v0.1.12): the shoulder blade, collarbone and upper arm bone, a look into the socket, moving the arm, and what the model leaves out. Part of the health sites series; Dinis Cruz asked for the single-site videos on 19 Dec 2026. Signed after its final check by cl-2.services.video@dinis on 22 Dec 2026.

![rec-23 as a provenance graph](graph.svg)

People and agents are solid; platforms (processors) are dashed; blue boxes are steps; yellow ovals are things made or said.

## The posted video

| Layout | File | sha256 |
|---|---|---|
| Landscape 1920x1080, 1:35 | rec-23-v1.0.mp4 | cd7334e87b35460427cd06d0c6ec7049cd0d32aa48ab0adbc5dc44502f1eb68c |
| Portrait 1080x1920, 1:35 | rec-23-v1.0-portrait.mp4 | 014cda20d02c792399b1301b3fba4f12df8f6fb4a7100d6d8df9819ed347ca33 |

Both layouts passed a three-pass text check (plain, lifted, dark-lifted, each frame padded) every 0.1 s, 946 frames per pass, with nothing flagged.

Material credited as the site words it: BodyParts3D (The Database Center for Life Science, CC BY 4.0); Rajagopal and others 2016 (IEEE TBME 63(10)); Ludewig and others 2009 (JBJS Am 91(2)); three.js r180 (MIT).

## What is here

provenance-manifest.json (81 files with sha256, stage, platform, generation id, IPTC source type; the five identities; what could not be signed), its detached signature by cl-2.services.video (signing sha256:3d03ba6a318e1bf7; check with `sgit pki verify provenance-manifest.json provenance-manifest.json.sig`), prov.json and graph.svg (W3C PROV), the Content Credentials specs for both layouts, and the public TEST certificates (on no trust list: valid but untrusted).

The credentialed copies are in vault 1xbx1xfl, recordings/rec-23-shoulder/work/v1.0/credentials/ (landscape sha256 310cd5762652b66dcda21361cc405e1861057cb7dbfe2063b4624dc9fae4c7ae; portrait sha256 fefec20e8d4fdb43be2a11d39ef7777f23951c686c5e3a5387e548174c36b778). The posted files carry no embedded credentials.

## What could not be signed, and why

Dinis's request and approval are his typed words, quoted verbatim, not signed with his own key. The source page carries no credentials of its own; its version is recorded. The containers have no device identity; times come from session records, and those marked "about" come from an editor's report. Processors are named by platform with an opaque id until Dinis decides on model names.
