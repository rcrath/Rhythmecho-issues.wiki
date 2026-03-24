# Controls Reference

See also: [How It Works](How‐It‐Works) for the concepts behind the controls.

---

## I/O Mixer (left column)

Three vertical sliders with level meters and numeric readouts.

**In** — Overall level of the signal going into the effect. Unity (0 dB) by default. Adjustable ±12 dB for balancing.

**SC** (Sidechain) — Level of the signal RhythmEcho listens to for timing. By default it mirrors the main input. If you route a separate source — a kick drum, a DI guitar — into the sidechain bus, this controls how hot that signal is fed to the timing detector. This does *not* affect what you hear, only what the plugin follows. Up to 24 dB of gain available if the sidechain source is quiet.

**MIDI trigger** — The MIDI toggle bypasses the audio sidechain entirely. With MIDI on, note-on messages act as the timing triggers instead of audio transients. The main audio input is still what gets echoed — the MIDI signal only sets the timing. This lets you use any MIDI source (a keyboard, a pad controller, a sequencer, another instrument's MIDI out) to drive the rhythm while processing any audio through the main in. The SC slider has no effect when MIDI mode is active.

**Out** — Overall output level after processing. Adjustable ±12 dB.

---

## Row 1 (top right)

**Dly Time (ms)** — Read-only display showing the current delay time in milliseconds. Updates each time RhythmEcho locks onto new timing. The small green LED beside it flashes on every detected hit.

**Dry/Wet** — Blends the original signal with the delayed echo. Full left = dry only; full right = echo only; center = equal mix.

**Feedback** — How long echoes sustain. Low = a single, decaying repeat. High = long accumulating tails. At maximum, feedback saturates warmly rather than running away. If the echo gets complex and loses its relationship to your playing — especially after changing fractions while playing — slide Feedback to 0 and build it back up. This is a known artifact of changing fractions mid-play, being addressed in v0.9.8.

**Mode** — Switches between **Plain** and **Fancy**. See [How It Works](How‐It‐Works#plain-and-fancy-mode) for what these do.

**Smooth** *(Plain mode only)* — How quickly the delay time snaps to a new value when new timing is detected. Short = immediate. Long = the delay time morphs gradually, which can produce a player-variable tremolo effect. Keep this as short as possible while avoiding any roughness in the sound.

**Fade** and **Swell** *(Fancy mode only)* — Control a fade-out before and fade-in after each timing change. Short Fade + long Swell = ramp-up. Long Fade + short Swell = ramp-down. Both long = eroded, dissolving sound. Both short = approaches Plain behavior with a slight offset.

---

## Fractions (middle section)

**This is the core creative control.** See [How It Works — Fractions](How‐It‐Works#fractions) for a full explanation with examples.

Two rows of buttons:
- **Top row (numerator):** 1 through 17
- **Bottom row (denominator):** 1 through 64, plus a Primes section (7, 11, 13, 17)

**Quick reference:**

| Fraction | Multiplier | Effect |
|---|---|---|
| 1/1 | ×1.0 | Echo exactly on your beat |
| 1/2 | ×0.5 | Echo at half the interval |
| 2/1 | ×2.0 | Echo at double the interval |
| 3/4 | ×0.75 | Between beat and half — dotted feel |
| 15/16 | ×0.9375 | Echoes that feel slightly "rushed" |
| 17/16 | ×1.0625 | Echoes that feel slightly "lazy" |
| 7, 11, 13, 17 denominators | prime ratios | Non-repeating, reverb-wash territory |

---

## Settings (bottom row)

**Antichatter** — Minimum delay time in ms. Any hit that would produce a delay shorter than this is ignored. Useful for filtering out false triggers from rapid ornaments, noisy transients, or fast passages you don't want to chase.

**Sensitivity** — How readily RhythmEcho picks up new hits. Slide right to respond to softer attacks; slide left to respond only to strong, clear hits.

**Comb** — Controls how short the delay time is allowed to get after the fraction calculation. Slide right for very short, closely spaced repeats that add tonal color and pitch. Slide left to keep delays longer and tonally neutral. With short delays and high feedback this resonates at pitches mostly independent of the instrument — serious fun for drum processing.

---

## Other

**Reset** — Returns all controls to factory defaults.

**Time Left in Build** — Counts down the 2-hour active audio period. Displays "EXPIRED" when the build timer runs out and the plugin goes silent. Get the newest build from the [Releases page](../releases).

---

## Stereo Workaround

RhythmEcho is mono in / mono out in 0.9.7b-beta. Full stereo is coming in v0.9.8 ([#10](../issues/10)). Until then:

1. Insert two instances on two separate mono tracks
2. Route the same sidechain signal to both
3. Set a slightly different fraction on each — or the same fraction with slightly different Smooth values — to create stereo width
4. Pan one instance left, one right

Both instances chase the same rhythm so it stays locked to your playing. The slight difference between instances creates the stereo image. Even 1/1 on both with different Smooth values can produce a wide, natural-feeling stereo echo.
