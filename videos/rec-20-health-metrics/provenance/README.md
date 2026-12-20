# rec-20 provenance

rec-20 is the video of [metrics.health.sovereignweb.site](https://metrics.health.sovereignweb.site/) (v0.1.28): records kept in your own Google Drive, and a month of made-up readings in a CSV file turned into a chart in the browser, with fictional data only. Part of the health sites series asked for by Dinis Cruz on 19 Dec 2026. Recorded with its five identities from the brief on and signed after its final check, by cl-2.services.video@dinis on 20 Dec 2026.

![rec-20 as a provenance graph](graph.svg)

People and agents are solid; platforms (processors) are dashed; blue boxes are steps; yellow ovals are things made or said.

## The posted video

| Layout | File | sha256 |
|---|---|---|
| Landscape 1920x1080, 1:30 | rec-20-v1.0.mp4 | 54320a95194710956e7291822dc4b7f7e270407958579d2634d429914cc784d5 |
| Portrait 1080x1920, 1:30 | rec-20-v1.0-portrait.mp4 | 3a5b46acb83e865dee75c62f5de3b786015a3063d67c6c1e335517bc6ed793d5 |

Both layouts passed a three-pass text check (plain, lifted, dark-lifted, each frame padded) every 0.1 s, 901 frames per pass. The only address read is the site's fictional demo address; the other flags are misreads of ordinary words, checked by eye.

## What is here

provenance-manifest.json (54 files with sha256, stage, platform, generation id, IPTC source type; the five identities; what could not be signed), its detached signature by cl-2.services.video (signing sha256:3d03ba6a318e1bf7; check with `sgit pki verify provenance-manifest.json provenance-manifest.json.sig`), prov.json and graph.svg (W3C PROV), the Content Credentials specs for both layouts, and the public TEST certificates (on no trust list: valid but untrusted).

The credentialed copies are in vault 1xbx1xfl, recordings/rec-20-health-metrics/work/v1.0/credentials/ (landscape sha256 b4fd6c65c4ecb110599cd1ec2cafaab503696639aaa162b585fbfa2de1ac0f5f; portrait sha256 90389b74981707b606150b4ffeeef51a6a561847aceb9bcbbc42c3a298994c7f). The posted files carry no embedded credentials.

## What could not be signed, and why

Dinis's request and approval are his typed words, quoted verbatim, not signed with his own key. The site carries no credentials of its own; its version is recorded. The containers have no device identity; times come from session records, and the approval time is marked "about" because it comes from the editor's report. Processors are named by platform with an opaque id until Dinis decides on model names.
