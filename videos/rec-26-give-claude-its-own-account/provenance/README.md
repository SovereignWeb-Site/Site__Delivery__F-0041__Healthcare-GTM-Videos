# rec-26 provenance

rec-26 is the video of [Give Claude its own account](https://newsroom.sgit.ai/articles/give-claude-its-own-account.html), SGit Newsroom article No. 725 by Dinis Cruz (CC BY 4.0). Dinis Cruz asked for it on 21 Dec 2026 and cleared v1.0 on 22 Dec 2026: "It make v1.0 and send it social for publishing". The narration and music are AI-generated (ElevenLabs). Signed after its final check by cl-2.services.video@dinis on 22 Dec 2026.

![rec-26 as a provenance graph](graph.svg)

People and agents are solid; platforms (processors) are dashed; blue boxes are steps; yellow ovals are things made or said.

## The posted video

| Layout | File | sha256 |
|---|---|---|
| Landscape 1920x1080, 2:28 | rec-26-v1.0-L.mp4 | 9e95bb0a2c5e249f3927d1b6b1766f26586888f53cb1f537954beb5bd18f954b |
| Portrait 1080x1920, 2:28 | rec-26-v1.0-P.mp4 | 200d28016407182970893af3cfb3ce6509294881187faa35823605ac0b1876c1 |

Both layouts passed a three-pass text check (plain, lifted, dark-lifted, each frame padded) every 0.1 s, 1,479 frames per pass. The only word flagged was "draft", which is the article's own diagram label, "you send, it drafts"; the flagged stretches were looked at by eye and there is no draft stamp.

## What is here

provenance-manifest.json (68 files with sha256, stage, platform, generation id, IPTC source type; the five identities; what could not be signed), its detached signature by cl-2.services.video (signing sha256:3d03ba6a318e1bf7; check with `sgit pki verify provenance-manifest.json provenance-manifest.json.sig`), prov.json and graph.svg (W3C PROV), the Content Credentials specs for both layouts, and the public TEST certificates (on no trust list: valid but untrusted).

The credentialed copies are in vault 1xbx1xfl, recordings/rec-26-give-claude-its-own-account/work/v1.0/credentials/ (landscape sha256 312681ff2dbfe4dae4a3347134350350f8a049a385cae496276853fe9c3a8ddc; portrait sha256 c04947ee088f746727fbc3a070185316cbd839280d6bcf95edb548869a5ad080). The posted files carry no embedded credentials.

## What could not be signed, and why

Dinis's request and approval are his typed words, quoted verbatim, not signed with his own key. The source page carries no credentials of its own; its version is recorded. The containers have no device identity; times come from session records, and those marked "about" come from an editor's report. Processors are named by platform with an opaque id until Dinis decides on model names.
