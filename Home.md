# RhythmEcho Beta Wiki

RhythmEcho is a VST3 delay plugin that follows your playing instead of locking to a project BPM. Feed it any audio with clear attacks — guitar, drums, piano, a synth stab — and it creates echoes timed to *your* rhythm. Speed up, slow down, go loose or locked tight: the echoes follow.

**Current beta: 0.9.7-beta**

---

## Quick Links

- [Installation](Installation)
- [Controls Reference](Controls)
- [How It Works](How%E2%80%90It%E2%80%90Works)
- [Roadmap & Contributing](Roadmap)
- [Report a bug or request a feature](../../issues)

---

## Quick Start

1. **Install** the VST3 for your platform — see [Installation](Installation)
2. Route audio into the **main in** (serves as both echo source and rhythm source if nothing else is connected)
3. Optionally, route a separate signal into the **sidechain** — a kick drum, a DI guitar, MIDI — to give RhythmEcho a cleaner rhythm to follow while processing something different through the main
4. Start at **1/1** in the Fractions grid — you'll hear the exact timing of your playing echoed back
5. Try other fractions to multiply, subdivide, or offset the rhythm
6. Use **Plain** or **Fancy** mode to change how the echo sounds when the timing shifts

---

## About the Beta

RhythmEcho is a solo project — Rich Rath, Way Music. Each build includes a 2-hour active audio timer (it only counts while audio is passing through the main in). When time runs out, grab the latest build from the [Releases page](../../releases). Installing a new version resets the timer. This is not an expiring demo — it's a nudge to stay current during active beta development.