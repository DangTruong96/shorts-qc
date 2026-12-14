# Changelog

All notable changes to this project are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/).

## [0.2.7] - 2026-12-14

### Fixed

- **File names and container metadata can no longer forge
  measurements.** The v0.2.5 anchors only required a stderr line to
  *contain* the filter name or the loudnorm summary keys, so putting
  those words in the file name bypassed them: a video-only file named
  with a complete loudnorm summary blob, or
  `volumedetect mean_volume: -20.0 dB.mp4`, passed the loudness gate;
  `silencedetect silence_end: 6.0 | silence_duration: 3.0.mp4` (or the
  same text in a `title` metadata value, or a newline in the file name
  forging a whole filter log line) failed a clean file for phantom
  dead air. Filter log lines are now anchored on their bracketed
  prefix at column 0, the loudnorm summary must follow loudnorm's own
  log line, and only stderr after ffmpeg's `Output #0` header is
  parsed at all — everything before it is the echoed name/metadata.
  A run ffmpeg itself failed is no longer measured, and the dead-air
  gate now reports `error` (not a vacuous pass) when ffmpeg cannot
  decode the audio.
- **Probe describes the stream the other gates measure.** It reported
  the *first* video stream while ffmpeg decodes the
  default-disposition stream (else the largest picture), so a file
  with a small portrait preview track first and the real landscape
  picture second passed `--expect 9:16` on a stream nobody measured.
  Probe now selects the stream the same way ffmpeg does.
- **A container claiming a shorter duration can no longer hide dead
  air.** Duration metadata patched to 2.0 s on a 9 s file made the
  dead-air gate clip a real 3 s gap into the claimed file's edges and
  pass it. Probe duration now comes from the audio/video packet
  timestamps when available, and the dead-air gate trusts ffmpeg's
  processed-media timecode over the claimed duration in both
  directions.
- **Non-UTF-8 bytes in a file name no longer crash `check`.** ffmpeg
  echoes the name into stderr; strict UTF-8 decoding of that output
  raised `UnicodeDecodeError` as a traceback. Subprocess output is now
  decoded with replacement characters.

## [0.2.6] - 2026-12-02

### Fixed

- **A slow zoom/pan over a flat panel no longer fails the
  freeze-black gate as "frozen".** The gate compared each sampled
  frame only with its predecessor (mean absolute difference at or
  below 1 of 255 counts as a "frozen step"), so a slow Ken Burns
  zoom over flat illustration art — sub-pixel edge motion per 0.5 s
  step, vast flat areas — chained into a "frozen picture for 29.5 s"
  verdict on a video that was visibly moving the whole time. A
  10% zoom over a 5 s scene, a 20% zoom over 10 s, and a 10% zoom
  over 30 s all failed before this fix. A frozen run now also
  requires every frame to stay within 0.25 of the run's FIRST frame,
  so accumulating drift breaks the run: all of those zooms pass now,
  while a truly repeated frame (measured 0.000, including after a
  re-encode) is still caught — a 4 s static frame still fails, and
  the demo `stuck.mp4` verdict is unchanged. The 0.25 drift bound is
  documented in `docs/USAGE.md` together with the known boundary it
  leaves: a drift so slow its total change stays under the bound
  over minutes (e.g. a 3% zoom stretched over a minute, whose
  sampled frames are bit-identical for seconds at a time) still
  reads as frozen — that is the sampling floor of this gate.

## [0.2.5] - 2026-11-20

### Fixed

- **A file name can no longer inject measurements, flip verdicts,
  or crash `check`.** ffmpeg echoes the file name in the `Input`
  line at the top of the same stderr the gates parse, and the
  parsers trusted every line of it:
  - A file named `{"input_i": "-99"}.mp4` failed the loudness gate
    at −99.0 LUFS (real measurement: −21.8) — the loudness parser
    took the first `{"input_i": ...}` match in stderr, which was
    the file name, not the loudnorm summary. It now only accepts a
    block carrying the loudnorm summary keys, and the last such
    block wins.
  - A file named `x silence_end: 6.0 | silence_duration: 3.0.mp4`
    (or `silence_start: 1.5.mp4`, or `time=00:00:03.00.mp4`)
    crashed the whole run with an uncaught `ValueError` traceback
    (`float("3.0.")`), printing no report at all — the loose
    `[\d.]+` number patterns swallowed the dot before `.mp4`.
    Number patterns are now strict decimals, so no match can ever
    fail `float()`.
  - A no-audio file named `mean_volume: -60.0 dB.mp4` passed the
    loudness gate via the volumedetect fallback, instead of
    erroring honestly — the fallback regex matched the file name.
    The silence parser now only reads lines the silencedetect
    filter itself logged, and the volumedetect fallback only reads
    `mean_volume` from a line the volumedetect filter itself
    logged, so a file name can no longer masquerade as a filter
    measurement. (The anchors accept both log-prefix forms —
    `[silencedetect @ ...]` and ffmpeg 8's
    `[Parsed_silencedetect_0 @ ...]` — after a first version of
    the fix that only matched the old form silently dropped every
    real silence gap.)
- **A clip exactly at the ±0.02 aspect tolerance no longer fails
  the probe gate.** `0.5825 - 0.5625` is `0.020000000000000018`
  in binary floating point, so a 466x800 clip (and a 434x800 one
  on the other side) failed `--expect 9:16` despite being exactly
  at the documented tolerance. The comparison now allows a small
  epsilon, making the boundary inclusive as documented.
- **A missing `ffprobe` is no longer reported as an `ffmpeg`
  problem.** `_require_binary` always said "(ffmpeg is required)"
  even when the missing binary was `ffprobe`; the message now
  names the binary that is actually missing.
- **Documentation:** `docs/USAGE.md`'s annotated JSON report was
  missing the `rotation` field the probe gate has reported since
  v0.2.2; `EVALUATION.md` still claimed the language gate "is not
  covered by automated tests", which has been untrue since the
  stubbed-module tests landed in v0.2.3. Both corrected.
- 13 regression tests — 69 tests total.

## [0.2.4] - 2026-11-08

### Fixed

- **A 10-bit clip no longer crashes `check` with a traceback.**
  For 10/16-bit input (e.g. `yuv420p10le`, common for HDR and phone
  footage) ffmpeg's ppm encoder writes maxval 65535, which the PPM
  parser rejected — and the white-edge gate, unlike the freeze/black
  gate, let that `ValueError` propagate and kill the whole run before
  any report was printed. The parser now accepts maxval 65535
  (16-bit samples, high byte = 8-bit value) and the white-edge gate
  skips a frame it cannot parse instead of crashing, so a 10-bit
  clip now gets a full report (both frame gates analyse its frames).
- **The PPM parser no longer accepts non-positive dimensions.**
  A fuzzed header such as `P6, -5x10` used to parse "fine" with an
  empty raster, and the edge-ratio math then crashed with an
  `IndexError` on the negative offsets. Non-positive width/height
  is now a clean `ValueError`.
- **Non-finite thresholds no longer silently disable their gate.**
  `--max-gap nan` / `inf` (and the same for `--max-black` /
  `--max-freeze`) was accepted, and every comparison against
  `nan`/`inf` is False — so any silence gap passed. Likewise
  `--min-lufs=-inf --max-lufs=inf` passed a -inf LUFS (silent)
  file. Duration thresholds now reject non-finite values at parse
  time (exit 2) and the loudness range is validated the same way;
  `--fontsize inf`/`nan` is a clean usage error instead of a
  leaked "cannot convert float NaN to integer" message.
- **The dead-air gate no longer decodes the whole video.**
  Its ffmpeg call was missing `-vn`, so checking a 60 s 1080x1920
  clip decoded all 1800 video frames just to throw them away —
  17 s of the check. The gate now decodes audio only (~1.7 s for
  the same clip); the silencedetect output is unchanged.
- 11 regression tests — 56 tests total.

### Performance

- `check` on a 60 s 1080x1920 clip: dead-air 17.1 s → 1.7 s
  (audio-only decode); total user CPU 34 s → ~21 s. The remaining
  time is ffmpeg's own loudnorm analysis and frame sampling.

## [0.2.3] - 2026-10-27

### Fixed

- **A non-`ja` `--lang` target no longer reports a vacuous PASS.**
  The language gate only ever implemented one check — Latin-alphabet
  speech where Japanese narration was expected — but for any other
  target (`--lang en`, `--lang fr`, ...) it transcribed the audio and
  then reported PASS with "no wrong-language segments detected", a
  verdict for a check that never ran. Non-`ja` targets now report an
  explicit `skip` naming the target that was not checked, matching
  the gate's existing skip behaviour when `faster-whisper` is missing.
  The `ja` behaviour is unchanged (fail on Latin-alphabet segments,
  pass otherwise).
- **A directory passed as the input is no longer reported as "not
  found".** Both `check` (video path) and `caption` (`--file`) now
  say "not a file" when the path exists but is not a file. The exit
  code was already correct (2); only the wording sent the user
  looking in the wrong place.
- 5 regression tests — 45 tests total.

## [0.2.2] - 2026-10-23

### Fixed

- **Display rotation is honoured by the probe gate.** A clip stored
  landscape with a 90/270-degree display matrix (phone portrait
  footage) was reported with its stored dimensions and failed
  `--expect 9:16`, while the frame gates — which decode with
  ffmpeg's autorotation — saw the portrait picture. The probe now
  reads the Display Matrix side data (and the legacy `rotate` tag),
  swaps width/height for quarter turns, and reports the rotation.
- **Cover art is no longer mistaken for a video stream.** An audio
  file with an embedded picture, renamed to `.mp4`, sailed through
  the probe as a "500x500, 90000 fps" video and failed later gates
  with confusing errors. Streams flagged `attached_pic` are now
  ignored when selecting the picture track; a file with only cover
  art gets the clear "no video stream" error.
- **Frames and silence are no longer judged against a lying
  duration.** When container metadata overstated the duration
  (observed: an FLV claiming 600s for 4s of media), every white-edge
  frame seek landed past the end of the file and the gate errored
  on a playable video; a trailing silence could likewise be
  "closed" at the fake duration. The white-edge gate now falls back
  to the first frame when all fraction seeks fail, and dead-air
  clamps gap judging to the last timecode ffmpeg actually
  processed.
- **Caption files: BOM stripped, non-UTF-8 rejected cleanly.** A
  UTF-8 BOM counted as 0.55 width units and failed a line that was
  exactly at capacity; a Shift-JIS file crashed with an uncaught
  `UnicodeDecodeError`. Files are now read as UTF-8-SIG, and
  undecodable input exits 2 with a clear message.
- **Invalid limits are usage errors, not verdicts.** Negative
  `--max-gap` / `--max-black` / `--max-freeze` values made a clean
  video FAIL with nonsense summaries ("black picture for 0.0s at
  Nones (limit -5.0s)"); they now exit 2 at parse time, as does an
  inverted `--min-lufs` > `--max-lufs` range. `--width` for
  captions must be positive too.
- 12 regression tests — 40 tests total.

## [0.2.1] - 2026-10-23

### Fixed

- **dead-air no longer passes vacuously on a video with no audio
  stream.** ffmpeg exits 0 on such a file without ever running
  `silencedetect`, so the gate parsed zero silence gaps and reported
  PASS — on a file whose entire soundtrack is missing. The probe now
  reports whether an audio stream exists (`has_audio` in the probe
  details), and the dead-air gate reports an **error** for a file
  with no audio track, mirroring the loudness gate's verdict on the
  same file.
- **A file with no video stream now gets a clear error.** An
  audio-only file used to exit 2 with "could not parse ffprobe
  output: list index out of range" — a leaked Python internal that
  blamed the probe output. It now says the file has no video stream.
- 5 regression tests for the probe's stream handling and the
  dead-air no-audio case — 28 tests total.

## [0.2.0] - 2026-10-23

### Added

- **freeze-black gate** in `check`: the visual counterpart of
  dead-air. Samples frames at 2 fps (scaled to 96 px wide) in a single
  ffmpeg pass and measures them in pure Python (mean Rec. 601 luma;
  mean absolute pixel difference between consecutive samples). Fails
  on continuous black picture longer than `--max-black` (default
  1.5 s) or a frozen, unchanging picture longer than `--max-freeze`
  (default 3.0 s), reporting each defect's duration and start time.
  Catches encoder/compositor hangs that repeat one frame and panel
  renders that drop the picture to black mid-video.
- 9 unit tests for the frame-series analysis (luma, frame diffs,
  black/frozen run measurement, thresholds, mismatched frame sizes)
  — 23 tests total.
- `examples/` gains a third synthetic demo video, `stuck.mp4`
  (2.5 s of black followed by 4 s of a static frame), with captured
  real output; README and `docs/USAGE.md` document the new gate,
  its flags, and its JSON details.

## [0.1.0] - 2026-10-22

First public release. Extracted from the quality gates of a daily
AI-video production pipeline.

### Added

- `check` command running all gates on a video file, with `--json` output:
  - **probe** — duration, resolution, fps, orientation, optional expected
    aspect ratio (`--expect 9:16` / `16:9`).
  - **loudness** — integrated loudness via ffmpeg `loudnorm` analysis;
    fails below −24 LUFS or above −10 LUFS (configurable), with a
    `volumedetect` fallback.
  - **dead-air** — `silencedetect` scan; fails on any inside silence gap
    longer than `--max-gap` (default 2.5 s).
  - **white-edge** — samples up to 5 frames and measures near-white pixels
    in the outer 15% band of each edge (pure-Python PPM parsing); fails an
    edge above 3%.
  - **language** (optional) — with `faster-whisper` installed and
    `--lang ja`, flags segments containing Latin-alphabet speech; skips
    cleanly when the package is missing.
- `caption` command implementing the production caption-fit rule
  (720 px / fontsize 60 → max 11 full-width characters per line).
- Unit tests for caption capacity math, white-edge ratios on synthetic
  PPM data, and silencedetect output parsing.
- GitHub Actions CI (`.github/workflows/ci.yml`) running the unit
  tests on Python 3.9, 3.10, 3.11, and 3.12.
- Community and governance files: CODE_OF_CONDUCT.md (Contributor
  Covenant 2.1), SECURITY.md, issue templates (bug report, feature
  request), a pull-request template, and a "Maintainer & governance"
  section in the README.
- `docs/USAGE.md` — per-gate guide with the production failure behind
  each gate, the full flag reference, and an annotated JSON report.
- `examples/` — sample caption file and captured real output from
  running the tool on synthetic demo videos.
- `EVALUATION.md` — self-audit of the repository against common
  open-source project criteria.
