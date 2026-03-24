# How It Works

## The Basic Idea

RhythmEcho listens to how you play and creates echoes timed to your rhythm — not to a metronome, not to the project BPM. Whatever you feed it, it reads the timing of the hits and turns that into delay times. Play faster, the echoes get shorter. Play slower, they stretch out. Go loose, they go loose with you.

- **Main in** — the audio you want echoed
- **Sidechain in** (optional) — a separate signal for RhythmEcho to listen to for timing (a kick drum, a DI guitar, MIDI notes). If nothing is connected here, RhythmEcho listens to the main input for both purposes.
- RhythmEcho calculates delay times that sync with your playing and applies them to the main audio
- Feedback controls how long echoes accumulate

---

## Fractions

This is where it gets interesting — and where RhythmEcho differs from other rhythm-sync tools.

**Fractions are not musical notation.** They don't say "a quarter note" or "a dotted eighth." They are a ratio that gets multiplied against the timing of *your* playing, whatever that timing is at any given moment.

> **Delay time = your playing interval × (numerator ÷ denominator)**

This means fractions have no fixed duration. They stretch and compress automatically as your playing speeds up or slows down.

---

### An Example

Say your hits land every **500 ms** — whatever tempo that is to you internally. RhythmEcho doesn't know or care about BPM. It just knows the interval.

| Fraction | Calculation | Delay time |
|---|---|---|
| 1/1 | 500 × 1.0 | 500 ms — echoes right on your beat |
| 4/1 | 500 × 4.0 | 2000 ms — four times your interval |
| 1/4 | 500 × 0.25 | 125 ms — a quarter of your interval |
| 3/4 | 500 × 0.75 | 375 ms — three-quarters of your interval |

Now say you **double your speed** — your hits are now every 250 ms. You haven't touched anything. RhythmEcho recalculates automatically:

| Fraction | Calculation | Delay time |
|---|---|---|
| 1/1 | 250 × 1.0 | 250 ms — still on your beat |
| 4/1 | 250 × 4.0 | 1000 ms — still four times your interval |
| 1/4 | 250 × 0.25 | 62.5 ms — still a quarter of your interval |

The fractions stay the same. The delays scale with your tempo. **The relationship you set stays constant regardless of how fast or slow you're playing.**

---

### Special Uses: Primes

The Primes section of the denominator row (7, 11, 13, 17) creates delay times with no simple relationship to the beat. Because a prime ratio doesn't divide evenly into any common musical value, patterns using primes take many bars before they repeat — producing a dense, reverb-like wash that still stays loosely attached to the rhythm.

**15/16** creates a "rushed" feel — echoes that consistently land slightly before where the pattern would repeat. **17/16** creates a "lazy" feel — echoes that consistently drift slightly behind. With high feedback and low sensitivity these produce long evolving patterns that take many bars to resolve.

**Multi-instance prime reverb:** Run several instances with the same sidechain, each set to a different prime denominator — 1/7, 1/11, 1/13, 1/17. Route different instruments through different instances. Each element gets its own non-repeating tail, rhythmically related to the source but never cluttering the others. Adjust Feedback on each instance independently to shape how long each tail sustains.

---

## Plain and Fancy Mode

When your timing changes, the delay time updates. *How* that update sounds is what Plain and Fancy control.

**Plain** — The delay time moves to the new value as smoothly and quickly as possible. The **Smooth** control sets how fast. Shorter Smooth = more immediate. Longer Smooth = the delay time morphs gradually, which can produce a subtle player-controlled tremolo effect. This is the mode for the most transparent, tightest rhythmic echo.

**Fancy** — Instead of a snap, the echo fades out before the timing change and fades back in after, using the **Fade** and **Swell** controls. Every timing change becomes a shaped event:

| Fade | Swell | Sound |
|---|---|---|
| Short | Long | Echo swells in after each hit |
| Long | Short | Echo ramps down toward each change |
| Both long | Both long | Eroded, dissolving — much of the echo cut away |
| Both short | Both short | Close to Plain, with a slight offset |

The tradeoff: the longer the Fade time, the more the echo shifts away from the strict beat. On shorter settings this is barely noticeable; on longer settings it becomes a deliberate effect.
