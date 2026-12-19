# rec-18 provenance

rec-18 is the video of [health.sovereignweb.site](https://health.sovereignweb.site/) (v0.1.46): a body you can touch (Digital Me), the body map and the 0 to 10 check-in, with fictional examples only. It is the first of the health sites series, asked for by Dinis Cruz on 19 Dec 2026. Recorded with its five identities from the brief on and signed after its final check, by cl-2.services.video@dinis on 19 Dec 2026.

![rec-18 as a provenance graph](graph.svg)

People and agents are solid; platforms (processors) are dashed; blue boxes are steps; yellow ovals are things made or said.

## The posted video

| Layout | File | sha256 |
|---|---|---|
| Landscape 1920x1080, 1:32 | rec-18-v1.1.mp4 | 33e107432f10ccea1100a788419c5c5cb3d1abae36d79abee5ab85408ccd410c |
| Portrait 1080x1920, 1:32 | rec-18-v1.1-portrait.mp4 | 271e2984187485f321b995a4e2cf8f6f1245574ad183ae74e3d9cca18cc1c949 |

v1.1 is v1.0 with the credits card corrected (it carried a title left over from rec-16); v1.0 was never posted. Both layouts passed a three-pass text check (plain, lifted, dark-lifted, each frame padded) every 0.1 s, 923 frames per pass, with nothing flagged but the site's own "Draft" rating label.

## What is here

provenance-manifest.json (100 files with sha256, stage, platform, generation id, IPTC source type; the five identities; what could not be signed), its detached signature by cl-2.services.video (signing sha256:3d03ba6a318e1bf7; check with `sgit pki verify provenance-manifest.json provenance-manifest.json.sig`), prov.json and graph.svg (W3C PROV), the Content Credentials specs for both layouts, and the public TEST certificates (on no trust list: valid but untrusted).

The credentialed copies are in vault 1xbx1xfl, recordings/rec-18-health-digital-me/work/v1.1/credentials/ (landscape sha256 3a315e58760dec91472fe0f63b95197d813e94b0793ad220a613f3a9b8e26446; portrait sha256 9ff5ee7e5712e8b66992da416321d502886dbfaf6783704da998a050fc72c2dd). The posted files carry no embedded credentials.

## What could not be signed, and why

Dinis's request and approval are his typed words, quoted verbatim, not signed with his own key. The site carries no credentials of its own; its version is recorded. The containers have no device identity; times come from session records, and two are marked "about" because they come from an editor's report. Processors are named by platform with an opaque id until Dinis decides on model names.
