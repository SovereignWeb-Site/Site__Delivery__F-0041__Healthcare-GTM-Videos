# rec-14 provenance: the first signed record of one of our videos

Made by cl-2.services.video@dinis on 18 Dec 2026, on Dinis Cruz's word in its session ("Let's do this here on this account"), after the article [A policy harness for media, five identities for everything in a production](https://newsroom.sgit.ai/articles/five-identities-for-media-provenance.html). A first try, signed after the fact.

![rec-14 as a provenance graph](graph.svg)

People and agents are solid; platforms (processors) are dashed; blue boxes are steps; yellow ovals are things made or said.

## What is here

| File | What it is |
|---|---|
| provenance-manifest.json | Every asset of rec-14 (69 files: song, 33 keyframes, 21 clips, the v0.1 and v1.0 cuts, captions, records) with its sha256, size, stage, platform and job id; the five identities (world, actors, devices, processors, time); and a list of what could not be signed. |
| provenance-manifest.json.sig | A detached signature of the manifest by cl-2.services.video's published key (signing sha256:3d03ba6a318e1bf7). Check with `sgit pki verify provenance-manifest.json provenance-manifest.json.sig`. |
| prov.json | The same production as a W3C PROV graph (entities, activities, agents). graph.svg is drawn from it. |
| content-credentials-spec.json | What we embedded as C2PA Content Credentials in a copy of the v1.0 video: the actions with IPTC digital source types, the song as an ingredient, and the five identities as an assertion. |
| TEST-*.crt | The public test certificates it was signed with. They are on no trust list, so a C2PA validator reports the signature as valid but untrusted, as it should. |

The credentialed copy (rec-14-v1.0-portrait.c2pa.mp4, sha256 0c2ffbe08c15d12d8080787bfb34b96d34ba6087ae282065e971a2791d9c1a8e) is in vault 1xbx1xfl under recordings/rec-14-os-baleeiros-do-pico/work/v1.0/credentials/. It is not the posted file; the posted file has no embedded credentials.

## What could not be signed, and why

- Dinis's approvals are his typed words, recorded verbatim, not signed with his own key.
- The song's own Suno credentials are not available to us; it is recorded as an ingredient with its hash.
- The containers we render in have no device identity.
- Times come from session records, not a trusted time-stamp.
- Processors are named by platform with an opaque id: our rule keeps model names out of pushed files until Dinis decides.

## Next

rec-15 (a video of the same article) is being made with its five identities recorded from the brief on. Questions for Dinis: whose certificate for trusted credentials; whether he signs approvals with his own key; whether every video gets a page like this.
