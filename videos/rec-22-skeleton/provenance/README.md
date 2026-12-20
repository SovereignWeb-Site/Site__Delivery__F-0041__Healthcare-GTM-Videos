# rec-22 provenance

rec-22 is the video of [skeleton.health.sovereignweb.site](https://skeleton.health.sovereignweb.site/) (v0.1.32): one walking stride from Digital Me down to the bones and the left ankle, the spine and lumbar views, the motion atlas and the padel experiment. Part of the health sites series; Dinis Cruz asked for the single-site videos on 19 Dec 2026. Recorded with its five identities from the brief on and signed after its final check, by cl-2.services.video@dinis on 20 Dec 2026.

![rec-22 as a provenance graph](graph.svg)

People and agents are solid; platforms (processors) are dashed; blue boxes are steps; yellow ovals are things made or said.

## The posted video

| Layout | File | sha256 |
|---|---|---|
| Landscape 1920x1080, 1:44 | rec-22-v1.0.mp4 | 524239ff14e674d3b8880415e0549fb745318552a68b0daef177684a52734f80 |
| Portrait 1080x1920, 1:44 | rec-22-v1.0-portrait.mp4 | 6cc6824dc94e0ff2ca2e167efadde341fd020d6005f20e3872a821b3acc04060 |

Both layouts passed a three-pass text check (plain, lifted, dark-lifted, each frame padded) every 0.1 s, 1,044 frames per pass; the only flags are the site's own "Pause @ 0.2s" control.

Material shown from the site and credited on the end card: BodyParts3D (The Database Center for Life Science, CC BY 4.0); motion capture from mocap.cs.cmu.edu (created with funding from NSF EIA-0196217). The site itself credits its builder as "a ChatGPT agent".

## What is here

provenance-manifest.json (85 files with sha256, stage, platform, generation id, IPTC source type; the five identities; what could not be signed), its detached signature by cl-2.services.video (signing sha256:3d03ba6a318e1bf7; check with `sgit pki verify provenance-manifest.json provenance-manifest.json.sig`), prov.json and graph.svg (W3C PROV), the Content Credentials specs for both layouts, and the public TEST certificates (on no trust list: valid but untrusted).

The credentialed copies are in vault 1xbx1xfl, recordings/rec-22-skeleton/work/v1.0/credentials/ (landscape sha256 c4ae824c28e624b729698c45d627f2fa0fa35e154e67431353e6a3a32917a14b; portrait sha256 1ce68bb44700b93b6b76d5631a4a806b37d21e5ae3eb6dcb9aa8f5dd9be1c8b2). The posted files carry no embedded credentials.

## What could not be signed, and why

Dinis's request and approval are his typed words, quoted verbatim, not signed with his own key. The site carries no credentials of its own; its version is recorded. The containers have no device identity; times come from session records, and two are marked "about" because they come from the editor's report. Processors are named by platform with an opaque id until Dinis decides on model names.
