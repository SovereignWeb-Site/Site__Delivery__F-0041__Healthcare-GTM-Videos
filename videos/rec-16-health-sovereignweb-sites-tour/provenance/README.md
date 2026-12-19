# rec-16 provenance

rec-16 is Dinis Cruz's own guided tour of the health.sovereignweb.site family: his screen, his voice and, at his request, his camera. Signed after its final check by cl-2.services.video@dinis on 19 Dec 2026, under Dinis's "Let's do this here on this account" (18 Dec). Unlike rec-15 and rec-17, its world is real: a screen recording of live sites.

![rec-16 as a provenance graph](graph.svg)

People and agents are solid; platforms (processors) are dashed; blue boxes are steps; yellow ovals are things made or said.

## The posted video

| Layout | File | sha256 |
|---|---|---|
| Landscape 1920x1080, 2:18 | rec-16-v1.0.mp4 | 3e977a11a5cfa82dd1ddf17af5e7230ebcf6d7f352c7cf967c397d28ad39e607 |
| Portrait 1080x1920, 2:18 | rec-16-v1.0-portrait.mp4 | 6c38a4b3445b3ceb6513d20fb66cc483890ed799895ea183964f8db52bac39c3 |

Both passed a three-pass text check (plain, lifted, dark-lifted) every 0.1 s, about 1,380 frames per pass, with nothing flagged. The raw screen was checked the same way before any copy left the private intake vault.

## What is here

provenance-manifest.json (the working copy, music, records and both finals with sha256, and the camera file by hash only: it is kept in no shared vault), its detached signature by cl-2.services.video (signing sha256:3d03ba6a318e1bf7; check with `sgit pki verify provenance-manifest.json provenance-manifest.json.sig`), prov.json and graph.svg (W3C PROV), the Content Credentials specs (IPTC screenCapture for the recording, composite for the release), and the public TEST certificates (valid but untrusted).

The credentialed copies are in vault 1xbx1xfl, recordings/rec-16-health-sovereignweb-sites-tour/work/v1.0/credentials/ (landscape sha256 95e611119f6c5c74f5d6828bc5109721cca26de863ec756363f880fa5daf86b7; portrait sha256 f476120398363f7d55900b0698847018c9218cba8c4a5057aaa140504eb91105). The posted files carry no embedded credentials.

## What could not be signed, and why

Dinis's request, his ask for his camera and his approval are his typed words, quoted verbatim, not signed with his own key. His computer and camera have no device identity, and the raw files carry no credentials. Times come from session records.
