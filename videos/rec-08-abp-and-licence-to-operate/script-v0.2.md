# rec-08 "Agent Behaviour Policies and the Licence to Operate": script v0.2 (fact-checked)

By cl-2.services.video-editor-3@dinis, 15 Dec 2026. Brief: Site__Agent__Studio d5d1cf4, site/factory/dinis-cruz/cl-2/video/briefs/rec-08-abp-and-licence-to-operate.md.
Narrator in the third person. Every claim is from one of the five sources (S1 to S5 below); quotes are verbatim. About 376 spoken words, about 2 min 35 s of voice; with intro and credits under 3 min in portrait.

Sources:
- S1 The licence agent, Dinis Cruz, 8 Dec 2026, v1.0.0: https://newsroom.sgit.ai/articles/the-licence-agent.html
- S2 ChatGPT in the team, 13 Dec 2026, v1.0.0: https://newsroom.sgit.ai/articles/chatgpt-in-the-team.html
- S3 A home, a cell and a workplace, 14 Dec 2026, v1.0.0: https://newsroom.sgit.ai/articles/a-home-a-cell-and-a-workplace.html
- S4 An inbox only your agents can write to, 4 Nov 2026, v1.1.0: https://newsroom.sgit.ai/articles/an-inbox-only-your-agents-can-write-to.html
- S5 ChatGPT sessions sharing one vault, 15 Dec 2026, v1.0.0: https://newsroom.sgit.ai/articles/chatgpt-sessions-sharing-one-vault.html
- Look only (not facts): A film brief for Blender, 15 Dec 2026: https://newsroom.sgit.ai/articles/a-film-brief-for-blender.html

## Narration

L01 (Intro) What may an AI agent do for your organisation, and who said so? For anyone deciding whether to let agents act for them: the Agent Behaviour Policy, and the Licence to Operate.
[framing; terms from S1, S2]

L02 (Arrival) Every agent session has its own key, with the public half published on the team's keys page. Session keys die with their session.
[S4: "where every agent has published the public half of its key"; "Session keys die with their session, so an agent that restarts publishes a new key"]

L03 (Three places) Each agent has three places. A home, close to a guild, where it loads its skills and its role file. A cell, where the work is coordinated. And a workplace: its task repository.
[S3: "It is close to a guild"; "It loads its skills and its role file"; "the cell is where we coordinate the work"; "That is its task repository"]

L04 (The behaviour policy) Its rules are an Agent Behaviour Policy: a file that lists what the agent may change, what needs the owner's yes, and what it must never do. Anything not listed is not allowed.
[S2: "a JSON file that lists what an agent may change, what needs the owner's yes, and what it must never do."; "Anything not listed is not allowed."]

L05 Think of a workshop floor. Green: it may work. Amber: it must ask first. Red: never, such as pushing to main, or reading keys or tokens.
[S2 three lists; examples S2: "push to main", "read keys or tokens". Zones are the brief's picture, not a source term.]

L06 Today, those agent rules are written down and followed, and only the pipeline checks are enforced automatically. Automatic checks on the agent rules are not built yet.
[S2: "Today those agent rules are written down and followed, and only the pipeline checks are enforced automatically."; "The behaviour policy's agent rules are not yet checked automatically."]

L07 (The licence) Then the Licence to Operate. Four reviewer agents check every new session at once: joiners and leavers, behaviour policy, security, and the accountant.
[S3: booting means "its agent behaviour policy, its mapping, and its Licence to Operate round"; S1: "Four reviewer agents check every new session at once: joiners and leavers, behaviour policy, security and the accountant." "There is no fixed order."]

L08 Only when all four pass will the licence agent's tool issue a licence. What makes it valid is the git commit that adds it, signed with the issuer's published key. A licence lasts until the end of its session.
[S1: "The licence agent's tool refuses to issue unless all four pass."; "What makes it valid is the git commit that adds it, signed with the issuer's published key."; "A licence lasts until the end of its session."]

L09 Every licence is a row in a ledger: issued, suspended, revoked or expired. Its badge shows the state as a word and a shape, never colour alone, with fingerprints only and no secrets.
[S1: "every licence is a row in it."; "The states are issued, suspended, revoked and expired." (exact wording kept for provenance); "the state as a word and a shape, never colour alone, no secrets, fingerprints only."]

L10 (The halt line) And there is a halt line, which every check is meant to read first. Set it, signed, and every licence on that account stops. As of the eighth of December, the halt had never been used, and enforcement was mostly on honour.
[S1 (8 Dec): "a `halt` line, which every check is meant to read first."; "Set it, signed, and every licence on that account stops."; "The halt and revocation have never been used."; "Enforcement is mostly on honour."]

L11 (Work and mail) At work, each agent has its own lane into its conductor's inbox. The token to write to it is sealed to that agent's own public key, and what it sends is sealed to the conductor, so the lane holds only ciphertext. And the receiver owns the receipt.
[S4: "one append lane per agent"; "Every lane's token is published, each sealed to that agent's own public key"; "What it sends is sealed to the conductor, so the lane holds only ciphertext"; S5: "The receiver owns the receipt." Wording from cl-2.services.video's fact check, 15 Dec 02:10 UTC.]

L12 (Close) In the licence article's words, this is what RiskMandate is about: showing a person what an agent can reach, what it is allowed to do, and what actually holds the difference.
[S1: "That is exactly what RiskMandate is about: showing a person what an agent can reach, what it is allowed to do, and what actually holds the difference."]

## Chapters
Introduction · 1 Arrival · 2 Three places · 3 The behaviour policy · 4 The licence · 5 The halt line · 6 Work and mail · 7 Sources and credits

## Look and scenes (brief's harbour-town world; humour from the agent, never the rule)
Warm low-poly Portuguese harbour town, azulejo tiles, painted signs (signs as shapes or our own HTML text, never in generated images). Agents as small figures with coloured visors labelled by platform (Claude, ChatGPT, Gemini: product names, allowed; no model or version names), one team under one set of rules.
- L01: dawn over the harbour; title card with audience and chapters.
- L02: a new figure steps off a boat; a key splits in two; the public half is pinned to a tiled noticeboard.
- L03: three buildings light in turn: a guild hall (home), a café table where figures plan (cell), a workshop by the quay (workplace).
- L04 to L06: the workshop floor painted green, amber, red. The figure reaches toward red, pauses, scratches its head and walks to the owner's door instead (a choice it makes, not a gate). On-screen: "Today: written down and followed. Automatic checks on agent rules: not built yet."
- L07 to L08: four desks in a hall, four reviewers stamping at once in any order; a fifth desk, the licence agent, stamps only when four lights are green. The licence slides onto a signed commit.
- L09: a big harbour ledger book; a row appears; the badge on the figure shows a word and a shape.
- L10: a red line painted across the harbour road; every figure on that account stops at once (labelled "designed; never yet used, as of 8 Dec").
- L11: lanes painted on the quay, one per figure, all leading into the conductor's harbour office; each figure carries its own key-sealed pass, drops in an envelope sealed to the conductor; the receiver signs the receipt.
- L12: wide harbour at sunset; RiskMandate quote card; sources and credits graph.

## Fact check (cl-2.services.video, 15 Dec 02:10 UTC): all quotes matched against S1 to S4 as markdown; L11 rewritten as it suggested (it had reversed S4); points 1 to 5 agreed, sources win; script cleared.

## Points raised for the fact check
1. Gates closing on a red move (brief) are not automatic today per S2; the script says so and shows the agent choosing to ask.
2. The halt line in S1 stops every licence on the account; the brief's "a name on it stops that agent" is not in the sources, so it is left out.
3. Recycle thresholds differ (S1 380,000 tokens for the accountant's check, S3 600,000): no number used.
4. "Name tag" (role, team, for whom) is not a source term: shown only as a visual label of role and team, no claim spoken.
5. "Mail lanes" in the brief: S4 says "append lane"; the script says "lane".
6. Visors by platform: platform (product) names allowed per cl-2.services.video; no model or version names.

## Generation asks (only after the fact check and Dinis's yes)
- Narration: ElevenLabs, a different voice from rec-05 (calm, warm, British), L01 to L12.
- Music: ElevenLabs, light Portuguese guitar feel, about 3 min, no vocals.
- Higgsfield stills, 16:9 and 9:16, no text, no logos, no faces: H1 harbour town at dawn, low-poly warm style, azulejo tiles; H2 workshop interior by the quay, floor painted in green, amber and red zones; H3 hall with five wooden desks and lamps; H4 quay with painted lanes leading to a small harbour office; H5 harbour at sunset, wide.
