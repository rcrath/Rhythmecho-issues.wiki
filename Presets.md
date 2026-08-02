# Presets

RhythmEcho ships with roughly 65 factory preset slots — including one scratch slot for quick experiments — loosely grouped by style rather than locked into rigid categories. Browsing the bank you'll find clusters built around **Sane** mode basics, **FAFO** deep-end patches, prime-fraction rhythms (7, 11, 13, 17), sidechain-driven setups, and MIDI-driven setups, with slot names giving you a sense of which group you're in.

Because the whole point of RhythmEcho is that it listens to your playing rather than sitting on a fixed grid, presets aren't "sounds" so much as starting configurations — sensitivity, fractions, envelope shape, EQ, source routing. Load one, play into it, and let the delay time move.

## Modified-preset tracking

Touch any control after loading a preset and the preset name picks up a marker — asterisk and italics — showing it's been edited and not yet saved.

Try to switch away from a modified preset and you'll get a prompt: **Save As**, **Save**, or **Discard**. Nothing is thrown away silently in normal operation.

## Performance mode

Performance mode changes that behavior on purpose. With it on, switching presets while you have unsaved edits discards them immediately — no prompt, no interruption. It exists for live use, where a save dialog popping up mid-set is the last thing you want.

If you switch away from unsaved edits by accident with Performance mode on, **Undo** is your recovery path — the edits aren't gone until something overwrites them.

## Undo / Redo

Standard hotkey-driven undo and redo cover your control edits, including recovering from a Performance-mode preset switch.

## Sticky preferences

Some things you don't want reset every time you load a new preset — your monitoring setup, for instance. Sticky preferences let you pin specific controls so they hold their value across preset loads instead of taking on whatever the preset stored. Each is an independent on/off switch in Preferences:

- **Send/Solo**
- **SC filter**
- **Output**
- **Performance mode**

Turn on only the ones you want to survive a preset change; leave the rest to load normally with each preset.

## Hard Reset

Hard Reset is a confirm-gated menu item — it asks before doing anything — that wipes all preferences and the default preset back to factory settings. It does not touch your saved user presets, and it does not touch the demo countdown. It's for getting back to a known-clean starting point, not for clearing your library.

## Preset tour video

[![RhythmEcho Preset Tour: The chapters show its wide range](https://img.youtube.com/vi/KtlMEF_4zQM/hqdefault.jpg)](https://www.youtube.com/watch?v=KtlMEF_4zQM)

This tour was recorded against an earlier beta preset bank, and the bank has since been refreshed — cruft cleaned up, new slots added — so exact slot names and counts have moved on. Still worth a watch for a feel of the range and style across the bank.

---

For the controls behind these presets, see [[Sane Mode Controls]] and [[FAFO Mode Controls]]. For how the fractions in prime-based presets actually work, see [[How It Works]].

Built and maintained by one person — if a preset seems off or a slot name doesn't make sense, flag it on the Issues tab rather than assuming it's intentional.
