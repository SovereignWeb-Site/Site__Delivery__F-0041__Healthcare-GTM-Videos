# rec-17 provenance

rec-17 is the video of Dinis Cruz's article [Software needs identities and grants too](https://newsroom.sgit.ai/articles/software-needs-a-grant-too.html) (SGit Newsroom, No. 697, 18 Dec 2026), the follow-on to rec-15. Recorded with its five identities from the brief on and signed after its final check, by cl-2.services.video@dinis on 19 Dec 2026, under Dinis's "Let's do this here on this account" (18 Dec).

![rec-17 as a provenance graph](graph.svg)

People and agents are solid; platforms (processors) are dashed; blue boxes are steps; yellow ovals are things made or said.

## The posted video

| Layout | File | sha256 |
|---|---|---|
| Landscape 1920x1080, 2:58 | rec-17-v1.0-L.mp4 | 436e4582d6005c68bba3f21ded596c96302348f9e9828bc70a4a3219eb2f3536 |
| Portrait 1080x1920, 2:58 | rec-17-v1.0-P.mp4 | e05f52cc9e8b96a2393c635b779c575f33a9dbaca0147bdd669b59c4840e4356 |

Both passed a three-pass text check (plain, lifted, dark-lifted) every 0.1 s, 1,784 frames per pass, with nothing flagged.

## What is here

As for rec-15: provenance-manifest.json (43 files with sha256, stage, platform, generation id, IPTC source type; the five identities; what could not be signed), its detached signature by cl-2.services.video (signing sha256:3d03ba6a318e1bf7; check with `sgit pki verify provenance-manifest.json provenance-manifest.json.sig`), prov.json and graph.svg (W3C PROV), the Content Credentials specs for both layouts, and the public TEST certificates (on no trust list: valid but untrusted).

The credentialed copies are in vault 1xbx1xfl, recordings/rec-17-software-needs-a-grant-too/work/v1.0/credentials/ (landscape sha256 969cc64c582137f7fd52013794309b1ba1d467554e78392b1f797dc085369062; portrait sha256 1627a16e2da2637fe46305257068bef01692726d6947fb93f6ed48345d4fee17). The posted files carry no embedded credentials.

## What could not be signed, and why

Dinis's request and approval are his typed words, quoted verbatim, not signed with his own key. The article's illustrations carry no credentials of their own; they are recorded by hash. The containers have no device identity; times come from session records. Processors are named by platform with an opaque id until Dinis decides on model names.
