# Development

## Layout

| Path | What |
|---|---|
| `src/params.json` | THE table: every param, page, preset and lyric set. Everything below is generated from it. |
| `src/settings-schema.json` | Engine and Buffer, as per-module settings (Schwung Manager writes `config.json` beside the module; the render thread reads it) |
| `tools/gen.mjs` | → `src/module.json`, `src/dsp/params_gen.h`, `engine/crates/chimera-move/src/params_gen.rs`, `src/canvas.js`, `build/contract.json` |
| `build/render_voice.py` | Every page of every mode through the host's own page renderer → `build/voicepng/sheet.png` |
| `src/dsp/chimera_plugin.c` | Plugin API v2: the param mirror, presets/state, and the render thread with its rings |
| `engine/crates/chimera-move/` | The performer (keys → spoken lines, sung syllables, vowels; the Vowel path and pressure), the output limiter, a C ABI |
| `src/web_ui.src.html` | The Remote UI (schwung-manager's browser page for the slot); `gen.mjs` builds `src/web_ui.html` from it with the param table, pages, words and preset names embedded. See "Remote UI" below |
| `src/canvas.src.js`, `src/mouth_keys.json` | The drawn pages (Line, Lyrics, the mouth); `gen.mjs` builds `src/canvas.js` from them. The mouth's keyframes were measured off a 3D head used only as a reference (`design/vowel-34/`); no model data ships |
| `engine/crates/chimera/` | The CHIMERA engine, vendored from upstream at `engine/UPSTREAM_COMMIT`, with the Move port's changes (`engine/move-port.patch` is the light path's first two commits) |
| `tools/cells.mjs` | Plans every mode's pages with the Move's own `param_pages` code and prints each cell's label and widget |
| `tests/probe.c` | Loads `dsp.so` on the Move outside the host, plays every mode at real-time pace (Speak re-planned while it speaks), checks the live values (Position, the Vowel knob under pressure, the Line page's clock), velocity, state restores (flat v4, nested v3) and the v1/v2 migrations, reports underruns |
| `tests/device_check.py` | Loads the module into slot 0 of the live host through `schwung-testd` (refuses if slot 0 is in use or an overtake tool owns the pads) |

`./scripts/test.sh` runs the performer's tests natively; `--engine` adds the whole engine suite,
which must stay green: the light path is opt-in and the original is unchanged.

## Threading

Every plugin entry point runs on the SPI callback, and one voice costs ~20% (light) to ~60% (full)
of a CM5 core with blocks that spike far above average, so the engine runs on a thread of its own.
It is created in `create_instance` (the host's SCHED_OTHER loader thread), sets itself SCHED_FIFO 10
(below Move's Link Main at 35) pinned to cores 0-2, and renders Buffer blocks ahead into a ring.
`render_block` copies from the ring and posts a semaphore. The callback never waits on the render
thread.

- **Param values are latest-wins**, not queued: a value per id plus a dirty bitmap. A scene or LFO
  writing every block costs nothing, and nothing can be dropped. Writing an unchanged value does
  nothing on either side.
- **The cmd ring** carries only notes, all-notes-off and *picks*, with 64 slots kept for
  note-offs (a note-on that does not fit is dropped whole; a note-off that does not fit silences
  everything).
- **Picks**: choosing a vowel, or turning the Vowel knob, moves the mouth knobs. Only a write
  that changes Pick Vowel or Vowel is a pick; a restored state or a preset sets them quietly (a
  preset then picks its vowel, so its posture wins over the table's default mouth). Every write
  has a generation number, and a pick's results never replace a value written after it, on either
  side: that is what keeps a saved state's mouth when the set reloads.
- **Pad pressure** (poly or channel aftertouch; the hardest-pressed pad held) is latest-wins
  into the render thread. It never moves a knob: the engine's mouth is the knobs plus how far the
  path moves between the Vowel knob and where pressure pushed it.
- **Live values** (`"live": true`; the host reads `<key>:effective` every tick): `position` is
  Sing's cursor and `sweep:effective` the Vowel knob after pressure, both answered from the
  callback's own mirror (a silent slot's render is skipped). `chm_view` carries what Line and
  Lyrics draw; for Speak it says how far into the line the audio already played is, and the page
  counts on from there with its own clock between reads.
- **A panic** in the engine is caught at the C ABI (`panic = "unwind"`); the engine then renders
  silence and `get_error` / `load_error` say so. It never takes the host down.

Measured on a CM5 with the callback pinned to core 3 (`tests/probe.c`, run from a copy of the
module): at most ~22 µs of callback CPU per block, zero underruns through every mode, a body sweep
and a switch to Full through the settings file; a saved mouth and swing survive a restore into a
fresh instance.

## Speak

A key speaks the whole line with the engine's speech planner (`speak.rs`): CMUdict G2P, Klatt
durations, phrase intonation from the punctuation. Planning a sentence allocates and takes
milliseconds, which the render thread cannot spend (it must stay `buffer` blocks ahead), so a
planner thread of its own (SCHED_OTHER: threads inherit the render thread's FIFO policy, so it
sets its own) plans the line whenever its text, the body, Rate or Expression changes, in Speak
mode only. The render thread asks with a channel send and picks the result up between blocks,
never waiting; a key pressed while its line is still being planned waits for it (up to 1 s). The
thread is joined when the engine is dropped, before the library can be unloaded.

- **Pitch**: the line is planned once at 100 Hz and every F0 target is scaled by key / 100: the
  planner's intonation (declination, accents, final fall or rise) is proportional to its base, so
  this is the line planned at the key's pitch, without planning per key.
- **Feeding**: the planned gestures, sorted by when they start acting, go to the voice 250 ms
  ahead of its clock, tagged with the line's tag. A new key releases that tag (gestures under way
  ramp out, those not begun are dropped) and starts again; the score never holds a whole line.
- A spoken line keeps its own plan (`Arc<[Gesture]>`): one planned meanwhile (Rate turned while
  speaking) is for the next key, never mixed into the line being spoken.
- Speech sits ~6 dB under a sung note at the same breath; Speak's output is brought up to match.
- **Mode numbers**: Speak is mode 1, so every later mode moved up one. Saved states carry
  `"v":2`; a v1 state's mode from Vowel on is moved up when it is restored. Page gates in
  `params.json` name modes and `gen.mjs` resolves them, and the mode constants (C and Rust) are
  generated, so a new mode never means renumbering by hand again.

## The light engine (what was traded)

Measured on a CM5 (2.4 GHz, Move running), one voice at 44.1 kHz:

| | Full | Light |
|---|---|---|
| Human voice | 58-65% | ~20% |
| Songbird / Seal / Gator / Elephant | 41 / 69 / 106 / 66% | 14 / 10 / 16 / 29% |

- **Airway at 1x** (88.2 kHz → 44.1 kHz). Stable for all three bodies: the section counts already
  scale with the rate (Courant 0.970 against the 0.971 limit). Costs a top end 5-8 dB brighter at
  4-8 kHz and wider high formants.
- **Geometry coefficients refreshed every 4 samples**, ramped linearly in between. Holding them
  flat turned the steady airflow into a click train at fs/4. Ports driven per sample (glottis,
  syrinx valves) keep the exact per-sample solve, and so does the stability floor of a junction
  next to one: a glottis closed at a refresh and open three samples later would otherwise leave
  that junction without its share of the floor until the next refresh.
- **Tube shape rebuilt every 128 samples** (was 64); the articulators still integrate every 64
  (their semi-implicit step is near its limit for fast gestures at 128).
- **Creatures** at half their rate (songbird 4x → 2x, seal and gator 2x → 1x) with longer
  sections (seal and gator x1.5, elephant x2). A tube's minimum section count yields to the time
  step in light mode: the songbird's beak sections at 2x were shorter than one step of sound and
  its airway went NaN, silently, after the first call.

The engine's speech battery (`chimera diagnose`, `CHIMERA_OS=1 CHIMERA_GEO=4 CHIMERA_DIV=2`)
scores light against full: vowel F1/F2 errors 6-10% both, durations and pitch identical,
unstressed F2 7% → 11%, B3 155 → 245 Hz.

## The beat sync

The pattern follows Move's transport: `transport()` hands the host's beat and tempo to
`BeatPlayer::sync` (a Move-port addition). A re-sync continues from the first step not yet
scheduled, so it never skips or repeats one; it re-anchors when the tempo moves by more than 0.1%
(Move's measured tempo wobbles in its last digits every beat; the first version re-anchored on
every wobble and pushed the pattern ahead of itself, playing nothing), when the phase drifts, or
when the transport jumps. A tempo outside 40-240 bpm is followed at half or double time.

## Not ported

- Singing lyrics to a built-in tune: the keys sing instead.
- The app's visuals (the head cutaway, spectra).
- Korean and Russian lyrics work in the engine, but the Move's keyboard types ASCII.

## Remote UI

`src/web_ui.html` draws every page from the table embedded at generation time (nothing waits on
the manager to render) and talks through `schwung-remote-api.js`. What it depends on:

- **`state` is flat (`"v":4`)**: the manager seeds a browser from `state`, keeping only top-level
  strings and numbers. v3 nested the values under `"p"`; a manager taking the state fast path
  once a declared key (`lyrics`) is present then sent no values at all. The lyrics go last so a
  param key is always found before any text. v1-v3 states still restore.
- **`chm_rui`** (read only, declared nowhere, named by `chm_view`'s `viz.extra_keys`): every
  value as `key=value;`, then `lyrics=` and the text to the end. The host's change notices carry
  only writes, so what the module moves itself (a pick moving the Mouth knobs, Position, the
  Vowel knob under pressure) and lyrics longer than a notice reach the browser this way. A
  manager with the extras pump reads it after every write to the slot and on a 500 ms heartbeat,
  only while a browser is watching.
- **A manager without that pump** (dbxhost's, as of 2026-11-30): the page opens its own socket
  to the manager (same origin) and sends `get_hierarchy` with its component, which answers the
  hierarchy, params and `state` without subscribing (30-340 ms, about five reads). `state`
  therefore also carries `cursor` (Position) and `sweep_live` (the Vowel knob under pressure),
  which a restore ignores. The iframe is not told its slot, so it asks every slot and takes the
  one whose chain_params are Schimera's and whose values match its own. It reads 300 ms after a
  write the module answers by moving knobs (Pick Vowel, Vowel, Fem, Child, a preset), and every
  1.5 s in Sing and Vowel while the page is visible. It stops as soon as a `chm_rui` arrives.
- **Long lyrics come in parts**: the manager carries a browser's write in 256 bytes (NUL
  included) with no fallback for slot params, so a line over 255 bytes is sent as
  `lyrics_part` = `"<n>:<text>"` (n = 0, 1, ...; part 0 starts a line) then `lyrics_commit` =
  its length. Out of order or a wrong length drops the line.
- The page folds typographic punctuation to ASCII and drops other non-ASCII before sending.

