# Changelog

## 2026-12-24

### design-forge 0.5.1

- `photo-to-3d-loop`: split into a short `SKILL.md` plus five `references/` files; the text moved, it was not rewritten. Corrected: `Explore` has Bash, so it is not a write-proof critic; the harness has eight scripts (`joints.py` was missing from the table).
- `art-department`: model lists checked against OpenRouter on 2026-12-24 (dedicated image endpoint added, stale video list and Sora removed); narrower triggers.
- `design-loop`: any browser tool; strongest available Opus for the craft critic; plugin-root paths.
- `design-audit`: `allowed-tools` cut to reading, searching and the local preview server.
- `scroll-film-studio`: one engine fallback order; `SEEDANCE_MODEL` overrides the model in `chain-step.sh`; npm packages install into the plugin data folder; stop servers by PID.

### game-forge 0.1.1

- Script commands use `${CLAUDE_SKILL_DIR}`, so they run from your project folder. Dollar amounts are escaped so skill loading no longer replaces them. Generic examples in the shipping reference.

### deck-forge 0.1.2

- `deck-builder`: the Python snippet uses the plugin path Claude Code fills in.

### story-forge 0.3.0

- **Word list replaced.** `banned-words.md` is now nine short families written for this repository, each with its source and false-positive risk. They are places to look, not banned words.
- **de-sloppifier rewritten.** Protect list for the author's own lines, queries when a fix needs something the page does not contain, named feelings allowed, em dashes at the author's rate, useful adverbs kept. New `references/fiction-tells.md` and `references/line-edit-checks.md`. `edit_diff.py` reports added names and numbers.
- **Cleaner hand-offs.** The chapter contract reaches the drafting step, `logic-check` accepts short stories and saves its report, `/full-book` asks which findings to fix before the final export, `/hack` writes beside its source file.
- `voice` records the author's real punctuation. Model names are described by role.

### music-forge 0.3.1

- `music-video`: the old default model left OpenRouter's list. The default is now Seedance 2.0 Mini (chosen from the public list, not yet tried with a paid run). `build_clips.py` checks model ids against the live list before submitting and stops with a clear message; `--check-models` runs only that check.

### explainer-forge 0.2.1

- One starting pace per format, taken from the profile. `narrator-voice` describes the one-take route and its fallback correctly.

### Repository

- `scripts/validate.sh` fails on an unescaped `$<digit>` and on script paths that do not resolve.
- The old internal audit report is gone.

## 2026-11-22

### explainer-forge 0.2.0

The one-take route, generalised from a four-minute sprite-world explainer, plus an engine to build the page on.

- **Narration in one take.** `scripts/make_narration.py` (script markdown to one chunk per sentence; `show` for captions kept apart from `say` for the voice, from a respelling map such as `templates/saymap.example.json`), `scripts/voice/one_take.py` (the whole script as one voice-clone take; reference clip and transcript, seed, temperature, top_k, token budget as arguments, bundled narrator by default), `scripts/take_check.py`.
- **Audio build.** `scripts/audio_build.py`: whisper words aligned to the script with difflib, ONE uniform tempo to a target speaking wpm (faster or slower), scene gaps with `--gap-before` extras, scene gaps and pauses inside a scene both capped (default 1.2 s; the kept tail pad counts, and `cues.json` reports the longest silence MEASURED on the finished file), each scene's first cue snapped to its first audible sample, takes at any sample rate resampled to 24 kHz, cut at the last script word, -16 LUFS, `cues.json`, SRT, `check.json`. `scripts/take_check.py` exits 1 on a misread or skipped passage. `scripts/sync_check.py` re-transcribes the final file (same whisper family as the cues, so it also measures every scene opening against the speech onset from silence detection, with no model); `scripts/dead_air.py` finds silences over 1.2 s. Pure functions in `scripts/narration_lib.py`, 42 unit tests plus `scripts/test_audio_and_checks.py` (synthetic audio at 24 and 48 kHz, the name check).
- **Sprites.** `templates/sprites/` (prompt header, item list, the reference-attachment pattern, how to keep a character on-model), `scripts/sprite_prompts.py`, `scripts/prep_sprites.py` (alpha trim, height table x zoom, WebP). The neutral templates carry no character or style; a bundled style and mascot live in `styles/` and `mascots/`.
- **Engine.** `templates/engine/` (stage shell, player bar with seek and speed, seek/render/hero API, sprite, pop, fade, squash, swap and tag helpers, belt, token ride/hop/loop, camera queue, caption bar with safe areas and edge guard, grain and clay filters) and `templates/example/`, a three-scene parcel example. `scripts/build_explainer.py` inlines everything into one page.
- **Proof and render.** `scripts/proof.mjs` (a still per cue chunk, page errors, text under 24 px measured after camera scale, dead air), `scripts/hero.mjs`, `scripts/make_onetake_video.sh` (take check and `sync` and `verify` steps stop the chain on failure). `render_frames.mjs` keeps its worker pipe and gains `--frames DIR` (resumable: frames are written atomically, stamped with the page hash, fps, size and format, and a mismatch deletes the old frames; the encoded frame count is checked), `?render=1`, and Playwright and Chrome lookup by argument, environment or the usual places (`scripts/pw_common.mjs`); no hard-coded paths. `verify_video.sh` reads either cue sheet and takes `SYNC_LIMIT_MS`.
- **Private overlay.** `name_check.py` (scans every line in full, exits 2 without a names list unless `--candidates-only`, errors on a bad `--overlay`) and `build_explainer.py` read an optional folder (`EXPLAINER_FORGE_OVERLAY` or `~/.config/explainer-forge/overlay`) for a names list, theme and brand assets. Nothing in it is required.
- **Stale guidance replaced.** Pace is now two measured results (about 180 and about 207 speaking wpm) set by the owner's ear, with speaking and overall pace told apart; the default tail is 1.0 s per-line and 0.8 s one-take (was 2.6 s, flagged as dead air); cue times are sums only for per-line clips, alignments with a measured error for one take; the local voice is no longer per-line only. `references/lessons.md` gains lessons 45 to 66.
- **Skills new in 0.2.0:** `make-an-explainer` (the one entry point; `scripts/new_project.py` scaffolds a project folder from a format profile in `profiles/`), `house-style` (every rule with its why, a superseded list, the private overlay), `lessons-loop` (a retro template that turns a finished video into rules), `sprite-explainer` (one take, one page). `narrator-voice` now leads with one take and keeps per-line as a named fallback.
- **Style, mascot, voices.** `styles/clay-factory/` (palette, rules, prompts, sprite library, two SIL OFL font families with their licence text), `mascots/ember/`, `voices/coworker-baritone/` beside `default-narrator/`; the voice audition now offers two women and one man.
- **Engine.** The page player gains F for full screen and speeds up to 2x. `ring_check.mjs` and `deck_proof.mjs` find Playwright and Chrome through `pw_common.mjs`.
- **Superseded guidance removed as defaults.** Per-line voice, 180 wpm as the only target, cue times as sums as the only method, a 2.6 s tail and a 5:00 cap for every format are now named as fallbacks, one format's number, or superseded; `templates/script-template.md` is in the parser format.
- New skill `sprite-explainer`; `narrator-voice`, `render-and-caption`, `explainer-proof`, README and the marketplace description updated.

## 2026-11-16

### explainer-forge 0.1.2

- `references/lessons.md`: new section "Drawn character animation" (rules 27-44) from a 2-minute clay-style story film: shared kit and cast sheets first, props on the scale chart, screen direction in the shot list, drawn poses instead of code motion on one drawing, usage limits checked before a fan-out, prompts and assembly commands kept in the project, frame-strip proof plus a ranked review, stopping at SHIP, and recording narration in one take. Documentation only; no script changes.
- `references/cloud-voice.md` (new): directing a cloud TTS narrator in one take. Audio tags, pauses without SSML, per-request character limits, cutting scenes from character timestamps, and what the vendor docs did not say, with sources checked 2026-11-16.

## 2026-11-14

### explainer-forge 0.1.1

Bundles a default narrator voice, so a new explainer can skip voice design and audition.

- `voices/default-narrator/`: `reference.wav` (33 s, mono 24 kHz) + `reference.txt`, a 29 s `sample.m4a` at the approved 180 wpm, and a README with the model (Qwen3-TTS 1.7B Base, Apache-2.0), settings and the exact render command. The voice is designed from a text description; no real person's voice was recorded or cloned.
- `narrator-voice`, `references/voice.md`, README and `voice.example.json` now name the bundled voice as the default; audition-and-design stays as the alternative. No script changes.

### explainer-forge 0.1.0 (new)

Five skills from two real explainer runs: a set of narrated interactive explainers, and a product-demo video approved on its second cut.

- `make-an-explainer`: the ordered recipe with gates (length cap, fact-checked script, style sample first, voice spec and cost plan before spend, proof before send).
- `narrator-voice` (design three candidates, the owner picks, clone every line from one reference, whisper/pitch/pace check, TTS-only respellings, one tempo set by ear; approved pace about 180 wpm), `app-footage` (sample data with a badge, fake cursor, human-paced typing, time-lapsed waits, a manifest, tracked patches), `render-and-caption` (cue-exact stitch, word-timed captions and SRT, seek-per-frame MP4 render, one-file HTML), `explainer-proof` (2-second review sheets, ring crops, A/V sync under 50 ms, names grep, deck tests).
- Scripts are generalised from the two runs' tooling; no voice reference clips, model weights, brand assets or footage are included. Python compiles, JavaScript passes `node --check`, shell passes `bash -n`; not yet run end to end on a fresh project.

## 2026-11-12

### game-forge 0.1.0 (new)

Ten skills from building a Phaser 4 roguelite and a Phaser 3 tower-defense game with Claude Code agents.

- `build-a-game`: the end-to-end tutorial. Fourteen ordered phases from stack research to a shipped demo, each with the skill to load, a measured done-gate and the top traps, plus the agent team workflow, the trailer method and how to add a lesson.
- `game-lessons` (architecture, Phaser 4 traps, game feel, agent workflow, shipping), `game-qa-loop` (CLI, tiered bots, headless screenshots, proof ladder, perf, feedback loop, highlight reel), `sprite-pipeline-3d` (Blender bake to 8-direction sprites with gates), `local-3d-gen` (Pixal3D and TRELLIS.2 on Apple Silicon), `local-models` (the free local model menu with licences), `art-waves` (batched 2D art with `art-measure`, `palette-audit` and a taste file), `levels-and-backgrounds` (room templates, layered backgrounds, tower-defense levels), `typography` (pen-writer hands and font gates), `game-audio` (voice casting, music gates, loudness).
- Scripts are generalised from the two games' tooling; no third-party code or model weights are vendored. Smoke notes per skill are in the README: Blender, sharp and Python scripts were run on synthetic inputs, audio packers and several gates were syntax-checked only.

## 2026-11-10

- Added `scripts/validate.sh`.
- design-forge: `install.sh` rejects unknown options; photo-to-3d and scroll-film scripts handle `--help`; a description brought under 1,024 characters.
- deck-forge and proof-forge: README and LICENSE added.

## 2026-10-14

### music-forge 0.3.0

Lessons from producing a 3:39 music video end to end (about 60 paid clips, three rounds of notes), folded into `music-video`.

- **Routing by shot type** (`data/model-routing.json`, checked 2026-10-14 against the live model list): sung close-ups to HeyGen Video 1 with the vocal stem, sung wides and instrumental band shots to Hailuo 3 with the full mix or an instruments-only mix, silent emotional acting to Hailuo 3 Max, action and state changes to Seedance 2.5, everything else to Seedance 1.5 Pro at 480p. New optional shot fields `framing`, `kind`, `audio_ref` and a plan-level `stems` map; `plan_check.py` validates them.
- `build_clips.py`: per-shot audio reference (song, a stem, or a file such as a TTS line for a mouthed spoken line); instrumental shots can take audio without `sing`; the sidecar records the audio window; refusal hint now points at a model override.
- New `sync_offset.py`: cross-correlates a sung clip's own soundtrack against the stem or song it was made from and writes the song time at its first frame to the sidecar. `cut.py` enters each measured clip at that offset (`--no-sync` to ignore).
- New `chain_join.py`: `last-frame`, `align` (scale/shift registration, colour match, duplicate frame dropped, 2-frame dissolve, `--dedupe` for padded frames), `check` (join frame-difference profile).
- New `post_sweep.py`: camera sweep in post (per-frame push-in plus cosine-eased pan), free and deterministic.
- `SKILL.md`: routing table, an 11-point "Hard-won rules" section, a sync/chain/sweep step, review discipline (strips, one retry per shot, note rounds, canon list, per-round budgets). Depth in new `references/` (routing, prompt rules, sync and chaining, post).
- Tests: `test_post_tools.py` (7), plus sync-offset and audio-reference cases in `test_cut.py` and routing cases in `test_plan_check.py`.

## 2026-10-13

### music-forge 0.2.1

- `lyric_meter.py`: syllable counts are now ranges when a word has more than one dictionary pronunciation (fire 1-2,
  every 2-3, hour 1-2); the flexible words are listed after the line with `≈`. Repeated-section parity flags only when even
  the closest pronunciation misses.
- New beat match: each repeated-section line pair reports the share of stressed/unstressed slots that agree (best of start-
  or end-aligned). Under `--stress-min` (default 0.6) it is flagged when the syllable counts already fit, because equal counts
  can still put the beats in different places.

## 2026-10-12

### music-forge 0.2.0

- music-forge 0.2.0: lyric-forge renamed and folded in; new music-video and track-check skills.
- `music-video`: shot plan, `plan_check.py`, still prompts, `build_clips.py` (OpenRouter video models, routing table in
  `data/model-routing.json`, resumable, `--dry-run`, `--max-usd`, opt-in `--audio-refs`), frame-exact `cut.py`, `review_frames.py`,
  `teasers.py`. `track-check`: `song_scan.py` and `voice_match.py`. `lyric-writer` and `sung-vs-written` are unchanged.
- Install name changes from `lyric-forge@forge` to `music-forge@forge`; uninstall the old one.

## 2026-10-11

### lyric-forge 0.1.0 (new)

- New plugin for writing lyrics for AI music generators. **`lyric-writer`** skill: brief, draft, measure, critic pass
  against a 13-point checklist, up to three revision passes, Suno-ready output block. **`sung-vs-written`** skill:
  separate vocals (Demucs), transcribe (whisper.cpp or faster-whisper), align to the written lyrics, flag lines
  worth a listen.
- Scripts: `lyric_meter.py` (syllables, stress, repeated-section drift, rhyme classes, title and echo checks,
  cliche scan), `rhymes.py` (Datamuse, cliche-filtered), `sung_check.py`, plus tests and a fictional fixture.
- Genre guides load from `references/genres/`; `emo-pop-punk.md` is a full guide (29 songs studied), and `lyric_meter.py --genre emo-pop-punk` runs its measurable norms as a PASS/WARN GENRE CHECK.
- Credits: adapted from bitwize-music-studio/claude-ai-music-skills (CC0); ideas from NuNaught (Apache-2.0)
  and Hermes (MIT). See `music-forge/NOTICE.md`.
- Root README and marketplace updated: four plugins became five.

## 2026-10-01

### design-forge 0.5.0

- **Removed** the `clean-export`, `de-sloppifier` and `voice` skills, and the `references/writing/` notes that
  only they used. They were duplicates of story-forge's skills, had drifted, and collided by name when both
  plugins were installed. **Prose editing now lives in story-forge only**: install it with
  `claude plugin install story-forge@forge`.
- design-forge docs that pointed at those skills (README, THIRD-PARTY-NOTICES, `doctor.sh`, `design-audit`,
  `art-department` house style, `mechanisms.md`) now point at story-forge.
- `photo-to-3d-loop`: picked up the 2026-08-19 controlled-trial results (per-part numeric feedback beats
  visual-only about 4x, tag the best iterate, IoU is a trend tracker not a gate, structural mesh checks)
  and the corrected VIGA attribution. These edits had only ever existed in a locally installed copy.

### story-forge 0.2.4

- story-forge's `clean-export`, `de-sloppifier` and `voice` are now the single canonical copies. They already
  contained every improvement from design-forge's copies (the design-forge side had only drifted behind:
  wikilink syntax that does not resolve in a plugin, the older `voice` flow without register sampling, and no
  `edit_diff.py` post-pass safety check).
- Version bump so `claude plugin update` picks up the repo state.

## 2026-08-14

### deck-forge 0.1.0 and 0.1.1, proof-forge 0.1.0 and 0.1.1 (new)

- deck-forge: a deck builder that draws from shapes and an audit that measures the result; 0.1.1 fixed the documented Python entry point and overclaims found in review.
- proof-forge: `render-diff`, which marks where two exports differ.
