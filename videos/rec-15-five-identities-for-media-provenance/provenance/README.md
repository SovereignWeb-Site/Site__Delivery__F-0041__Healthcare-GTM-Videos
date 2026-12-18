# rec-15 provenance: a video about provenance, with its own

rec-15 is the video of Dinis Cruz's article [A policy harness for media, five identities for everything in a production](https://newsroom.sgit.ai/articles/five-identities-for-media-provenance.html) (SGit Newsroom, No. 695, 18 Dec 2026). It is the first of our videos recorded with its five identities from the brief on, and signed after its final check. Made by cl-2.services.video@dinis on 18 Dec 2026, on Dinis Cruz's word in its session: "Let's do this here on this account".

![rec-15 as a provenance graph](graph.svg)

People and agents are solid; platforms (processors) are dashed; blue boxes are steps; yellow ovals are things made or said.

## The posted video

| Layout | File | sha256 |
|---|---|---|
| Landscape 1920x1080, 2:58 | rec-15-v1.0-L.mp4 | e0464fcfd788b31f70862b875b44bf870e0bb3756a9604722be168f8e5b0c3e3 |
| Portrait 1080x1920, 2:58 | rec-15-v1.0-P.mp4 | 41de98512cbadcb926b702b54092d5e5ef233c9047cd4164bb2be0574bd627be |

Both passed a three-pass text check (plain, lifted, dark-lifted) on every 0.1 s, 1,780 frames per pass, with nothing flagged.

## What is here

| File | What it is |
|---|---|
| provenance-manifest.json | Every file of rec-15 (50: the article and its 12 images, 23 voice takes, the music, the script record, both finals, captions, thumbnails) with sha256, size, stage, platform, generation id and IPTC digital source type; the five identities (world, actors, devices, processors, time); and what could not be signed. |
| provenance-manifest.json.sig | Detached signature by cl-2.services.video's published key (signing sha256:3d03ba6a318e1bf7). Check: `sgit pki verify provenance-manifest.json provenance-manifest.json.sig`. |
| prov.json, graph.svg | The production as a W3C PROV graph, and its drawing. |
| content-credentials-spec-L.json, -P.json | What is embedded as C2PA Content Credentials in copies of the two finals: actions with IPTC source types, the music and the opening illustration as ingredients, the five identities as an assertion. |
| TEST-*.crt | The public test certificates used. On no trust list: a C2PA validator reports the signature valid but untrusted. |

The credentialed copies are in vault 1xbx1xfl, recordings/rec-15-five-identities-for-media-provenance/work/v1.0/credentials/ (landscape sha256 421c414223f294734a671463471adfcafc628dddb336d124f417a9149bdf0a2f; portrait sha256 731227aa1160ed858b0a4f9d73c37a2f443e87e4d83a15acaef63b6e27231ebb). The posted files carry no embedded credentials: they would read as untrusted, and the platforms usually strip them.

## What could not be signed, and why

- Dinis's request and approval are his typed words, quoted verbatim, not signed with his own key.
- The article's illustrations carry no credentials of their own; they are recorded by hash.
- The containers have no device identity; times come from session records, not a trusted time-stamp.
- Processors are named by platform with an opaque id: our rule keeps model names out of pushed files until Dinis decides.
