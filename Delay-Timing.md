# Delay Timing

RhythmEcho doesn't play back at a fixed delay time — it re-derives the delay from your playing (or a sidechain, or MIDI) continuously. That raw, moving number then passes through a handful of controls before it becomes the delay time you actually hear. This page covers those controls: **Min Delay**, **Max Delay**, the **Fractions** grid, and **Swoop/Snap**. All of them live in FAFO mode.

## Min Delay

Min Delay is a two-thumb slider, one per channel. The left thumb sets a **floor** — the delay time will never go shorter than this. The right thumb sets a **ceiling** — up to roughly 5 seconds. Both thumbs apply *after* the Fractions grid has already divided the detected interval down, so a short subdivision of a long delay time isn't clipped away before it has a chance to exist.

Min Delay does double duty as a **re-trigger guard**. If a hit arrives faster than the floor you've set, RhythmEcho ignores it rather than snapping the delay time to that (probably spurious) interval. This is what saves you when the sidechain or input signal is noisy or spiky — a drum hit with a buzzy attack, a bass note with extra harmonic content, a vocal with a breathy consonant — anything that could otherwise register as multiple hits in quick succession and scramble the delay time. Set the floor above the fastest interval you'd ever want, and stray extra triggers just get filtered out.

## Max Delay

Max Delay is a single ceiling per channel, independent between the two channels. It shares the same slider curve as other delay-time controls: fine resolution in the first 100ms, opening out exponentially toward roughly 5 seconds at the top. Because it's per-channel, you can let one side range further than the other — useful anytime you want channel A and channel B to behave differently rather than mirror each other.

## Fractions

The Fractions grid takes the raw detected interval and multiplies or divides it into musical subdivisions (thirds, dotted values, primes like 7/11/13/17) rather than using the raw timing directly. It sits upstream of Min Delay and Max Delay in the signal path — the fraction math happens first, then the floor/ceiling and re-trigger guard are applied to the result.

The full formula, worked examples, and the prime-denominator special case are covered in [[How It Works]] — this page won't repeat that math.

## Swoop / Snap

When the delay time changes — a new fraction, a new detected interval, anything that moves the number — RhythmEcho can either jump straight to the new time or glide toward it. That glide (with optional overshoot) is **Swoop**; **Snap** is the immediate, no-glide behavior. Together they're the controls for how audible or smooth a delay-time change sounds.

Reach for Swoop when jumpy, sudden delay-time changes are drawing attention to themselves — gliding between times smooths that transition into something closer to a pitch-bend than a hard cut. Reach for Snap when you want every timing change to land immediately and precisely, no glide.

A shared **Before / After / Both / Off** button row controls *where* the glide happens relative to the Fractions math — before the fraction grid divides the interval, after it, both, or neither. One shared **Relative / Absolute** mode toggle per channel pair governs both channels together — there's no separate per-channel version of this mode, they move as a pair.

---

*RhythmEcho is a one-person project — if something here doesn't match what you're seeing, it's worth a bug report rather than an assumption you did something wrong.*
