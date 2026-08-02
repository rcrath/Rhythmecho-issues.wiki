# Reverse and Speed Effects

RhythmEcho's repeats don't have to play back the way they came in. **Reverse**, **2x**, and **0.5x** change the direction and speed of the echo itself — turning a straightforward delay into a pitch-bending, backward-swelling sound design tool.

## Reverse

Reverse plays the captured echo backward. Instead of a repeat that mirrors your original attack-decay shape, you get the shape flipped — decay first, attack last.

<!-- VERIFY: Reverse on a percussive source (a snare hit, a picked guitar note) produces a swelling, backward-cymbal-like rise into the transient on each repeat — a classic reversed-reverb effect, but re-derived every time from your own playing rather than a fixed sample. -->

## 2x / 0.5x speed sweeps

2x and 0.5x sweep the playback speed of the repeat up or down and then back, rather than jumping instantly to a new speed. That sweep is what gives them a pitch-shift-like character — the repeat glides through a pitch bend as it changes speed, rather than snapping to a new pitch.

<!-- VERIFY: 2x/0.5x sweeps are well suited to glitchy, pitch-bent textures — chopped-up repeats that lurch up or down in pitch, useful for IDM/glitch-style rhythmic textures or as an ear-catching accent on an otherwise straight delay line. -->

## Freeze

Freeze engages or releases the currently playing repeat without a volume drop. Where some delay effects mute or duck when you grab a repeat and hold it, RhythmEcho's Freeze holds the loop cleanly at full volume, and lets go cleanly the same way.

## How they interact

Reverse and the speed sweeps take turns rather than fighting over the same repeat — each one hands off to the next cleanly instead of one mode locking out the others. This used to be a real bug: reverse could get stuck and permanently block the speed sweeps from taking over. That's fixed — the modes now hand off properly, so you can move between reverse, 2x, 0.5x, and Freeze during a performance without the plugin getting wedged in one state.

Where a splice is genuinely needed — a reverse or speed handoff mid-repeat — the declick engine dips briefly to hide the seam, the same mechanism used for delay-time and Freeze changes. A steady, unchanging repeat still plays at full volume with no dip. See [[Envelope Graph]] for how that dip shaping works.

## Where this fits

These are creative controls, not corrective ones — think of them as an extra performance layer on top of the rhythm-following delay described in [[How It Works]]. Combined with [[Delay Timing]]'s Fractions grid, a reversed or sped-up repeat still lands in a musically related spot rather than an arbitrary one, because it's still built from your detected timing.

---

*RhythmEcho is a one-person project — if you find a way these modes surprise you, good or bad, the Issues tab is the place to say so.*
