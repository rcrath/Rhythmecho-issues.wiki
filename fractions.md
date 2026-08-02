This is where it gets interesting — and where RhythmEcho differs from other rhythm-sync tools.

**Fractions are not musical notation.** They don't say "a quarter note" or "a dotted eighth." They are a ratio that gets multiplied against the timing of *your* playing, whatever that timing is at any given moment.

> **Delay time = your playing interval × (numerator ÷ denominator)**

This means fractions have no fixed duration. They stretch and compress automatically as your playing speeds up or slows down.


With the sensor tracking your playing, look at the **Fractions** row. At 1/1, the echo lands right on your playing interval — play faster, it gets shorter; play slower, it stretches out. Push the fraction below 1/1 and the echo subdivides your playing into shorter delays. Push it above 1/1 and the echo stretches longer than what you're playing — useful when you want the groove to feel less busy. See [[How It Works]] for the full math once you're past this page.

---
Fractions grid

This is the heart of FAFO mode. Instead of echoing back at the raw interval you just played, RhythmEcho multiplies that interval by a fraction you pick — a numerator on top, a denominator on bottom — to land on a musically related delay time.

Each channel gets its own numerator × denominator grid. A grid-link button gangs channel B to channel A when you want both channels locked to the same fraction.

Quick reference:

| Fraction | Effect |
|---|---|
| 1/1 | Echo lands exactly on your playing interval |
| 1/2 | Echo at half the interval (faster) |
| 2/1 | Echo at double the interval (slower) |
| 3/4 | Between beat and half — dotted feel |
| 7, 11, 13, 17 (denominator) | Prime subdivisions — deliberately non-metric, loping or rushing rather than clean |

For the full formula and worked numeric examples, see [[How It Works]].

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

### Special Uses
#### Primes

The Fractions grid's prime denominators (7, 11, 13, 17) create delay times with no simple relationship to the beat. Because a prime ratio doesn't divide evenly into any common musical value, patterns using primes take many bars before they repeat — producing a dense, reverb-like wash that still stays loosely attached to the rhythm. This is a deliberate special-use feature, not a bug — reach for it when you want something looser and less metric than a clean subdivision.

Fractions just above or below a clean ratio produce a related but subtler effect — a slight "rushing" feel when the echo lands a touch early relative to where a clean repeat would fall, or a "lazy," dragging feel when it lands a touch late. With high feedback and low sensitivity, either primes or these near-miss fractions can build into long, evolving patterns that take many bars to resolve.

**Multi-instance prime reverb:** Run several instances fed by the same sidechain, each set to a different prime denominator — 1/7, 1/11, 1/13, 1/17. Route different instruments through different instances. Each element gets its own non-repeating tail, rhythmically related to the source but never cluttering the others. Adjust Feedback on each instance independently to shape how long each tail sustains.

## Long Delays. 

The maximum delay is 5 seconds. This can be set shorter if you have pauses in the triggers to avoid the first delay on resumption being overlong.  Longer delays are useful for setting up loop-like conditions, as in the [[Reichian presets]].  
## Special use: comb it over!

Very short delays with carefully twe3aked feedback and xfeedback move the delay times into pitched frequencies. The same ratios that make interesting rhythms make interesting and related pitches too.  this rapid delay combined with feedback creates a sort of comb filter that has many creative uses from self-regulating chorus and flange, to detuners and feedback effects.  


> [!NOTE] conjuring a bass line from drums
> **Creative use:** Cross-feeding two instances with fraction-based delay times can produce an entire second musical part out of the rhythm of a first one — for example, deriving a bass-line-like pulse purely from drum timing.

[![Hear RhythmEcho Conjure a Bass Line from the Drums](https://img.youtube.com/vi/fGtvxOLnx_U/hqdefault.jpg)](https://www.youtube.com/watch?v=fGtvxOLnx_U

---

## Special Use: musical constants

At the end of the numerator values sits a blank drop down menu with a bunch of possible musically interesting values: the golden ration, pi, the resonant frequency of the planet, things like that.  you can choose one and it will set but not lock the denominator to 1 and your delay will be the raw delay time times the constant. Click on any numerator and the constant goes back to blank and you are back in integer-land.  

Here is the current list of constants:
- Schuman Frequency: natural resonant frequency of the Earth\
- π
- Golden ratio
- √2 (1.4142) — splits the beat exactly in half "octave-wise": the echo lands at the perfect midpoint between the beat and its double. It's the tritone of rhythm — maximally tense, never resolves to a grid line. Most useful of the bunch.
- golden ratio conjugate (0.618) — the golden cut downward: echoes shorter than the beat by the golden section. Pairs naturally with the 1.618 entry; not reachable from it via integer denominators.
- silver ratio (2.4142) — the golden ratio's denser cousin; same never-repeating character but wider spacing, good for long self-similar echo trails.

Pitch-derived candidates
- semitone (1.0595) — the equal-temperament half-step as a time ratio. Echoes sit just off unison, so repeats slowly comb and phase against the dry signal — a detune-flavored slapback.
- whole tone (1.1225) — same idea, wider; a slightly bolder drift.

Nature/math candidates
- e (2.7183) — the natural decay constant; spacing that matches how things actually ring out and  cool down. Thematically at home next to Schumann.
- √3 (1.7321) — a third irrational "color" between golden (1.618) and 2; three-against something  feel that never locks.

#### see also:  [[RhythmXO]]