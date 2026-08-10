
# Quick Start

> [!NOTE]
> Already installed? Good — if not, see [[Installation]] first.  
> What are the [[demo limitations]]?

Let's learn how RhythmEcho senses your playing, how the fractions shape the echo, how feedback builds it up and tears it down (there is more to this than you might think), and how to sit RhythmEcho in the mix for subtler effects.

## RhythmEcho senses your playing,

When you open RhythmEcho for the first time, or any new instance, you are in Sane Mode on the default 000 preset.  If not there, go there now by clicking Reset in the lower portion of the center panel or choose preset 000 from the preset dropdown.  

Plug your instrument in, leave the preset at the default, and play! 

Right away, RhythmEcho responds well to material with a clear onsets — piano, drums, percussion, guitar, things like that. It also responds well to more subtle transients. It is not threshold or level dependent; it looks for change over time across the frequency spectrum, in the [[most effective transient-sensing algorithm around|onset detector]].  

The LED at the left end of the Sidechain Input volume slider at the top left will blink once every time a transient is sensed. That blink is the [heartbeat](onset-detector) of RhythmEcho, setting the root of the rhythm.  If you have a signal with good transients but the light does not blink, turn up the sidechain input; or turn it down if the light blinks more rapidly than your playing.  We will cover other ways to tune the [[input sensitivity]] of RhythmEcho to your playing, but for now, playing something with transients is the way to go.


> [!NOTE]
> Everything descends from the relationships among [DER BLINKENLICHTEN](https://en.wikipedia.org/wiki/Blinkenlights). But unlike the "real" blinkenlights, DAS RHYTHMECHOEN **IST** FÜR DER GEFINGERPOKEN UND MITTENGRABEN! But let's save that for later, when we will [[FAFO]].  


The default setting will give you a sense of how the echo varies with your playing: try speeding up and slowing down your playing and hear how the echo responds to your rhythms.

With distorted guitars in particular, I find it best to put the direct output of the unamplified guitar signal into the [[sidechain]] (more on that later) and the distorted guitar through the main input. this will allow the rhythm of your playing to control the delay on even the most sludgy stoner doom death screamo djent you can throw at it.  The sidechain does not have to be the same instrument though. Lots of creative and practical options open up from combining the sidechain from one instrument with the echo on another.  

If you run into trouble with, say, an ambient pad, just use the [[MIDI sensor]] in the [[sidechain selector]] row. Then RhythmEcho uses each MIDI note as the transient that we build the echo on.  This is great for pads and strings if you have trouble sensing the audio onsets, or just if you want guaranteed that one note is one onset. 


## Fractions Shape the Echo

Now look at the fractions rows. On the top is a numerator and the bottom is the denominator.  Pick 1/4 and you will hear the delay fire four times for each note you play in a steady rhythm. The steady rhythm is of course not necessary, it is just so you get the hang of how the fractions work. Stay steady but now reverse the order to 4/1: now the echo fires only after you have played four steady notes.. odd numerators over even denominators provide a dotted feel, while numerators played over the 3 denominator will  give you triplets.  

Try different combinations. As you shorten the times, you walk through a lively slapback into comb filter and resonance effects.  In the other directions the delays go from practical to dubby to semi-looping at the longest end.  

Fractions **are not standard time divisions**! They take the time between the LED flashes as their base and then multiply by the fraction ratio.  So, if you play steady quarter notes with the fraction set to 1/1 you get quarter notes out. 1/4 will get you sixteenth notes, and 2/1 will get you half notes. By using the divisions of 2 and 3, you can get dotted notes and triplets too.

> [!NOTE] RhythmEcho has two fully independent channels, A and B (or, as we will see in a moment, Mid and Side). By default they are [[linked|linked channels]] and only show one. Unsetting the link button for any control set exposes both independent channels.


## How Feedback Builds it up (or tears it down)

RhythmEcho will allow you to make over-the-top, runaway, "bad" sounds. with the feedback turned up. This is by design. There are limiters at every important juncture, so you will never clip RhythmEcho, but you can get pretty drastic results with high feedback. In addition, short delays and high feedback moves into resonant comb filter territory. There are fun presets that explore this when you start branching out. At the other extreme, the top delay length is a full five seconds, leading to some interesting possibilities for sparse, loop-like textures that ebb and flow with the feedback set high but not 100%.

## Sitting RhythmEcho in the Mix 

Don't let the extremes fool you into thinking RhythmEcho is only good for mad-professor experimental dub outings, though. RhythmEcho can also be used so subtly that the effect is practically subliminal — but you'll immediately notice its absence when you turn it off. It can provide just that little extra bit of sparkle, polish, or — one of the secret weapons — [[time glue]] that can take your tracks to the next level.

This introduction gives you a core understanding of how the echo works, and this much of RhythmEcho — what I call "RhythmEcho Sane" — will always be free. But you know you want to [[FAFO]], so carry on.

Need a little more structure? Return [[Home]]

![RhythmEcho in Sane mode, preset 000](images/RhythmEcho-Sane-GUI.png)

Watch: [RhythmEcho Quick Start](https://www.youtube.com/watch?v=0nIrJDiXupc)
