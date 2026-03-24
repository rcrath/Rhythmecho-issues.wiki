# Roadmap & Contributing

## What's in 0.9.7b-beta

- Three-input routing: main audio, sidechain audio, and MIDI trigger
- Plain mode (Smooth control) and Fancy mode (Fade/Swell controls)
- Fractions grid: numerator 1–17, denominator 1–64 plus primes
- Antichatter, Sensitivity, Comb controls
- Mono in / mono out (two-instance stereo workaround available — see [Controls](Controls#stereo-workaround))

## New Features Coming in 0.9.8-beta

| # | Feature | Description |
|---|---|---|
| [#3](../issues/3) | Beat lock | A button that freezes the current delay time — turns sensitivity off so RhythmEcho holds whatever rhythm it last locked onto. Click again or adjust Sensitivity to unlock. |
| [#4](../issues/4) | Clear buffer on fraction change | Fraction changes with Feedback > 0 create muddy transitions while old feedback decays. Option to clear the buffer on fraction change for clean transitions. |
| [#5](../issues/5) | LED to anti-chatter | Tie the beat LED to the anti-chatter threshold so it shows only the triggers that actually set a delay, not every detected hit. |
| [#6](../issues/6) | Pre-sidechain filters | Dual HPF/LPF before the timing detector to isolate specific instruments (e.g. LP at 120 Hz to emphasize kick, HP at 1 kHz for hi-hats). Includes a post-filter sidechain monitor. |
| [#9](../issues/9) | Slew and overshoot | Add momentum to delay-time changes — slew for gradual glide, overshoot for bounce. |
| [#10](../issues/10) | Stereo | Full stereo implementation. |
| [#11](../issues/11) | Release and documentation workflow | Stable release pipeline and beta tester documentation (this wiki is part of it). |

## How to Contribute

**Report bugs and request features** — use the [Issues tab](../issues). Search existing issues before opening a new one.

**Get updates** — check the [Releases page](../releases) for the latest build. File an issue if you need something that hasn't been posted yet.

---

RhythmEcho is a solo project. Rich Rath, Way Music ([way.net](http://way.net/rhythmecho)). Party of one, fixed income. Be kind.
