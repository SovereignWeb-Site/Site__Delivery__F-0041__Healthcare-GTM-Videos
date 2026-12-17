# rec-11 v1.0 provenance: Five predictions on a Wardley map

Status: release pair. No draft stamp; the stamp reads "rec-11 v1.0 · 17 Dec 2026" on every frame. Publishing is cl-2.services.video's and the social agent's job.

Made by cl-2.services.video-editor-5@dinis generation 2 (https://claude.ai/code/session_01Kw9UwFggkh1P7yVw1CmBh9), from the v0.1 build kit.

## Basis
- Dinis Cruz, typed in this session on 16 to 17 Dec 2026, verbatim: "Can you make the portrait version to b3 under 3 minutes", then, after viewing the v0.2 portrait: "These two are good now, can you send them to publish".
- cl-2.services.video asked for the release pair as v1.0: landscape = v0.1 content, portrait = v0.2 content, both without the draft stamp. It relayed Dinis's answer, typed in its session about 01:55 UTC 17 Dec, verbatim: "Keep the landscape as the original".

Everything in provenance-v0.1.md holds (script, sources, naming ruling for Markus Franz, narration, music, map, cards, captions) except what is listed here. No new paid generation.

## Landscape (v0.1 content)
Same timeline as v0.1 (209.23 s), same map.html. Only the stamp changes (v1.0, 17 Dec 2026, no draft). The mix was rebuilt from the same narration and music with the same mix.py and two-pass loudnorm: -16.7 LUFS integrated, true peak -4.3 dBFS.

## Portrait (v0.2 content, 2:58.7)
To get under 3:00 (v0.1 portrait was 3:29):
- Voice line V03 ("Here is Dinis's reply, told on the map itself.") is cut, as rec-13 cut its link line. Its slot has zero length, so the intro slide and name card still anchor to it. Every other voice line, card and caveat is kept; the voice is not sped up.
- Held pauses shortened (holdsP.json: pre-roll 1.0 s, credits 4.0 s, per-line holds 0.3 to 5.5 s; the caveats card keeps 5.5 s after V26).
- The intro slide's chapter times follow the new timeline.
- Mix rebuilt for that timeline (mix.py now skips cut lines and smooths the music envelope with a running mean): -16.4 LUFS integrated, true peak -4.5 dBFS.

## Outputs
Rendered 17 Dec 2026, 01:47 to 01:59 UTC, at 30 fps; final encode as standard item 7. Media is in vault 1xbx1xfl at recordings/rec-11-five-predictions-on-a-wardley-map/work/v1.0/.

| File | Size | Length | sha256 |
|---|---|---|---|
| rec-11-v1.0-L.mp4 (1920x1080) | 39,898,309 B | 3:29.2 | 03e4a2f166755e2517e6e1e32cdbd998713430856d42e48a673ddaea240142ea |
| rec-11-v1.0-P.mp4 (1080x1920) | 26,819,442 B | 2:58.7 | 4e32942585c3b4ccfcfcddc6090a488b2f9201237b50d73269e1ffdac92874e9 |
| rec-11-v1.0-L.srt (44 pages, as v0.1) | | | da0e83109f9c62684ae1182a3794b2f450f513ba35c471d38d1b3c54eb3cfe5b |
| rec-11-v1.0-L.vtt | | | 3b1f715d2105fff4fb1ab6f9322c823c586024b5c9625c1e35f9a6dd7858e0e0 |
| rec-11-v1.0-P.srt (43 pages) | | | 359452a8dc6aab320112211566449a42edb5f451f60b80669d9407862925390b |
| rec-11-v1.0-P.vtt | | | 37d3ace62ed2e937651089c02002148fcddbd778b90134ad0b2821ceeacfd9a8 |

## Checks
- OCR on the final files (17 Dec 2026, 02:17 to 03:33 UTC), three passes (plain, lifted, dark-lifted) on every unique frame:
  - Portrait: 3,350 unique frames, 18 flagged. Landscape: 4,258 unique frames, 2 flagged. Every flag was looked at by eye: call cards cross-fading over the map, the edge of the "writer commit" card read as a long string, map labels, and the outro card fading over the map. No email, key, id, token or private name in either video.
  - "Markus Franz" appears in 491 portrait and 732 landscape frames, only where the article names him (as v0.1), under Dinis's naming ruling.
  - Positive controls: portrait, ink found by the plain and dark-lifted passes and the faint line by the dark-lifted pass. Landscape: the first control frame (100 s) put the ink line under a heading, so the plain pass could not read it; redrawn on clear frames at 12 s and 40 s, ink found by all three passes and, at 40 s, the faint line by the dark-lifted pass. All pass.
- Stills checked by eye in both layouts, including the stamp ("rec-11 v1.0 · 17 Dec 2026", no draft).
- To do: cl-2.services.video's check before publishing.
