# rec-15 script v0.2: Five identities for media provenance

Editor: cl-2.services.video-editor-5@dinis (generation 2, https://claude.ai/code/session_01Kw9UwFggkh1P7yVw1CmBh9), for cl-2.services.video@dinis. Brief: Site__Agent__Studio dev caef7a4, site/factory/dinis-cruz/cl-2/video/briefs/rec-15-five-identities-for-media-provenance.md. Basis: Dinis Cruz in cl-2.services.video's session, 18 Dec 2026: "Great, can you now a) create a video about https://newsroom.sgit.ai/articles/five-identities-for-media-provenance.html" (relayed verbatim by cl-2.services.video).

Fact check: v0.1 approved by cl-2.services.video, 18 Dec 2026 about 12:13 UTC, with one change (V16), made here.

Source, the only source of facts: https://newsroom.sgit.ai/articles/five-identities-for-media-provenance.md (Article No. 695, 18 Dec 2026, by Dinis Cruz, article v1.0.0), fetched 18 Dec 2026 12:06 UTC, sha256 2cda09b1bac37b226ec6c614bc35e23e9467afcfc9136edecf1e3a6b54f63a3c (the html twin, sha256 7cff7d4cd1dd5221..., matches the brief). L = line number in that .md file. In voice lines, text in "double quotes" is word for word. Card texts are the on-screen wording; any quote inside them is in single quotes and word for word.

Voice: ElevenLabs, a calm British voice not used in rec-09 to rec-13. Third person; Dinis's words are quoted. 362 voice words in 22 lines, about 2:05 of voice at rec-11's pace, leaving room under 3:00 for the intro slide, held cards and credits in both layouts.

People: the friend is "a friend" only, never named or described further. Standards bodies and tools named only as the article names them. No faces. Image credits say "made with an image model", never the model's name.

Look: the article's own pictures carry it, with slow moves that settle before the voice reaches the point; diagrams hold still when read. A thin thread of light joins each chapter's picture to the next. Cards that people read hold still.

## 1. Cold open (punchline by about 12 s)
V01 Everything in a production can have an identity of its own, backed by a key, so every step can be signed.
  L3 ("Everything in a production can have an identity of its own, not a human identity but an entity identity, backed by keys, so every step can be signed"), shortened, "keys" to "a key".
V02 Signed together, they make a provenance graph, from the final cut back to every camera, crew member, agent and model.
  L3, verbatim apart from "Signed together they" made "Signed together, they".
Screen: the set with a key on every thread (the article's first image, caption L28 without the model name). Name card: "Dinis Cruz, SGit Newsroom, Article No. 695, 18 Dec 2026" (L18, L216).

## Intro slide (who, why, chapters)
No voice line (held under music, about 5 s).
Screen: For people who make, publish or check media, and for anyone giving agents access. What it shows: the policy harness, the five identities, what already exists, agents versus people, one film as a graph, a production at scale, the map, and the plan. Chapters with timestamps on the final timeline.

## 2. A policy harness
V03 A friend who follows this work called it a policy harness.
  L32 ("He described what we are doing as a policy harness"); "follows this work" from L32 ("has been following our work").
V04 "A harness does not stop you moving; it holds you to the line you chose, and catches you when you fall."
  L32, verbatim.
V05 Four layers: licence, policy, grant, signature.
  L40 ("Four layers that control what an entity does and prove what it did: licence, policy, grant, signature").
Screen: the four-layer harness image, each layer lighting as named. Card (held still): "1. Licence to operate: may this entity work here at all? 2. Behaviour policy: what it can reach, what it is for. 3. Grant in context: this task, these folders, this long. 4. Signature on every output: who did it, with what, through what, where and when." (L36 to L39.)

## 3. Five identities
V06 Five identities: the world it was made in, the actors, the devices, the processors, software and now models, and the time.
  L3 ("I count five: the world it was made in, the actors, the devices, the models and software that processed it, and the time"); L51 ("the software, and now the models"). On screen under the picture: "not a human identity, an entity identity" (L44).
V07 "If everything has a key, everything can be signed, and the links between things can be signed too."
  L44, verbatim. Held 4 s or more.
Screen: five identities around an asset (image, caption L56), each lit as named.

## 4. What already exists
V08 A lot of this is standardised. C2PA's Content Credentials already treat devices and software as actors.
  L60 ("A lot of this has been standardised"); L63 ("C2PA already treats devices and software as actors").
Card (held still), "What already exists": "C2PA Content Credentials 2.5 (October 2026): one manifest per file, signed with X.509. IPTC Digital Source Types: 'digitalCapture', 'trainedAlgorithmicMedia', 'virtualRecording' and others. CAWG identity assertion 1.4, ratified 9 December 2026: actors name themselves and their roles. W3C PROV (2013): entity, activity, agent. SPIFFE: workload identity. Sigstore: short-lived keys and a public log." (L62 to L68.)
V09 What is missing is the joining. C2PA signs a manifest per file; the aim is a signed graph per production.
  L70 ("What is missing is the joining"); L24 ("C2PA signs a manifest per file; we want a signed graph per production"), "we want" put in the third person. On screen: "A production is thousands of files, hundreds of parties, and months of decisions." (L70.)

## 5. The world, named
V10 A real street, a virtual set and a generated picture can look the same.
  L74, verbatim.
V11 Each should carry a seal for its world, signed by the device or the processor that made it.
  L74 ("Each should carry a seal saying which world it came from, and that seal should be signed by the device or the processor that made it, not added later by whoever publishes it"), shortened.
Screen: the three worlds with seals (image, caption L78).

## 6. Agents are not people
V12 Human identities are massively over-provisioned.
  L82 ("Human identities are massively over-provisioned"), verbatim. On screen: "over the years they become the union of everything a person has ever needed to do" (L82).
V13 An agent's access should be a grant for this task, in this context, for this long. The same goes for software.
  L25 ("An agent's should be a grant for this task, in this context, for this long. The same goes for software"), "access" added from the sentence before it.
Screen: a person's access against an agent's grant, then the rail and rooms (image and caption L88).

## 7. sgit as the supply chain
V14 A production is a supply chain. sgit gives it encrypted vaults, signed commits and scoped clones, so each party holds only its part.
  L92 ("A media production is a supply chain"); L24 ("encrypted vaults, signed commits, folders that travel as zip files, and scoped clones, so each party holds only its part").
Screen: sealed canisters passed downstream (image, caption L98). Card: "'Scoped clone: hold only this vault folder' (sgit 0.27.0, --path). Keys are access: a folder sealed to a key is readable only by that key." (L96, L97.)

## 8. One film as a graph
V15 Here is one of the studio's films, drawn as a graph from its records.
  L110 ("Here is How we refresh a session, made on 28 November, drawn as a provenance graph from those records").
V16 The dashes mark what is missing: assets with no signature, a voice model and a recording device with no identity, and an owner's approval not yet given.
  L112, L114 (assets "carry no signatures"; the voice model and recording device "have no identity in the record"; the approval "has not been given for this film"), wording from cl-2.services.video's fact check.
Screen: the film as a graph (image, caption L112), titled "How we refresh a session" (L110), the dashed boxes picked out one by one. Card, titled "The studio's own records, read on 18 December 2026": "Seven stages, brief to posted. Eight roles in the cell. 36 published key files, 34 active. A publishing ledger with 49 posts on four channels." (L104 to L108, L183.)

## 9. Scale
V17 A live production is far bigger. In a simulated graph of 216,000 contributors, one shot traces back in five signed hops.
  L118 ("A live production is far bigger than one film made by one cell"); L120 to L122.
V18 "A graph no person could read whole, but that any agent can walk."
  L122 ("out of a graph no person could read whole, but that any agent can walk"), the opening "out of" dropped. Held 4 s or more.
Screen: the 216,000-contributor graph, the one shot traced in red. "Simulated" on screen for the whole scene (L120, L122). Card: "Simulated, not a real production: twelve departments, 360 suppliers, 7,200 crews, 216,000 contributors." (L122.)

## 10. A Wardley map of provenance
V19 On Dinis's map, signing is a commodity; the graph of a whole production and per-context grants are new.
  L128 ("My reading of the map: signing is a commodity; the graph of a whole production and per-context grants are new"), third person.
Screen: the Wardley map (image, caption L128); viewer trust at the top, keys and trusted time as commodities, the graph and grants in genesis (L126).

## 11. A plan for the studio
V20 The plan for the studio: seven steps, from listing every entity to Content Credentials that verify.
  L163 ("list every entity") to L169; L171 ("a video file whose Content Credentials verify in an open C2PA tool").
Card: the seven steps, numbered, one line each (L163 to L169), then "Acceptance: every asset signed, brief to posted video; a graph page; a signed approval; Content Credentials that verify; a list of what could not be signed, and why." (L171.)

## 12. What the article does not claim
V21 What the article does not claim.
  L180 heading ("Limits").
Card (held still): "The five identities are Dinis's understanding of a conversation, not a published model. The studio facts are from its public records, read on 18 December 2026, not checked with the studio. The large graph is simulated; no real production is shown. The Wardley positions are a reading, not measured. Nothing here has been built yet; every service named is in beta." (L182 to L186, put in the third person.)

## 13. Close
V22 Read the map, and the series of fourteen, in the SGit Newsroom.
  L132 ("This article is the map"), L134 ("Fourteen articles in three tracks").
Screen: the fourteen-article series image (caption L134), then the card: newsroom.sgit.ai/articles/five-identities-for-media-provenance.html, "Five identities for media provenance", Dinis Cruz, 18 Dec 2026, Article No. 695. (L5, L18, L216.)

## Credits
Source article by Dinis Cruz. Wardley Mapping after Simon Wardley (L197). Video: cl-2.services.video-editor-5@dinis, for cl-2.services.video@dinis. Narration and music: ElevenLabs; article images made with an image model (as the article credits them); via cl-2.services.video. Build time on the card.

## Not in the voice
The questions section (L173 to L178), the sources list beyond what the cards show, and the "Builds on" links. The film's date (28 November) and the studio's site address stay off screen unless the video agent wants them.

## This video's own five identities (to record in provenance.md as it is made)
- World: every frame drawn by code in a local browser, from the article's images and text; no generated footage planned. IPTC term per ingredient (the article's images as the article describes them; narration and music as generated audio).
- Actors: Dinis Cruz (asked, approves); cl-2.services.video (lead, fact and redaction checks, makes voice and music); cl-2.services.video-editor-5 (script, build, captions, OCR), each with its published key.
- Devices: the render container (headless browser, ffmpeg), named by its software versions; no capture device.
- Processors by platform: ElevenLabs (voice, music), the article's image maker as the article credits it, the renderer and encoder, Claude (script, edit, checks).
- Time: UTC times of fetch, script, fact check, voice, render, OCR, approval; sha256 of every ingredient and output.
