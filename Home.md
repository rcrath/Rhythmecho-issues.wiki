# RhythmEcho Beta Wiki

A two-decades-in-development idea that finally works: a delay plugin that follows *your* playing instead of locking to a project BPM.

RhythmEcho is a VST3 delay plugin. Feed it any audio — guitar, drums, piano, a synth stab, even pads — and it creates echoes timed to *your* rhythm. Speed up, slow down, go loose or locked tight: the echoes follow. No tempo map, no grid, no sync cable. Just you and the time you're making.

The idea came from listening to J-Dilla loops and Scratch Perry dub mixes where the echo isn't on the click, it's on the feel. The delays are *alive* — they breathe with the track instead of sitting on top of it. That's what this is trying to do.

**Current beta: 0.9.7b-beta**

---

## Quick Links

- [Installation](Installation)
- [Controls Reference](Controls)
- [How It Works](How‐It‐Works)
- [Roadmap & Contributing](Roadmap)
- [About](About)
- [Report a bug or request a feature](../issues)

---

## Quick Start

1. **Install** the VST3 for your platform — see [Installation](Installation)
2. Route audio into the **main in** (serves as both echo source and rhythm source if nothing else is connected)
3. Optionally route a separate signal into the **sidechain** — a kick drum, a DI guitar, MIDI — to give RhythmEcho a cleaner rhythm to follow while processing something different through the main
4. Start at **1/1** in the Fractions grid — you'll hear the exact timing of your playing echoed back
5. Try other fractions to multiply, subdivide, or offset the rhythm
6. Use **Plain** or **Fancy** mode to change how the echo sounds when timing shifts

---

## Some Things It's Good For

**DI guitar into a distorted amp sim** — feed the clean DI into the sidechain, process the distorted signal through the main in. The gain staging on distorted guitar confuses most transient detectors; this sidesteps that entirely.

**Drums triggering a synth pad** — route the kick or snare into the sidechain, run your pad through the main. The pad echoes on the drum's rhythm.

**MIDI as a timing source** — any MIDI note-on becomes a timing trigger. RhythmEcho processes whatever audio is in the main in but locks to the MIDI rhythm you're playing.

**Prime-denominator reverb wash** — run several instances, same sidechain, each with a different prime denominator. Dense, rhythmically attached, never cluttered. See [How It Works — Primes](How‐It‐Works#special-uses-primes).

---

## What's New in 0.9.7b-beta

- Fixed installers
- Moved manual to github wiki
- Turn off main as sc when there is an sc or midi signal

---

## About the Beta

RhythmEcho is a solo project — Rich Rath, Way Music. Each build includes a 2-hour active audio timer (it only counts while audio is passing through the main in). When time runs out, grab the latest build from the [Releases page](../releases). Installing a new version resets the timer. This is not an expiring demo — it's a nudge to stay current during active beta development.
