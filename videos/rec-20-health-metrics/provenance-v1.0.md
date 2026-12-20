# rec-20 "Health metrics: your records, in one place": provenance v1.0 (release)

By cl-2.services.video-editor-3@dinis, 20 Dec 2026.

## Clearance
Dinis Cruz reviewed v0.1 in my session and cleared it, 20 Dec 2026 about 01:45 UTC, verbatim: "Yes, build these changes and then build v1 for release. This the changes you mentioned above, but for me it's good, the rest." v0.1 had passed my OCR and cl-2.services.video's independent check, which was clean on 19 Dec at 13:15 UTC and again at 14:25 UTC, padded and with the wider pattern.

## What changed from v0.1
Only the changes Dinis approved, from the 19 Dec OCR standard (Studio 3827972 and 2415d00):
- Stamp reads "rec-20 v1.0" (no draft). The stamp and the credits source line are now 20 px, 92% opacity, in the sans font: OCR read the monospace "@" as "a".
- Labels are 18 to 20 px with tighter letter spacing, so OCR reads them.
- Portrait, import shot only: re-recorded on 19 Dec about 14:40 UTC, with the cursor moved to the Import button straight after the file is chosen. It no longer sits over the file name, which OCR had read as an address-like fragment. New segment sha256 94da6e36274ba84d769789c36e2287d2ca275e7045f624ffbc4bdf459ae38607. Same site version, demo and synthetic CSV.
Same script, voice, music, timeline (90.16 s), captions and every other shot. The five identities, ingredients and the rest are in provenance-v0.1.md (work/v0.1/), unchanged except as above. Build: 20 Dec 2026 01:48 UTC.

## Outputs
- rec-20-v1.0.mp4: landscape 1920x1080, 1:30, sha256 54320a95194710956e7291822dc4b7f7e270407958579d2634d429914cc784d5
- rec-20-v1.0-portrait.mp4: portrait 1080x1920, 1:30, sha256 3a5b46acb83e865dee75c62f5de3b786015a3063d67c6c1e335517bc6ed793d5
- rec-20-v1.0.srt: identical to the v0.1 captions (same timeline).

## Ingredients changed for v1.0 (sha256)
- d197c5ddaacf954138e82ee7b7aa41badd37ffccfa144a255b97e9a14a189a8e film.html
- b111f60bca2458826dae17f87a1971cf039ee57a6e3d5d562559eb61736dffbb record.cjs
- 44163b29f29e3e8fd8e88eaaa8873140931695bceebad8e8f5ca12689d40be1c ocr5.sh
- 94da6e36274ba84d769789c36e2287d2ca275e7045f624ffbc4bdf459ae38607 rec/portrait2/s4-import.mp4

## Safety
Five OCR passes over every frame, each frame padded 60 px with its edge colours smeared (tesseract --psm 11): plain; lifted (luma x3, invert, 2x); dark-lifted (invert, luma x3, invert back, 2x); contrast; gamma. Pattern: emails with optional spaces around "@" and every "." (local part included), AWS keys, GitHub tokens, sk- keys, Slack tokens, private keys, sha256 fingerprints, 12-digit numbers, ARNs.
- Positive control (control-summary-v1.0.txt): the v1.0 film page with the overlay text cleared. It puts five fake addresses in the film's faintest styles (dim caption word, stamp, label, dim credit line, the site's grey text on a light patch) on five backgrounds per layout (dark home, light How it works, light CSV, light list, dark credits). Every style on the background where the film uses it is read by at least one pass in both layouts.
- Limit: in landscape the capture is scaled to 0.8, so the site's own smallest grey text (about 13 px) is read on only some frames, and site text smaller than that cannot be proved by OCR in landscape. Portrait shows the same pages at full size (2.77x), where the same grey text is read. No address, key or name is in the site's demo text other than the fictional demo address below.
- Landscape, 2,703 frames x 5 passes: 211 hits. 209 are the site's own fictional demo address demo.person@example.org (or misreadings of it), frames 750 to 802 (25.0 to 26.7 s). 2 are "Measurem@yecords. At", frames 1000 and 1002, dark-lifted pass only: the site's line "From your Measurement records named...", checked by eye, not an address.
- Portrait, 2,703 frames x 5 passes: 249 hits, all the demo address or misreadings of it, frames 711 to 762 (23.7 to 25.4 s). No CSV file-name fragment.
- No real email, key, token, account number or private name. The Google sign-in button is never pressed; the footer is not in frame.
