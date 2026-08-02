# Stereo and Mid-Side

RhythmEcho is a native stereo plugin — both channels run full independent processing, and a Mid/Side mode sits alongside standard stereo for a different way of splitting the signal. (Older documentation described a mono-only workaround; that no longer applies.)

## Standard stereo (A/B)

By default, Audio In is treated as two independent channels — A (left) and B (right). Each has its own rhythm detection, delay time, envelope shaping, feedback, and EQ. The **Fractions link** button gangs channel B to channel A when you want both sides locked to the same timing; unlinked, each channel can run its own fraction, its own feel, entirely on its own.

## Mid/Side

A single button toggles Audio In between standard A/B and **Mid/Side (M/S)**.

M/S re-encodes the stereo signal into two different channels before RhythmEcho touches it:
- **Mid** — the part of the signal common to both left and right (roughly, what's in the center of the stereo image).
- **Side** — the part that differs between left and right (roughly, the width/ambience).

Instead of shaping left vs. right, you're shaping center vs. width. That's useful when you want to echo the center of a mix (a vocal, a kick, a bass) differently from the sides (room ambience, stereo pads, reverb tails) — or when you want the echoes themselves to build stereo width rather than just repeating what's already there.

Encode happens right after Echo In/output gain on the input side; decode happens right before the Wet gain, so everything in between — rhythm detection, delay engine, envelope, EQ — operates on Mid and Side rather than Left and Right. What comes out the other end is converted back to standard left/right before it reaches Wet.

## What changes when M/S is on

- **Fractions link clears automatically.** In M/S mode the two channels (now Mid and Side) need to run independently — engaging M/S clears the link rather than leaving it in a state that doesn't make sense for the new channel meaning.
- **FAFO sections that don't apply gray out.** Any full-control-view section tied to a stereo-specific concept (left/right-only behavior) that has no meaning in Mid/Side is grayed out rather than left active and misleading.
- Center-column readouts switch from L/R (or A/B) labels to M/S labels so you can see at a glance which domain you're in.

Turning M/S back off returns the plugin to standard A/B stereo; the Fractions link stays cleared until you re-engage it.
