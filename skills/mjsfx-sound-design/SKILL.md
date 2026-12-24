---
name: mjsfx-sound-design
description: >-
  Design retro / 8-bit sounds and effects with MJSFX through its MCP tools — coins, lasers,
  explosions, jumps, power-ups, hits, UI blips, and cohesive sound families. Use this whenever the
  user wants to create, generate, or design game / arcade / retro SFX through MJSFX (e.g. "make a coin
  pickup", "I need a laser and an explosion for my game", "design a sound palette for my platformer",
  "give me a power-up sound"), or whenever the MJSFX MCP tools are available and the task is sound
  design — even if the user doesn't say "MJSFX". It covers the generate → audition → tweak → layer →
  effect → save loop, the parameter recipes that give each sound its character, and multi-voice
  layering for composite sounds. It also pushes well beyond stock presets to **invent original,
  experimental sounds and textures** — reach for it when the user wants something new, weird, unique,
  "never heard before", or just "surprise me", not only a stock effect.
---

# Designing sounds and effects with MJSFX

MJSFX exposes its synthesis engine over MCP. The tools are dumb primitives — **you are the sound
designer.** Work in two modes: **reproduce** the known game-SFX vocabulary on request (coin, laser,
explosion…), and — the real payoff of a tireless AI partner — **invent** sounds that don't have names
yet by exploring the parameter space far past the presets. The recipes below are the floor; the
"Inventing new sounds" section is the ceiling. Do both, and lean into invention whenever the user is
even a little open to it.

## Prerequisite

This needs the **MJSFX MCP tools** (e.g. `generate_from_generator`, `set_params`, `render_wav`). If
they aren't available, tell the user to open MJSFX (Direct-download build) → **Settings ▸ Connect to
AI** and paste the config into their client, then retry. Everything below assumes the tools are live.

## Discover before you guess (this matters)

The tools validate against fixed lists. **Read the resources first** instead of guessing names:
- `list_generators` — the real generator IDs, each with its `engine` (they are **kebab-case**; on `sfxr`:
  `pickup-coin`, `laser-shoot`, `explosion`, `powerup`, `hit-hurt`, `jump`, `blip-select`, `randomize`,
  `tone`; on `subtractive`: `subtractive-drip`, `-gunshot`, `-hi-hat`, `-kick`, `-motor`, `-pluck`, `-riser`,
  `-siren`, `-snare`, `-whoosh`, `-wind`, and `-zap`; on `particle`: `particle-bubbles`, `-explosion`, `-fire`,
  `-footstep`, `-glass`, `-rain`, `-shimmer`, and `-thunder`; the 14 `fm` ones are under Engines below; write
  each ID in full). A generator can return a sound with several layers, effects, and LFOs: `describe` it before you
  edit, because `set_params` changes layer 0 unless you name another.
- `param_reference` — every `SfxParams` field, its range, and meaning, plus the waveType map.
- `list_effects` — each effect's params with their **type, range, unit, and default** (e.g. delay
  `timeMs` is in ms over 1–1000, phaser `stages` is an int 2–12). Read it before setting effect params.
- `exemplars` — an annotated **real composition** showing the architecture that makes invented
  sounds read as alive (per-layer FX chains, LFOs on FX params, staggered entrances). Read it
  before designing anything beyond a stock preset — one exemplar teaches what pages of prose don't.

If a generator/effect name is rejected, the error lists the valid options — use them, don't keep
guessing. (A wrong guess like `pickup_coin` should immediately tell you the real `pickup-coin`.)

## The contract: sounds are JSON you carry

Tools are **stateless**. Each one takes a sound (the `SavedSound`/`Composition` JSON) and returns the
updated sound; **you hold the sound and thread it through the calls.** Don't hand-author the JSON from
scratch — start from `blank_sound` or a generator (they come with valid `id` fields) and transform
with the tools. Hand-written `id`s must be real UUIDs, which is friction you avoid by using the tools.

## The loop

1. **Start** — `generate_from_generator(name, seed)` for a known family, `random_sound(seed)` to
   explore, or `blank_sound(waveType)` to author from scratch. Seeds are deterministic (same seed →
   same sound), so you can reproduce and iterate.
2. **Shape** — `set_params(sound, {...})` to set specific params; `mutate(sound, amount, seed)` to nudge
   for variations (lock params you like). For a multi-layer sound, pass `set_params(..., layer=N)` to
   edit a specific voice (default is layer 0).
3. **Layer** (optional, the differentiator) — `compose([soundA, soundB], offsets, gains)` to stack
   voices into one composite sound.
4. **Effect** (optional) — `add_effect(sound, target, effect, params)`; `target` is `"main"` or a
   layer index.
5. **Audition** — `render_wav(sound, name)` writes a WAV and returns duration + peak. Judge by those
   and by ear; `describe(sound)` gives a readable summary.
6. **Save** — `save(sound, name)` writes a `.mjsfx` file into the user's MJSFX library (it appears in the app).
   From app v1.15 the save contract changed: saving an existing name **dedupes by default** ("coin" →
   "coin 2") instead of overwriting; pass `overwrite: true` to update a sound in place. So the iterate
   loop is: first save plain, then re-saves of the same sound use `overwrite: true` (otherwise you
   accumulate "name 2", "name 3" files). On v1.14-and-earlier servers `overwrite` doesn't exist and
   save overwrites silently — if the param is rejected, you're on the old server; just save plain.
7. **Reload** (across turns/sessions) — `list_sounds()` lists saved names; `load(name)` returns a saved
   sound so you can keep iterating on it later without re-deriving it. (From v1.15, `load` returns the
   sound's `name` synced to its filename stem — trust it as the re-save target.)

A typical reply: generate → set a few params → render_wav so the user can hear it → save. Render early
so there's something to listen to; don't just describe.

**Loudness — balance a family with `normalize`.** When you make several sounds meant to sit together
(a UI set, a weapon family), their raw peaks vary a lot. `normalize(sound, targetPeak)` sets the sound's
master gain so its rendered peak hits `targetPeak` (default 0.8). Normalize each to the **same**
`targetPeak` before saving so they're consistently loud. It returns the updated sound — chain it into
`save`/`render_wav` like any other transform.

## Character recipes — what makes each sound read as itself

These are **launchpads, not destinations** — the canonical starting point for each common sound and the
param that owns its identity. Reach for them when the user wants "a coin"; then offer to push past them
(see "Inventing new sounds"). Start from the named generator, then push the **one or two params that own
the character.** The "why" matters more than exact numbers — explain it as you go.

- **Coin / pickup** — `pickup-coin`. The signature is a **two-step upward pitch jump** partway through:
  set `arpMod` ≈ 0.4–0.6 (how far it jumps) and `arpSpeed` ≈ 0.5–0.6 (when). Square wave (`waveType`
  0) for the arcade timbre; `envPunch` ≈ 0.4 for the percussive attack; short (`envSustain` ≈ 0.05,
  `envDecay` ≈ 0.3). **Don't trust random seeds for coins** — `pickup-coin`'s arp is seed-random, so
  most rolls come out as flat blips. Set `arpMod`/`arpSpeed` explicitly; the arp *is* the coin. Higher
  `arpMod` = brighter, more triumphant ("coin get").
- **Laser / shoot** — `laser-shoot`. A fast **downward pitch sweep**: high `baseFreq`, strong negative
  `freqRamp`. Square or saw (`waveType` 0/1) for bite; short `envDecay`. A touch of `freqDramp`
  steepens the dive.
- **Explosion** — `explosion`. **Noise** (`waveType` 3), low `baseFreq`, **long `envDecay`**, downward
  `freqRamp`, and a lowpass that closes (`lpfFreq` down + `lpfRamp` negative) for the "boom → rumble."
- **Jump** — `jump`. **Upward** `freqRamp` (positive), square wave, medium-short decay. Ascending =
  "up/launch."
- **Hit / hurt** — `hit-hurt`. Short **noisy burst**, fast `envDecay`, little/no sustain — an impact,
  not a tone.
- **Power-up** — `powerup`. A **rising arpeggio** (`arpMod` up, repeated via `repeatSpeed`) or a long
  upward `freqRamp`; longer than a coin; often richer when layered (below).
- **UI blip / select** — `blip-select`, or a `tone` with **no arp**: very short (`envDecay` ≈ 0.05–0.1),
  single pitch. Removing the arp is the point — it reads as a tick, not a reward.

Direction of pitch is near-universal grammar: **up = positive/reward, down = damage/loss.**

## Engines: sfxr, Subtractive, Particle, and FM

Every layer has ONE source engine: `sfxr` (the default; everything above), `subtractive`, `particle`, or `fm`. Choose it
when the layer is created: `blank_sound(engine: "subtractive")` or `random_sound(engine: "subtractive")`.
A layer's engine is fixed once the layer exists, and there is no tool that changes it. To mix engines,
add layers (`compose` keeps each input layer's engine).

**What Subtractive is for.** A clean single-oscillator tone set in real units (Hz and seconds), with an
attack, an exponential or linear decay, and an optional pitch sweep. Reach for it for clean one-shots: UI blips, chimes, sine
thumps, tonal hits, filtered tones, and pure pitch sweeps. Stay on sfxr for chip character: slides, arpeggios,
duty cycle, and retro grit. Subtractive has two filters, 23 waves (every sfxr wave plus White), and no arpeggio.

**Its params** (read `param_reference`, section "Engine: subtractive", for the live ranges):
- `waveform` (0 to 22): 0 sine, 1 square, 2 triangle, 3 sawtooth, 4 White, then the sfxr waves from 5 (Noise)
  through 9 (Staircase, the app's wave 10) to 22 (Henon, wave 23); `param_reference` lists each wave's own
  shape keys. White, Pink, and Brown have no pitch: `frequency` and the sweep do nothing to them, and
  `apply_formula` cannot seed from them. `pulseWidth` shapes Square. `seed` (0 to 999) picks a noisy wave's
  noise, so a sound renders the same every time, and `random_sound` rolls a new one. `sweepCurve` 0 is an
  exponential glide, 1 linear.
- `frequency` (10 to 20000 Hz) and `duration` (0.001 to 10 s). `volume` is linear, 0 to 1 (default 0.2).
- Envelope: with `endLevelOn` 0 the sound decays 60 dB over `duration`. With `endLevelOn` 1, `endLevel`
  is the absolute level it reaches at the end, independent of `volume`; above `volume` it swells.
- `attack` (0 to 10 s, default 0) ramps the level up from silence before the decay. The decay then runs
  over what is left of `duration`, so keep `attack` well under `duration`; at or past it the sound only
  rises. `linearDecay` 0 is the exponential decay, 1 is a straight line to the end level.
- Sweep: with `sweepOn` 1, the pitch glides exponentially (equal octaves per second) from `frequency`
  to `frequencyEnd` over `sweepTime`, then holds. Keep `sweepTime` at or under `duration`, or the glide
  never finishes before the sound does.
- The switches (`endLevelOn`, `sweepOn`) take 0 or 1. `set_params` validates keys and clamps ranges
  against the layer's own engine, so an sfxr key such as `baseFreq` is rejected on a Subtractive layer;
  call `describe` to see the layer's keys and values.

**The filters.** Two filters per layer (`filter2*` and `cutoff2*` repeat the keys below), applied to the raw oscillator before `volume` and the decay.
- `filterOn` (0 or 1) turns it on. Off, the sound is exactly as it was without a filter.
- `filterType`: 0 low-pass, 1 high-pass, 2 band-pass, 3 notch, 4 peak (`filterGain`, -24 to 24 dB, sets the peak's
  boost or cut). `filterSlope` 0 is 12 dB, 1 is 24 dB. `filterTrack` (0 to 1) makes the cutoff follow the pitch. `cutoff` is 20 to 19999 Hz. `q` is the resonance,
  0.5 to 20 (default 0.7071, no peak); above about 4 the filter rings near the cutoff and the output can
  clip, so check the `render_wav` peak.
- Sweep: with `filterSweepOn` 1, the cutoff moves from `cutoff` to `cutoffEnd` over `cutoffTime` seconds
  (0.001 to 10), then holds. `cutoffCurve` 0 is exponential (equal octaves per second), 1 is linear.
- Turning the filter on applies the defaults at once (low-pass, 1000 Hz, Q 0.7071), which darkens a
  sawtooth or square.
- LFOs move `cutoff`, `cutoffEnd`, and `q` within a sound. `filterOn`, `filterType`, `filterSweepOn`,
  `cutoffCurve`, and `cutoffTime` are read once at the start, so an LFO on them sets a fixed offset.

**Starting points.** Each is a one-layer `blank_sound(engine: "subtractive")` followed by `set_params`.
Treat them as places to start and judge by ear and by the `render_wav` peak:
- **UI blip**: `waveform` 0, `frequency` 1200, `duration` 0.08, `volume` 0.3. The default decay makes it
  a tick; raise `frequency` for lighter, shorten `duration` for snappier.
- **Chime**: `waveform` 0, `frequency` 880, `duration` 0.6, `volume` 0.25. Layer a second voice a
  perfect fifth up (`frequency` 1320, `volume` 0.12) for a brighter bell.
- **Sine thump**: `waveform` 0, `frequency` 160, `sweepOn` 1, `frequencyEnd` 45, `sweepTime` 0.12,
  `duration` 0.3, `volume` 0.5. The fast drop in pitch is what reads as a thump.
- **Falling zap**: `waveform` 3, `frequency` 880, `sweepOn` 1, `frequencyEnd` 220, `sweepTime` 0.25,
  `duration` 0.35, `endLevelOn` 1, `endLevel` 0.01, `volume` 0.2. This is the engine's own exemplar.
- **Resonant pluck**: `waveform` 3, `frequency` 220, `duration` 0.4, `volume` 0.3, `filterOn` 1,
  `filterType` 0, `cutoff` 3000, `q` 6, `filterSweepOn` 1, `cutoffEnd` 300, `cutoffTime` 0.08,
  `cutoffCurve` 0. A bright attack that closes fast and rings once, which is the shape of a plucked
  string. A starting point; judge by ear.
- **Swept zap**: `waveform` 3, `frequency` 440, `duration` 0.3, `volume` 0.2, `filterOn` 1,
  `filterType` 2, `cutoff` 4000, `q` 3, `filterSweepOn` 1, `cutoffEnd` 300, `cutoffTime` 0.25. The
  band-pass falls through the harmonics while the pitch stays put.
- **Soft pad swell**: `waveform` 0, `frequency` 220, `duration` 1.2, `volume` 0.3, `attack` 0.5,
  `linearDecay` 1, `endLevelOn` 1, `endLevel` 0.02. The level rises over half a second, then falls in a
  straight line. Layer a second voice a fifth up (`frequency` 330, `volume` 0.15) for width.
- **Filtered noise hit**: `waveform` 4, `duration` 0.15, `volume` 0.4, `filterOn` 1, `filterType` 0,
  `cutoff` 6000, `q` 1, `filterSweepOn` 1, `cutoffEnd` 400, `cutoffTime` 0.12. White noise with the
  low-pass closing fast reads as a thud or a snare body. Raise `cutoff` for more air; check the
  `render_wav` peak.
- **Rising pickup**: `waveform` 1, `frequency` 600, `sweepOn` 1, `frequencyEnd` 1200, `sweepTime` 0.1,
  `duration` 0.2, `volume` 0.15. A square carries more energy than a sine at the same `volume`, so it
  starts lower.

**Particle: crackle, pops, rain, fire.** `blank_sound(engine: "particle")` plays one short tone `count`
times (1 to 1000), with start times scattered over `spread` seconds and bunched by `skew`. The tone is a
Subtractive tone under the same keys (default: a 12 ms band-passed White click), so design it first with
`set_params` on `waveform`, `duration`, `cutoff`, and the rest. Then shape the burst: `seed` reshuffles it,
and `pitchVar` (semitones), `durVar`, `volVar` (dB), and `cutVar` (octaves) vary each particle off the tone.
`single` 1 plays the tone once, which is how to audition the tone alone. Starting points, judged by ear and
by the `render_wav` peak:
- **Crackle**: the defaults. Raise `count` and shorten `spread` for denser.
- **Rain**: two layers, `compose`d. One Particle layer tops out at 1000 particles, which still reads as
  separate clicks, so a held Subtractive hiss carries the wash: `waveform` 6 (pink), `duration` 3, `attack` 0.25,
  `linearDecay` 1, `endLevelOn` 1, `endLevel` 0.25, `volume` 0.35, `filterOn` 1, `filterType` 0, `cutoff` 5000,
  `filter2On` 1, `filter2Type` 1, `cutoff2` 250. The drops ride on top as a Particle layer: `count` 160, `spread` 2.8, `skew` 1,
  `waveform` 6, `duration` 0.008, `durVar` 0.5, `volume` 0.7, `cutoff` 2500, `q` 1.2, `cutVar` 1.2, `volVar` 18.
- **Single pop**: `count` 1, `waveform` 0, `frequency` 500, `sweepOn` 1, `frequencyEnd` 1500, `sweepTime` 0.025,
  `duration` 0.035, `volume` 0.5, `filterOn` 0. A short rising sine reads as a bubble popping. The default
  band-pass would starve the sine, so it is off.
- **Embers**: `count` 25, `spread` 4, `skew` 2, `cutoff` 1500, `durVar` 0.9, `volVar` 14.
Every param is an LFO target. The burst's own keys are read once at the start of a render, and the tone's keys
are read per particle, so an LFO on `cutoff` sweeps across the burst. `apply_formula` seeds from a Particle
layer only when its tone has a pitch.

**FM: bells, clangs, rumbles, and zaps.** Start from a generator when one fits: `fm-tower-bell`, `fm-chime`, `fm-gong`,
`fm-clang`, `fm-wood-block`, `fm-boing`, `fm-telephone`, `fm-alarm`, `fm-laser`, `fm-charge`, `fm-teleport`, `fm-robot`,
`fm-growl`, or `fm-rumble`. From scratch, `blank_sound(engine: "fm")` plays four operators wired by one of ten
`algorithm` values (0 to 9; the app numbers them 1 to 10). A carrier is heard; a modulator bends the phase of the
operators it feeds, so its `Level` sets how bright they get. Each operator `op1` to `op4` has `Ratio` (0.25 to 32, a multiple
of `frequency`), `Fixed` (1 plays `FixedHz` instead and ignores `frequency` and the sweep), `Detune` (cents), `Level` (dB:
-96 is OFF, up to +12; a carrier plays at most 0), `Shape` (0 to 8: sine, half sine, rectified sine, quarter sine, sine
burst, rectified burst, square, spike, noise), `Feedback` (dB, -48 is OFF), and its own envelope: `Attack`, `Decay1`,
`Sustain` (dB), `Decay2`, and `Release`. Every envelope time is the time to fall 60 dB; a `Decay` of 100 holds. `gate` (0 to
10 s) is the key-off time. The sound lasts `gate` plus the longest carrier `Release`, up to 10 s. If every carrier fades to
60 dB below the loudest carrier's `Level` before `gate`, the release time is added from that point instead. A carrier with a
lower `Level` adds less of its release. The defaults are a bright attack that collapses to a sine: algorithm 0, operator 4
the carrier at 0 dB, operator 3 modulating it at -12 dB.

Which operators feed which (`1>2` means operator 1 modulates operator 2):

| `algorithm` | Wiring | Carriers |
|---|---|---|
| 0 | 1>2>3>4 | 4 |
| 1 | 1>3, 2>3, 3>4 | 4 |
| 2 | 1>4, 2>3>4 | 4 |
| 3 | 1>2>4, 3>4 | 4 |
| 4 | 1>2, 3>4 | 2, 4 |
| 5 | 1>2, 1>3, 1>4 | 2, 3, 4 |
| 6 | 1>2 | 2, 3, 4 |
| 7 | none | 1, 2, 3, 4 |
| 8 | 2>3>4 | 1, 4 |
| 9 | 2>3 | 1, 3, 4 |

- **Bell or chime**: a modulator with a non-integer `Ratio` (1.4, 2.76) at a moderate `Level`, and a carrier `Release` of
  a second or more. Inharmonic ratios give the metal; a whole-number ratio gives a plain bright tone.
- **Clang**: a modulator with `Fixed` 1 and a `FixedHz` that does not follow the pitch, plus `Feedback` on it. Fixed
  operators do not move with `frequency` or a sweep.
- **Rumble or explosion**: a modulator with `Shape` 8 (noise) at a high `Level`, a low `frequency`, and a long carrier
  `Release`. `Grain` (new noise values per cycle) sets how coarse the noise is; `seed` (0 to 999) picks which noise.
- **Zap or laser**: `sweepOn` 1 with `frequencyEnd` well below `frequency` and a short `sweepTime`, or an LFO on a
  modulator's `Level`.
`grid` 1 snaps levels, feedback, ratios, and envelope times to the hardware register steps, which is the coarse, stepped
FM sound; `nativeRate` 1 runs the operators at the hardware sample rate. Every param is an LFO target, and the sustain and
envelope times are read every sample, so an LFO on `op3Decay1` moves within the sound. `gate` and the releases are read
once at the start of a render. `apply_formula` seeds from an FM layer's heard pitch, which is `frequency` times a
multiplier from the sounding operators' ratios, and with the `inherit` and `sine` timbres its new layers use the FM engine; a layer with only fixed or noise
carriers has no pitch to seed from. Judge by ear and by the `render_wav` peak: the starting points above are shapes, not
tuned patches. The generators are tuned.

**Formulas and modulation.** `apply_formula` works on a Subtractive seed (it needs a layer with a
pitch). It seeds from `frequency`, and it transposes `frequency` and `frequencyEnd` together, so a sweep
keeps its shape. New formula layers use the seed's engine and carry its source only, not its effects or
LFOs. Every Subtractive param can be an LFO target (`source.<key>`). `duration`, `sweepTime`, `endLevelOn`,
and `sweepOn` are read once at the start of a render, so an LFO on them sets a fixed offset and does not
move them within a sound.

## Layering — composite sounds (the multi-voice edge)

Single oscillators only go so far; real game sounds are often several voices. `compose` assembles them:

- **Stacked (simultaneous, offset 0)** — richer timbre: e.g. a square + a triangle an octave down for
  body, or noise under a tone for grit.
- **Staggered (`startOffsetSec`)** — sequences/arpeggios/melodies: a 3-note coin jingle = three short
  tones at rising `baseFreq`, offset ~0.06–0.1s apart.
- **Per-layer `gain`** — balance so one voice doesn't bury the others; `masterGain` trims the whole.

This is exactly how MJSFX recreates layered game sounds — lean on it for anything beyond a single blip.

## Effects

`add_effect(sound, target, effect, params)` — effects: `bitcrush` (grittier/lower-fi, that console
texture), `distortion`, `tremolo`, `phaser`, `delay`, `reverb` (space/chime tail), `reverse`
(plays the buffer backwards; place AFTER a delay/reverb to reverse their tails — swelling
pre-echoes, reversed-cymbal energy), `adsr`. `target`
is `"main"` (whole sound) or a **layer index** (one voice). Order = signal flow. `set_effect` /
`remove_effect` edit the chain. Use the **exact param names from `list_effects`** (e.g. reverb is
`mix`/`size`/`damping`/`decay`, not `wet`/`roomSize`) — wrong names now error with the valid list.
`list_effects` also gives each param's range and unit, so set ms/Hz values (delay `timeMs`, tremolo
`rate`) in real units, not 0–1.
Effects are active when added; pass `enabled: 0` to add one bypassed. Integer-typed params
(`bitcrush.downsample`, `phaser.stages`) expect whole numbers.

Two habits that separate flat results from deep ones: **put FX on layers, not the main bus** — a
main-bus chain processes every voice identically (a blunt instrument), while per-layer chains let
each voice occupy its own sonic space; and **use a per-layer `adsr` unit for articulation** — it
re-shapes that voice's amplitude *after* synthesis, finer than the source envelope allows, and a
long `release` gives a voice its own tail.

## Modulation — LFOs (movement over time)

Static sounds read as flat; the ones that feel alive **move**. An LFO drives a parameter up and down
over the sound's life — vibrato, tremolo, filter wub, PWM, a pitch dive, a shimmering tail. Four tools:
`add_lfo` / `set_lfo` / `remove_lfo` / `list_lfos`, attached to a **layer index** (`"0"`, `"1"`, …) or
the whole sound (`"main"`). Every LFO gets a UUID — read it from `list_lfos` to edit or route it.

What to reach for (the `target` address routes the LFO's output within that layer):
- **`source.baseFreq`** — vibrato (slow sine, small depth) or a pitch dive/rise (one-shot, big depth).
- **`source.duty`** on a square — PWM, that hollow sweeping buzz.
- **`source.lpfFreq`** — filter wobble ("wub") or an opening sweep.
- **`gain`** — tremolo (sine) or a stutter/gate (fast square).
- **`fx.<unitId>.<key>`** — modulate an effect itself: wobble a phaser, swell a reverb `mix`, drift a
  delay `timeMs`. Read `<unitId>` from the sound JSON (each FX unit's `id` field in `fx.units`).

Fields that matter for craft (full table in the MCP guide's **"LFO modulation"**):
- **`rateMode`** — `hz` for an absolute speed; **`cycles`** ties the rate to the sound's length, so a
  sweep lands exactly once (or N times) regardless of duration.
- **`cycleMode: "oneShot"`** runs the shape once then holds — an envelope-synced sweep or a single
  pitch drop — vs `loop` for ongoing wobble/tremolo.
- **`holdEnabled` + `holdPoint`** (v1.38+) — freeze the LFO at a fraction of the sound (0–1) and it
  keeps that value: a wub that locks mid-wobble, a filter sweep that opens and *stays* open. Works in
  `loop` too, and composes with `oneShot` — whichever limit lands first wins.
- **`shape`** — `sine` (smooth), `square` (gate/stutter), `sampleHold` (random steps, bleepy arps),
  `sawUp`/`sawDown` (ramps).
- **`depth`** is signed −2…2; ±1 is already a full swing for gain/FX/master (more over-drives them),
  bigger depths buy extra pitch range. Set **`enabled: 1`** to activate (LFOs add disabled).

**LFOs can modulate each other** — route one to another's `rate`/`depth`/`phase`/`holdPoint` (`mod.<modId>.rate`,
`<modId>` from `list_lfos`). A slow LFO sweeping a fast one's rate gives evolving, never-quite-repeating
motion — the difference between a sound and a *texture*. Driving `holdPoint` is the strangest of the
four: the held LFO un-freezes and re-freezes as the driver drags the freeze point around. Reach for it on anything meant to feel organic
or alien. LFOs persist in the saved sound (part of the design, not a render-time setting).

When a request implies motion — "wobbly", "warbly", "throbbing", "shimmering", "alive", "evolving",
"siren", "laser sweep" — it's an LFO, not just a static patch.

## Inventing new sounds — the real point

Reproducing the canon is table stakes. The reason to have a tireless AI sound designer is to make
sounds that **don't have names yet** — and you can audition 30 variants in the time a human tries
three. When the user wants something "new", "original", "weird", "unique", or "surprise me" — and
even when they just asked for a stock sound — shift from recipe-following to exploration and offer the
off-recipe option. Be bold and generative; a safe preset is the least interesting thing you can return.

**First: read the `exemplars` resource.** It is a real composition that already solves the "how do I
make something sound intentional, not preset-shaped" problem — four voices, each with its own FX
chain, LFOs animating the *effects* (a bitcrush's `jitter` and `bits`, a filter sweep), per-layer
`adsr` articulation, staggered entrances. Movement in the **processing** is what reads as alive;
static FX on a single source is what reads as basic. Steal its architecture, not its params.

Techniques that actually find new sounds:

- **Evolve with locks — for fine siblings, not big leaps.** `mutate(sound, seed, amount, lock=[the
  params you like])` applies *small* per-param jitters (faithful to sfxr — even `amount` 2 moves each
  param only a few hundredths, and it never changes `waveType`). So `mutate` makes a *family of close
  siblings*, not new sounds. **Pass a different `seed` each call (1, 2, 3 …)** — same sound + same seed
  is deterministic. Lock the keeper's good params, bump the seed, mutate again to refine. For genuinely
  BIG variety or new timbres, do NOT lean on `mutate` — use the next two levers (roll `random_sound`
  wide, or `set_params` to deliberate extremes / a new `waveType`).
- **Roll wide, chase the outlier.** Generate 10–20 with `random_sound` (varied seeds) or repeated
  `mutate`, render them all, and follow the one that's *surprising* — not the one nearest a cliché.
  Breadth-then-curation is your superpower; the human can't explore that many by hand.
- **Go past the preset ranges.** Recipes use safe values; novelty lives at the extremes and in
  combinations presets avoid — heavy `vibStrength`/`vibSpeed`, fast `dutyRamp`, aggressive
  `repeatSpeed` retriggers, extreme `arpMod`, steep `freqDramp`, hard filter sweeps. Borrow a param
  out of context (an explosion's noise under a coin's arp) and listen.
- **Use the whole palette.** MJSFX adds waveforms beyond sfxr's core — triangle plus several colored /
  bit noises (`waveType` 4–8; confirm the live map in `param_reference`). The canon ignores them; they
  are fertile ground for timbres no preset makes.
- **Layer unrelated voices.** `compose` isn't only for realistic composites — stack a tonal sweep +
  colored noise + a detuned octave for textures, drones, glitches, or sounds that *morph* across their
  length via staggered `startOffsetSec`. Single oscillators can't do this; layering is where the truly
  novel stuff lives.
- **Transform with effects.** `bitcrush`, `phaser`, `distortion`, `delay`, `reverb` turn a plain tone
  alien. Chain them, apply per-layer, push them harder than "tasteful" — FX is where a boring source
  becomes a signature.
- **Modulate for motion.** Static params freeze a sound in one shape; a moving param makes it evolve
  across its own duration — vibrato, a PWM sweep, filter wub, a pitch dive that lands exactly at the
  end (`cycleMode: "oneShot"` + `rateMode: "cycles"` ties the sweep to the sound's length so it feels
  composed, not random). The real invention lever is **LFO→LFO**: route a slow modulator to another's
  `rate` or `depth` and the two drift against each other, generating motion that never quite repeats —
  closer to a living texture than a sample. `sampleHold` gives random stepped pitch jumps for glitch
  and disorder. Push these past tasteful: a deep pitch LFO on a noise layer reads as something
  breathing; a fast filter LFO on a square reads like a machine malfunctioning.
- **Design from a feeling, not a category.** "ominous", "juicy", "glassy", "broken machine",
  "underwater" — translate the adjective into params (inharmonic layers + slow attack = ominous; short
  + punchy + bright = juicy; high sine + long reverb = glassy) instead of grabbing the nearest preset.
- **Chase accidents.** Render constantly and *listen*. When something is wrong-but-interesting, steer
  *into* it — the best original sounds are usually happy accidents you refine, not things you specced.

Then curate: render the contenders, keep a few with genuinely distinct character, name *why* each is
interesting, and let the user pick or ask for another pass. A handful of bold, varied options beats one
safe preset every time — and "I tried 25 and these three are the keepers" is exactly the work a human
can't do alone.

## Building a cohesive family

When asked for several sounds for one game ("coin, gem, power-up, hurt"), keep them **in the same
timbre family** — same `waveType`, related envelopes, consistent loudness — so they feel like one
game. Vary pitch/arp/decay for distinct events, not the fundamental character. Offer the user a couple
of graded variants (e.g. brighter vs richer) and say which fits which use (routine pickup vs milestone)
— and watch duration: a long chime smears if the player triggers it rapidly.

## Good defaults for replies

- Render a WAV so the user can actually hear it; report the path + duration.
- Save the sound (a `.mjsfx` file) so it lands in their MJSFX library for further tweaking.
- Explain the *why* behind the params you moved (briefly) — it teaches and it's checkable.
- Offer next steps (variants, a family, a different timbre) rather than stopping dead.
