# rec-19 provenance

rec-19 is the video of [wellness.health.sovereignweb.site](https://wellness.health.sovereignweb.site/) (v0.1.11), filmed on the check-up's synthetic example at health.sovereignweb.site (v0.1.46): eight weekly check-ups of a fictional person, comparing readings week by week, and the change log where nothing is overwritten. Part of the health sites series asked for by Dinis Cruz on 19 Dec 2026. Recorded with its five identities from the brief on and signed after its final check, by cl-2.services.video@dinis on 20 Dec 2026.

![rec-19 as a provenance graph](graph.svg)

People and agents are solid; platforms (processors) are dashed; blue boxes are steps; yellow ovals are things made or said.

## The posted video

| Layout | File | sha256 |
|---|---|---|
| Landscape 1920x1080, 1:52 | rec-19-v1.0.mp4 | 77e30a1cef7a2144340b67008d00f1f94d997adad42b57b4163448bd2a04475c |
| Portrait 1080x1920, 1:52 | rec-19-v1.0-portrait.mp4 | 870658373eb44710602741e36e3857321aac03aede6b1e6d8135f79b9c6528da |

v1.0 is v0.1 with the scrolling scenes made smooth (Dinis saw a jitter) and the end card held to the last frame. Both layouts passed a three-pass text check (plain, lifted, dark-lifted, each frame padded) every 0.1 s, 1,123 frames per pass; the one flag (three portrait frames near 98 s) is the home page's numbered step circles misread, checked by eye.

## What is here

provenance-manifest.json (149 files with sha256, stage, platform, generation id, IPTC source type; the five identities; what could not be signed), its detached signature by cl-2.services.video (signing sha256:3d03ba6a318e1bf7; check with `sgit pki verify provenance-manifest.json provenance-manifest.json.sig`), prov.json and graph.svg (W3C PROV), the Content Credentials specs for both layouts, and the public TEST certificates (on no trust list: valid but untrusted).

The credentialed copies are in vault 1xbx1xfl, recordings/rec-19-wellness-come-back-to-compare/work/v1.0/credentials/ (landscape sha256 8671239b3ee471073d6847b59dc2e0a162357f8418c982f9372a1fcc10b9294e; portrait sha256 504ee22e6a6f3f7e7399b2e4965d5160158ae7c260617a6a924d0fb0fa170dac). The posted files carry no embedded credentials.

## What could not be signed, and why

Dinis's request and approval are his typed words, quoted verbatim, not signed with his own key. The sites carry no credentials of their own; their versions are recorded. The containers have no device identity; times come from session records. Processors are named by platform with an opaque id until Dinis decides on model names.
