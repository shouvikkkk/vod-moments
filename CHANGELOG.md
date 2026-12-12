# Changelog

## 0.3.0 — 2026-12-12

- **Hindi captions in Devanagari now score.** YouTube's Hindi auto-captions
  are Devanagari script (अरे भाई, हाहाहा, पुलिस), and the scorer only read
  Roman letters — a whole Hindi stream scored zero and found no moments.
  Every signal family (laughing, shock, game events, exclamations, story
  beats) now has its Devanagari words too, and word counting no longer
  splits Devanagari words at their vowel signs. The reason label is now
  "Hindi/Hinglish reaction".
- **Short WebVTT timestamps parse.** Cues stamped `01:05.500` with no hours
  (valid WebVTT, what YouTube exports for videos under an hour) were all
  skipped as unreadable. Inline caption markup (`<c>`, `<v Speaker>`,
  word-timing tags, SRT `<b>`/`<font>`) is stripped instead of leaking
  into quotes, and `&amp;`-style entities are unescaped.
- **`--min-score` option** (0–100, default 25): lower it when a quiet
  stream finds nothing, raise it for only the strongest moments. It
  applies to audio spikes too, and the "no moments" hint now names it
  (it used to suggest a lower `--top`, which never helped).
- **`--hide-spoilers` no longer shortens the list.** Spoiler moments are
  now dropped before the `--top` cut, so the next moment takes their
  place instead of the list just coming back shorter.

## 0.2.0 — 2026-11-22

- **Audio-only mode.** The transcript is now optional: `find --audio stream.mp4`
  works from sound alone. Before this, the README promised a stream with no
  captions "needs the --audio mode" while the tool refused to run without a
  transcript file — that contradiction is fixed.
- **`--cut` actually cuts the clips.** `find --audio stream.mp4 --cut` writes
  real clip files (`clips/clip-000315.mp4`, …) instead of printing ffmpeg
  commands to paste by hand. `--cut my-clips` picks another folder. Cuts are
  stream copies (`-c copy`, no re-encode); video cuts land on the nearest
  keyframe at or before the moment's start, audio cuts are exact. A failed
  cut is reported as a warning and never aborts the other clips.
- The moment list now shows the clip file (`→ clips/clip-000315.mp4`) when one
  was cut, and JSON/CSV output gains a `clip` field (null/empty when no cut
  was made). The "Cut N clip(s)" summary goes to stderr so `--format json`
  output stays clean.

## 0.1.0 — 2026-11-20

- First release: transcript scoring (English + Hinglish), audio spike
  detection, merge with agreement boost, text/JSON/CSV output.
