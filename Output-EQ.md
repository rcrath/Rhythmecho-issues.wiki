# Output EQ

RhythmEcho's Output EQ shapes the tone of the wet (echo) signal, per channel, right before it hits the Dry/Wet mix. It has two distinct modes, not one EQ with extra knobs — pick the one that matches the kind of tonal work you're doing.

## Two modes

**P-mode** is a passband chain: High-Pass (HP), Low-Pass (LP), and a middle Bandpass (BP) band. This is the surgical tool — carve off rumble below a cutoff, tame harshness above one, or scoop/boost a targeted range in between. Three independent handles, each doing one job at one edge or one point of the spectrum.

**X-mode** is a Baxandall-style tilt EQ: one gesture tips the balance of the whole signal from bass-heavy to treble-heavy (or back), pivoting around a chosen center frequency, plus its own BP band for a targeted scoop or boost on top of the tilt. This is the musical tool — instead of stacking edge cuts, you're leaning the whole tonal balance of the echo one way or the other in a single move.

<!-- VERIFY: exact reasoning for when a player would reach for P-mode vs X-mode below is a plausible audio-engineering rationale, not confirmed from a primary source -->
Reach for **P-mode** when you need to remove or isolate something specific — cutting sub-rumble out of repeats so they don't build into mud, or notching a resonant frequency that's ringing on every echo. Reach for **X-mode** when you want the echoes to simply sit darker or brighter than the dry signal as a broad character choice — vintage-tape-style darkening on later repeats, or an airy lift so the echo tail doesn't get buried under the dry signal.

## The 2D tilt handles

In X-mode, the tilt control isn't a pair of knobs — it's a pair of draggable handles on the response graph itself. Dragging a handle moves two things at once: **pivot frequency** (left/right) and **gain** (up/down). Bass and treble tilt in opposite directions around the pivot, so pushing one handle up naturally pulls the opposite end down, the way a physical tilt/tone control works. The corners can't cross or invert on each other, so you can't accidentally flip the tilt inside-out.

## Live spectrum overlay

The response graph can show a live spectrum analyzer behind the EQ curve, so you're shaping the curve against what's actually coming through, not just eyeballing a static graph. It has four states — **input**, **output**, **both**, and **off** — and you cycle through them with a right-click on the graph. Showing both at once is the fastest way to see exactly what the EQ curve is doing to the real signal in real time.

## Delta button

A small triangle button per channel toggles the **delta** view — an experimental mode that shows the difference between the dry and filtered signal instead of the filtered signal itself, effectively a polarity-invert comparison. It's there for ear-training and troubleshooting a curve (what exactly did that EQ move remove or add), not a mode you'd leave on for normal playing.

## A note on the middle band

Whichever mode you're in, the middle band is called **BP** (bandpass) throughout RhythmEcho — same band, same behavior, in both P-mode and X-mode.

---

See also: [[FAFO Mode Controls]] for where Output EQ sits in the full control layout, and [[How It Works]] for how the wet signal reaches the EQ stage in the signal chain.
