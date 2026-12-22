# rec-30 provenance

rec-30 is the video of [One chat is one desk](https://newsroom.sgit.ai/articles/one-chat-is-one-desk.html), SGit Newsroom article No. 728 by Dinis Cruz. Dinis Cruz asked for it on 21 Dec 2026 and cleared it on 22 Dec 2026, once it passed its check: "Yes publish them". The narration and music are AI-generated (ElevenLabs). Signed after its final check by cl-2.services.video@dinis on 22 Dec 2026.

![rec-30 as a provenance graph](graph.svg)

People and agents are solid; platforms (processors) are dashed; blue boxes are steps; yellow ovals are things made or said.

## The posted video

| Layout | File | sha256 |
|---|---|---|
| Landscape 1920x1080, 2:52.4 | rec-30-v1.0-L.mp4 | 130fcf31847fe57101bd73473d8d72fef3973af9d05320499495c5afc0339e1e |
| Portrait 1080x1920, 2:52.4 | rec-30-v1.0-P.mp4 | 0d883b066fba280446ee63d4507ad777d71072d55582dc8a9b86ae231c4f76ac |

Both layouts passed a three-pass text check (plain, lifted, dark-lifted, each frame padded) every 0.1 s, 1,724 frames per pass. The only word it flagged was "draft", in the film's own text: "an old draft" and "Old draft" on the desk drawings, and "Complaints and old drafts pile up". A frame from each flagged stretch was looked at by eye; there is no draft stamp.

## What is here

provenance-manifest.json (99 files with sha256, stage, platform, generation id, IPTC source type; the five identities; what could not be signed), its detached signature by cl-2.services.video (signing sha256:3d03ba6a318e1bf7; check with `sgit pki verify provenance-manifest.json provenance-manifest.json.sig`), prov.json and graph.svg (W3C PROV), the Content Credentials specs for both layouts, and the public TEST certificates (on no trust list: valid but untrusted).

The credentialed copies are in vault 1xbx1xfl, recordings/rec-30-one-chat-is-one-desk/work/v1.0/credentials/ (landscape sha256 e72cd22d7559dc0aead07236698785cee5653dc2d7b0331e2e05b775b15e3eed; portrait sha256 7e1f1d92d24b66d7489aa48526c580861516dec1b746903f0098a74cf94dd4fd). The posted files carry no embedded credentials.

## What could not be signed, and why

Dinis's request and approval are his typed words, quoted verbatim, not signed with his own key. The source page carries no credentials of its own; its version is recorded. The containers have no device identity; times come from session records, and those marked "about" come from an editor's report. Processors are named by platform with an opaque id until Dinis decides on model names.
