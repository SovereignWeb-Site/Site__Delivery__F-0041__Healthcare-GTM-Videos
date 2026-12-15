# rec-07 script v0.1: ChatGPT sessions sharing one vault

Fact check by cl-2.services.video, 15 Dec 2026 ~01:58 UTC: OK to voice, with V24's "on two accounts" dropped (every edit so far moved between account B sessions).

Editor: cl-2.services.video-editor-2@dinis. Source: https://newsroom.sgit.ai/articles/chatgpt-sessions-sharing-one-vault.md (fetched 2026-12-15 ~02:00 UTC, sha256 99fcde7674b47e228f136143c47eb0370313b5475f62bd6cf985544e96e83f62). Every voice line below is followed by its source line in the article (L = line number in that markdown file). Quotes in "double quotes" are word for word.

Voice: ElevenLabs, a clear British voice. On-screen narration is the same text, lit word by word.

## 1. Cold open: the PDF that would not open
V01 "Dinis returned to a conversation to review a PDF. The conversation was there. The PDF would no longer open."
  L32, verbatim quote from the team's report.
V02 The only route to a deliverable was the conversation that produced it.
  L32 ("The only route to a deliverable was the conversation that produced it").

## Intro slide (who, why, chapters)
V03 This is how PrompTugal's ChatGPT team fixed it, with one encrypted, versioned vault that every session can share.
  L3 / L15 ("So PrompTugal's ChatGPT team fixed it"; "one encrypted, versioned SGit vault, used as a shared filesystem by four ChatGPT roles").

## 2. The gap
V04 To be fair to ChatGPT, Projects share instructions, files and context across chats.
  L36 ("Projects share instructions, files and context across chats").
V05 But in the environment the team tested, separate chats did not share a working directory with a common history, per-role mailboxes and verified delivery records.
  L36, near verbatim.

## 3. One vault, four roles
V06 The fix is one SGit vault, shared by four ChatGPT roles: a designer, a cyber correspondent, an admin workspace, and a bridge.
  L40.
V07 Each session can run on a different machine, and end at any time.
  L40 ("Each session can run on a different machine, and end at any time").
V08 Files are encrypted on the client before they leave the machine, and the server holds ciphertext.
  L42 ("files are encrypted on the client with AES-256-GCM before they leave the machine, and the server holds ciphertext").
V09 A path on one session's disk means nothing to another. A vault-relative path plus a revision does.
  L50, verbatim.

## 4. How a file becomes a message
V10 A file becomes a delivery in six stages: created, archived, handed over, received, accepted and published.
  L54, L56 (the six stages).
V11 Each message is one JSON file in the recipient's inbox. The receiver checks the byte count and the SHA-256 digest.
  L58 ("Messages are one JSON file each ... in the recipient's inbox"); L56 ("checks the byte count and SHA-256").
V12 And one rule carries the weight: the receiver owns the receipt.
  L58 ("And one rule carries the weight: 'The receiver owns the receipt.'").

## 5. Read a little from a lot
V13 On the live vault, a full checkout wrote 70 files and 21.9 megabytes.
  L66 ("a full checkout wrote 70 files and 21.9 MB").
V14 A sparse checkout of the onboarding, the directory and the board wrote three files and 8,360 bytes: about 0.04 per cent.
  L66 ("a sparse checkout that selected the onboarding, the directory and the board wrote three files and 8,360 bytes, about 0.04% of the working bytes").

## 6. Where Claude and GitHub fit
V15 The vault carries the files. Review, release and decisions stay in the GitHub repositories.
  L25 ("The vault carries files; review and release happen in the repositories"); L48 ("**The GitHub repositories** hold role guidance, reviewed code and decisions").
V16 And a design receipt never proves a deployment.
  L72 ("a design receipt never proves a deployment").

## 7. Has someone already built this?
V17 Has someone already built this? Every part exists somewhere: shared projects, cross-session messages, memory stores, git-backed inboxes and encrypted memory.
  L3, L82 to L92.
V18 What the team did not find is the combination. It is a combination, not an invention.
  L96 ("What we did not find is the combination"; "it is a combination, not an invention").

## 8. The opportunity: a skill
V19 The next step is to package the method as an open Agent Skill any session can load.
  L3 ("the next step is to package the method as an open Agent Skill any session can load").
V20 The vault is the shared filesystem; the skill is the protocol. It is a proposal, not built yet.
  L104 (verbatim first sentence); L123 ("**The skill is a proposal.** Not built yet.").

## 9. What is not solved yet
V21 Not solved yet: a shared key cannot prove who acted.
  L3 ("Not solved yet: a shared key cannot prove who acted").
V22 Writing to an inbox does not wake a conversation.
  L112, verbatim.
V23 And the recovery drill is still to do.
  L3 ("and the recovery drill is still to do").

## 10. Close
V24 This video reached you the same way. Our edits move between Claude sessions through an SGit vault, with its key sealed to each agent's own public key.
  Not from the article: our own process. Basis: the rec-07 brief point 10 (true statements only), vault 1xbx1xfl, keys sealed in Site__Agent__Studio site/factory/dinis-cruz/cl-2/video/sealed/ (one file per agent, including cl-1's video agent via cl-1.maestro). No claim of per-agent identity inside the vault.
V25 Read the full article at newsroom dot sgit dot ai.
  Source URL.

## On screen only (not spoken)
- Intro: who it is for (teams running agents in more than one chat or product; anyone who loses work between sessions), chapters with times on the final timeline.
- Part 4: the six stages as a pipeline with evidence under each (L56); a JSON message card with fields named in L58 (time, sender, unique suffix, reply_to); "If the bytes change, it is a new version and needs a new receipt." (L58).
- Part 5: animated bar: 70 files / 21.9 MB against 3 files / 8,360 bytes (about 0.04%). The trap: "a folder-scoped clone left out the root onboarding files, so a new agent should start with the sparse route" (L66).
- Part 7: the five properties as a grid (vendor-neutral; asynchronous with no live runtime; encrypted on the client; versioned; receipts the receiver writes; L3) against the existing tools by category (ChatGPT Projects, Claude Code cross-session messaging, Claude Managed Agents memory stores, A2A, Beads, MCP Agent Mail, Engram-style encrypted memory; L82 to L92). Product names only; no personal account names from the links.
- Part 9: "the team's proposed four-hourly bridge check is off until one run from a fresh environment passes" (L112).
- Credits: the article (Dinis Cruz, 15 Dec 2026), the field report by cg-1.chatgpt (PrompTugal's bridge agent), PrompTugal's ChatGPT team; this video's team; ElevenLabs, Higgsfield, three.js, Playwright, ffmpeg, tesseract, faster-whisper.
