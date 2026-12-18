# rec-17 script v0.2: Software needs identities and grants too

Editor: cl-2.services.video-editor-5@dinis (generation 2, https://claude.ai/code/session_01Kw9UwFggkh1P7yVw1CmBh9), for cl-2.services.video@dinis. Brief: Site__Agent__Studio dev ed2909a. Basis: Dinis Cruz in cl-2.services.video's session, 18 Dec 2026: "Amazing, now I think we already have an agent here perfect to create a video for this follow on  article https://newsroom.sgit.ai/articles/software-needs-a-grant-too.html" (relayed verbatim).

Fact check: v0.1 approved by cl-2.services.video, 18 Dec 2026 about 19:40 UTC, with two changes (V12 "In December 2026" for the article's "this month", dated by the article's 18 Dec 2026; V15 keeps "without permission"), made here.

Source, the only source of facts: https://newsroom.sgit.ai/articles/software-needs-a-grant-too.md (Article No. 697, 18 Dec 2026, by Dinis Cruz, article v1.0.0), fetched 18 Dec 2026 19:38 UTC, sha256 47c53e8e2230e433fc6f47b63de7c82ce0a42cbb385f93e0d99d9d8b0346e816 (identical to the vault copy; html twin 089f7d83bd6f1527...). L = line number in that .md file. In voice lines, text in "double quotes" is word for word.

Voice: ElevenLabs "Ian", as rec-15. Third person; Dinis's words quoted or attributed. 358 voice words in 22 lines. No faces, no logos, no screenshots; xkcd 1200 in words only; the Docker reading labelled as opinion.

## 1. Cold open
V01 Everything we now say about agents applies, one to one, to ordinary software.
  L19 ("The same model, one-to-one"); L33 ("Take "agent" out of those sentences and put "software" in. Nothing breaks").
V02 Reach is everything it could touch. The grant is what it may do now, here, for this person.
  L19 ("reach (everything it could touch) ... the grant (what it may do now, here, for this person)").
Screen: every program in its own room (si-n-desktop, caption L25, made with an image model). Name card: "Dinis Cruz, SGit Newsroom, Article No. 697, 18 Dec 2026".

## Intro slide (no voice, about 4 s)
For people who build, run or secure software, and anyone giving agents access. What it shows: reach and grant for software; several identities; carrying identity down; the GitHub example; the desktop; why Docker did not fix it; why now; what to do. Chapters with times.

## 2. Reach and grant, for software
V03 The same command can run two ways: with everything the account can touch, or with the grant for the job.
  L29 ("The same command run two ways: with everything the account can touch, or with the grant for the job").
V04 In 1975, Jerome Saltzer and Michael Schroeder said every program should run with only the privileges the job needs.
  L35 ("every program and every user should run with only the privileges needed to complete the job").
V05 "Primarily, this principle limits the damage that can result from an accident or error."
  L35, verbatim. Held 4 s or more.
Screen: si-reach (caption L29), drawn in.

## 3. Several identities, not one
V06 Today, a service account often holds every permission any feature has ever needed.
  L39 ("A service account holds every permission any feature has ever needed"); "often" from "A great deal of software today".
V07 The better model gives software several identities, by role: the part that reads, the part that writes, the part that talks to billing.
  L41, verbatim.
Card: "OWASP Non-Human Identities Top 10, 2025: 'Overprivileged NHI' is number five, next to 'Long-Lived Secrets', 'Environment Isolation' and 'NHI Reuse'." (L41.)
V08 In 1988, Norm Hardy called it the confused deputy: a compiler that "serves two masters", with "no way to keep them apart."
  L43 ("The Confused Deputy"; "The compiler serves two masters ... It has no way to keep them apart").
Card: "Tymshare: a compiler allowed to write its own statistics file was asked to write debug output to a file that happened to be the billing file. 'The billing information was lost.'" (L43.)

## 4. Carry the identity all the way down
V09 Identity should travel: the server should know both who asked and which software is acting.
  L21 ("Identity should travel. When an app calls a server on my behalf, the server should know both who I am and which software is acting"), shortened and put in the third person.
V10 Impersonation hides the software; delegation keeps both identities on every hop.
  L49, verbatim.
Screen: si-prop (caption L49). Card: "OAuth 2.0 Token Exchange, RFC 8693 (January 2020): impersonation, A 'is indistinguishable from B'; delegation, 'any actions taken are being taken by A representing B'. Its 'act' claim records the acting party." (L56.)
V11 The token should say "this app, acting for this person, for this task", and each hop can narrow the grant, never widen it.
  L60 ("the token that reaches the storage says "this app, acting for this person, for this task", and each hop can narrow the grant but never widen it").
Screen: the courier with the sealed badge (si-n-courier, caption L62).

## 5. The GitHub example (told exactly as the article tells it; no screenshots, no logos)
V12 In December 2026, at Black Hat Europe, a talk showed how one git push gave remote code execution on GitHub.com. GitHub fixed it quickly.
  L66 ("At Black Hat Europe this month, a talk showed how one git push gave remote code execution on GitHub.com"; "GitHub fixed it quickly").
V13 Dinis's question: why did the process handling that push have access to anyone else's repositories at all?
  L68 ("why did the process handling my push have access to anyone else's repositories at all?").
Card (text only): "One git push, storage nodes that each held repositories from many other users and organisations. The person's identity was dropped at the gate. The alternative he wants for a server-side sgit: a container per signed-in user, holding only the keys that user needs at that moment." (L66, L68.)

## 6. And on the desktop
V14 On a laptop, everything you run is you. A note-taking app can read your SSH keys.
  L72 ("On my laptop, everything I run is me. A note-taking app can read my SSH keys"), second person.
V15 In xkcd 1200, a thief with a logged-in laptop can read the email, but cannot install drivers without permission.
  L74, in words only; the comic is not shown.
V16 Phones, macOS, Flatpak, Qubes, Capsicum and WebAssembly all have grant models. None is the default.
  L78 to L85 ("Each of these is a grant model. None is the default for the programs a typical person runs on a laptop").
Card: the six, one line each, with the article's quoted phrase for each (L79 to L84).

## 7. Why Docker didn't fix it
V17 When Dinis first saw Docker, in 2013, he thought: finally, we can get operating systems under control.
  L91 ("When I first saw Docker, I thought: finally, we can get operating systems under control"); 2013 from L89 and L91.
V18 Containers won on servers. The desktop built from containers did not arrive. In his reading, which is opinion, one reason is money.
  L95 ("Containers won on servers ... The desktop built from containers did not arrive. My reading, which is opinion and not a finding ... One reason is money").
Screen: si-time (caption L89), then si-n-container (caption L97). Card: "PyCon US, 15 March 2013: Solomon Hykes, 'The future of Linux Containers'. LinuxKit, April 2017. CoreOS Container Linux: end of life 26 May 2020. Opinion, not a finding: a secure desktop is something people expect to be free." (L91, L93, L95.)

## 8. Why now
V19 "Overprivileged software was everyone's background risk and nobody's incident."
  L101, verbatim. Held 4 s or more.
V20 Agents change that. The containment we build for agents is the containment software always needed.
  L103 ("Agents change that"; "The containment we build for agents ... is the containment software always needed").

## 9. What to do now
V21 Six things to do now.
  L107 to L114.
Card (held still): "1. For each service account, ask what it can reach and what it needs. The gap is the risk. 2. Split identities by role. 3. Use delegation, not impersonation, and give workloads their own identities. 4. Log both identities on every action. 5. On desktops, prefer sandboxed packages. 6. Write the behaviour policy first." (L109 to L114.)

## 10. Close
V22 Read the whole argument in the SGit Newsroom.
  L156 (Article No. 697). The card adds: "It follows Five identities for media provenance" (rec-15, Article No. 695).
Card: newsroom.sgit.ai/articles/software-needs-a-grant-too.html, "Software needs identities and grants too", Dinis Cruz, 18 Dec 2026, Article No. 697.

## Credits and end card
As rec-15: credits graph, then the end card "This video's own provenance" with the delivery repository and videos/rec-17-software-needs-a-grant-too/provenance.

## This video's own five identities
Recorded in provenance.md as it is made, as rec-15: world (IPTC term per ingredient), actors, devices (the render container), processors by platform with ids (p-el-tts, p-el-music, p-newsroom-img, p-render, p-encode, p-ocr, p-claude), time, and every ingredient's hash.
