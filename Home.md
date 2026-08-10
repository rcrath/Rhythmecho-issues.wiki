# RhythmEcho: Free the Beats

> [!Skip the intro]
> - [[demo limitations]]
> - [[Installation]]
> - [[Quick-Start]]
>-  [[FAFO]]!

Not sure what RhythmEcho is about? Read on.  Have it installed but have not tried it yet? **PLEASE** go through the brief [[Quick-Start]] tutorial!  

## **Play a rhythm. The echo follows you.**
RhythmEcho listens to how you play and creates echoes timed to your rhythm — not to a metronome, not to a BPM, not synced, not on any grid but the rhythm you give it instead of it giving you. RhythmEcho listens to the timing of what you actually play — or a sidechain input, or MIDI — and continuously re-derives its echo time from that. A timing mirror:  Play faster, the echoes get shorter. Play slower, they stretch out. Go loose, they go loose with you. It's a timing mirror, not a conventional tempo-locked delay. 

you can get wild glitchy runaway sounds that go on forever. Don't let the extremes fool you into thinking that it is only good for mad professor experimental dub outings though. RhythmEcho can also be used so subtly that the effect is practically subliminal, but you will immediately notice its absence when you turn it off.  It can provide just that little extra bit of sparkle, polish, or -- one of the secret weapons -- [[time glue]] that can take your tracks to the next level.  

the [[Cascade Meter]] is more than eye candy, It gives at-a-glance information about what RhythmEcho is doing.  

I am building RhythmEcho for musicians, producers, and sound designers. Designed for performance, elegant in the studio, and a secret soundtrack weapon, if you are a musician or sound artist of any sort you should give it a try (oh, I guess if you are reading this you have!).

![RhythmEcho in Sane mode](images/SANE_0.9.8m.png)

---


## Get oriented

- [[Installation]] — get the plugin running in your DAW
- [[Quick Start]] — first sounds in a few minutes
- [[How It Works]] — the fractions math behind the timing, worked examples, prime-denominator effects
- [RhythmEcho Shorts 1](https://www.youtube.com/watch?v=DIH5A4soU5A) short tutorials. Pick a topic.
- [The guitarist likes it, maybe not the cat though](https://www.youtube.com/watch?v=gWjwU5Jh9SI) there are some fun demos in the tutorials as well.

## Controls

- [[Sane Mode Controls]] — the simplified control set
- [[FAFO Mode Controls]] — the full control set
- [[Envelope Graph]] — shaping each echo's volume over time
- [[Delay Timing]] — Min Delay, Max Delay, and the fractions grid
- [[Reverse and Speed Effects]] — reverse, 2x, 0.5x playback
- [[Output EQ]] — P-mode and X-mode (Baxandall-style tilt) EQ
- [[Stereo and Mid-Side]] — stereo and M/S processing
- [[Cascade Meter]] — the real-time delay visualization

## More

- [[Presets]] — the factory preset bank
- [[About]] — who's behind this
- [[Roadmap]] — what's under consideration
- [Report a bug or request a feature](../issues)] 
> Contents


---

## Some things it's good for

**DI guitar into a distorted amp sim.** Feed the clean DI into the sidechain, run the distorted signal through the main in. Distorted guitar confuses most transient detectors — feeding the detector a clean signal instead sidesteps that entirely.

**Drums triggering a synth pad.** Route a kick or snare into the sidechain, run a pad through the main in. The pad's echoes lock to the drum's rhythm instead of a fixed delay time.

**MIDI as a timing source.** Any MIDI note-on becomes a timing trigger. RhythmEcho processes whatever audio is coming through the main in but locks its echo timing to the MIDI part you're playing.

**Conjuring a second part out of the first.** Feed drums in and let RhythmEcho's echo trail suggest a bass-line-like pull beneath them — the timing mirror turning one part into the shadow of another.

**Prime-denominator reverb wash.** Run a few instances off the same sidechain, each set to a different prime-denominator fraction (7, 11, 13, 17). The repeats never lock into a clean subdivision, so they build into a dense, evolving, non-repeating wash instead of a metronomic echo. See [[How It Works]] for the fractions math behind it.

---
## Releases and roadmap

[Release notes and version history](https://github.com/rcrath/Rhythmecho-issues/releases) 
Roadmap can be found by checking future [milestone](https://github.com/rcrath/Rhythmecho-issues/milestones) issues.

RhythmEcho is a one-person project — Rich Rath, Way Music. [Bug reports and feature requests](https://github.com/rcrath/Rhythmecho-issues/issues), and a little patience are all welcome here. Discuss RhythmEcho on KVR
