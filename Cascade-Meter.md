# Cascade Meter

A full-width real-time display in the center column that shows what RhythmEcho is doing under the hood — one dot per echo repeat, moving in real time.

## What you're seeing

Every time an onset is detected, a colored dot spawns at center and travels outward: channel A's dots move left, channel B's dots move right. Each repeat spawns a new dot, so a run of echoes shows up as a little procession moving outward together, leaving a fading trail behind it. The hue rotates gently with each new onset, so a fresh phrase reads as a different color from the one before it.

It's purely visual and diagnostic — it has zero effect on the audio. The meter is click-through everywhere except its own on/off button, so it never gets in the way of the controls underneath it.

## What it's actually useful for

- **Your own timing consistency.** Steady, evenly-spaced dot spawns mean you're playing (or feeding) a consistent rhythm. Ragged spacing means your timing — or your sidechain source — is drifting.
- **Sanity-checking the rhythm detector.** If dots are spawning on notes you didn't expect to trigger, or missing ones you'd expect to, that's the [[Delay Timing]] sensitivity or filtering that needs a look, not the meter itself.
- **Watching feedback decay.** As a repeat's trail fades out, you're watching your Feedback/xFeedback setting play out visually — a quick death means low feedback, a long trail means it's carrying a while.
- **Spotting delay-time changes at a glance.** Because dot travel speed reflects the current delay time, a sudden change in how fast dots are moving outward is the fraction grid or Swoop/Snap glide doing its thing — useful confirmation when you're not sure a control actually did anything.

Turn it off from its on/off button if you just want the panel quiet — nothing about the sound changes either way.
