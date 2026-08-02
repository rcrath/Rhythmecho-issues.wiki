# FAFO Mode Controls

If you haven't already, start at [[Sane Mode Controls]] — FAFO builds on everything there. FAFO ("full control") mode unlocks the rest of the panel: per-channel independence, the fractions grid, and the finer sidechain and output controls that Sane mode hides to keep things simple.

![RhythmEcho in FAFO mode](images/FAFO_0.9.8m.png)

---

## [[fractions]]

---

## SC Filter

A two-handle filter (high-pass and low-pass) that sits ahead of the rhythm detector, covering 20 Hz to 20 kHz. The handles can't cross. This shapes what the detector listens to without touching the audio you actually hear — narrow it down to isolate a kick drum's thump, or a pick attack, so stray content in the sidechain signal doesn't trigger false hits.

## Sensitivity

A stereo threshold control for the onset detector — how hard a hit has to land before RhythmEcho counts it as a new beat. Each channel gets its own per-hit LED flash so you can see what's registering. Turn it down when quiet playing isn't triggering; turn it up when ghost notes or bleed are triggering too often.

## Source switching (Main / Ext SC / MIDI) and SC Mon

A three-way, mutually exclusive switch picks what feeds the rhythm detector:

- **Main** — the detector listens to the same signal you're echoing.
- **Ext SC** — the detector listens to a separate sidechain input instead (a kick track, a click, anything with cleaner timing than the main signal).
- **MIDI** — note-on messages drive the timing instead of audio at all.

**SC Mon** lets you audition whatever the detector is actually hearing (post-filter) by muting everything else — useful for dialing in the trigger source by ear before you commit to it.

## Pan

Per-channel pan, independent per channel with no link button — FAFO mode is where you place each channel's echo in the stereo field separately.

## Send mode

A mode on the Dry control that parks dry level at 0 dB and remembers where it was, so you can flip to full wet for auditioning the echo alone and flip back without losing your dry balance.

## Balance

A separate mono Output control (L–Center–R) sitting alongside the stereo output gain — shifts the overall output balance without touching the per-channel Pan controls.

---

## Areas with their own pages

**Envelope graph** — shapes the echo's volume over each repeat: how it rises in (Attack), sits, and falls off (Decay), drawn by hand rather than set with numbers. Reach for it when a preset's repeats feel too abrupt or too flat and you want to sculpt the shape by eye and ear. See [[Envelope Graph]].

**Min/Max Delay and Swoop/Snap** — Min and Max Delay set the floor and ceiling the fraction math is allowed to land in, per channel; Swoop and Snap control how the delay time glides or snaps when it changes. Reach for these when repeats are landing too short, too long, or transitioning too abruptly between delay times. See [[Delay Timing]].

**Reverse and speed effects** — reverse plays a captured repeat backward, and 2x/0.5x sweep its playback speed up or down for pitch-shift-like effects. Reach for these for texture and ear-catching variation rather than straight timing. See [[Reverse and Speed Effects]].

**Output EQ** — two modes per channel, a passband chain (HP/LP/BP) or a Baxandall-style tilt EQ, with a live spectrum overlay. Reach for it to shape the tone of the echo itself, separate from the dry signal. See [[Output EQ]].

**Stereo and Mid-Side** — a single button switches Audio In between standard stereo and Mid/Side processing. Reach for M/S when you want to treat the center and sides of a stereo source differently rather than left and right independently. See [[Stereo and Mid-Side]].
