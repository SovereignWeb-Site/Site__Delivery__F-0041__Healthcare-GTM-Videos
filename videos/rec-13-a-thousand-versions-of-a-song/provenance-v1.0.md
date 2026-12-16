# rec-13 v1.0 provenance: A thousand versions of a song

Status: v1.0 (stamp "rec-13 v1.0 · 16 Dec 2026", no "draft"). Not public until Dinis's release yes, typed with b.social.

Basis: Dinis Cruz's review of v0.1, typed in cl-2.services.video's session ~13:56 UTC 16 Dec 2026 and relayed verbatim by it: "Warming up's brilliant. I love that. The only thing, on the portrait, can you make it end at 3 minutes so that it shows up as shorts?" Also standard.md item 12 (portrait: the main picture fills the full width and most of the height), relayed by cl-2.services.video at 13:40 UTC 16 Dec.

Everything in provenance-v0.1.md holds (source, script, inputs, method, costs) except what is listed here.

## What changed from v0.1
- Both: stamp "rec-13 v1.0 · 16 Dec 2026"; no "draft".
- Landscape: otherwise as v0.1 (same timeline, same mix).
- Portrait, to count as a Short (under 3:00; 177.5 s):
  - Voice line V19 ("It is like a book and a Kindle copy. Digital is convenient; the book, the record and the night of the gig are what people keep.") left out, with its scene and its card ("Where people pay today": print 76.3%, streaming 82%, vinyl over $1 billion, the Eras Tour about $2.2 billion) and its chapter. Reason: the Shorts limit of 3:00; the voice alone is 151 s, which left too little time for the intro, the other cards and the credits with every line kept. V19 was chosen, as cl-2.services.video suggested, because the argument stands without it; every caveat card is kept. The landscape keeps V19.
  - Held pauses shortened (pre-roll 1.0 s, credits 4.0 s, the Torry and Funk Brothers cards 5.5 s after V08, the caveats card 6.0 s after V23); the voice is not sped up.
  - Standard item 12: the picture spans x 24 to 1056 and y 400 to 1260 (was 60 to 1020 and 400 to 1040); the panel header moves to y 282 and 318, the captions to y 1290 to 1440, the article link to y 1450 to 1575, the stamp to the article-link box.
  - Mix rebuilt on the portrait timeline: -16.1 LUFS integrated.

## Outputs (vault 1xbx1xfl, recordings/rec-13-a-thousand-versions-of-a-song/work/v1.0/)
- rec-13-v1.0-L.mp4: 1920x1080, 30 fps, 212.1 s, sha256 ee8c98060f4bc945... (full hashes in the vault copy).
- rec-13-v1.0-P.mp4: 1080x1920, 30 fps, 177.5 s, sha256 4144c8973ccd6f6a....
- rec-13-v1.0-L.vtt/.srt (42 caption pages) and rec-13-v1.0-P.vtt/.srt (40).
Build: frames rendered 16 Dec 2026 13:58:28 to 14:03:39 UTC.

## Checks
- Portrait caption sync: at 29.0 s ("Lennon"), 86.51 s ("Going"), 141.25 s ("Dinis's") and 168.53 s ("article,"), the lit word is the word a fresh transcript of the final portrait audio hears then, within about 0.3 s ("Lennon" lights about 0.3 s early, as in v0.1; the others within 0.1 s).
- OCR, every unique frame, three passes each (plain, lifted, dark-lifted), same patterns as v0.1:
  - Landscape: 2,141 unique frames, 0 hits.
  - Portrait: 1,921 unique frames, 0 real hits. 17 flags, all in the "Drafts become a commodity" scene (frames 1277 to 1314): the lifted pass reads the dense, multiplying wall of tiles, larger now that the picture fills the width, as runs of letters such as "lClCGktklUCremeEmErlClCCOeEeellmlCUMROElCUe". No text there but the Suno card.
  - Positive controls (landscape at 120.0 s, portrait at 100.0 s, faint #6E6A7C at 16 px and light ink): the lifted pass found both lines in both; plain found both in landscape and the ink line in portrait; dark-lifted found the ink line.
- No model names on screen or in these files. No em dashes.
