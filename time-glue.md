## What is Time Glue?
In RhythmEcho, if you reciprocally [[sidechain]] instruments to each other and are subtle with the delay settings, you get a non-repeating liveliness that pulls the two sounds together in a sort of time domain analogue to what compression does in the amplitude domain. It can really bring a song alive when instruments start interacting this way instead of being self contained. 

The easiest example for me to explain is using a guitar as the sidechain for a drum or groove and one of the same drum or groove as sidechain for the guitar. This allows the drum groove to echo with the rhythm of the guitar and the guitar to adhere ("glue") to the drum groove used as its sidechain. 

BTW, you can just use a whole loop  or full drum kit, it will be busier than a single drum, which may or may not be what you want.  With loops, you can take anything from J Dilla to James Brown and the RhythmEcho sensor will pick it up and apply it, or any of the nearly infinite variations, to the guitar, and the guitar can influence the drum groove right back.  You are not limited two instruments either, but I will leave you to imagine and explore those possibilities.

In [[FAFO]] mode, you can set the sidechain monitor and adjust the HP and LP slider, sensitivity, and Min/Max delay times to focus on the frequency range of the drums that you want to use.  

The time glue method is particularly effective when the two channels are both active (the link channels "L" button is off) for the sidechain settings. Using the the two-channel HP/LP filter slider and the other sensitivity settings in FAFO mode, you can have one drum as the sidechain for Channel A and another on Channel B: 

## Dual Stereo Time Glue
To get stereo time glue, first activate the **[[SC monitor]].**  You will then hear only your input to the sidechain, post filter, but no echo.  Then adjust Channel A of the filter to only pick up bass drum hits and B to only pick up the snare. Although you might not be able to isolate instruments completely, you can change the emphasis enough using the filter and other sensitivity controls so the the onset detector picks up one transient but not (or not always) the other, giving you a different delay time for A and B, which by default is stereo L/R.  The result is a different echo time between left and right channels, that, using our time glue, match one side of the guitar to the kick and the other side to the snare.  This adds a great phase-aligned way of taking a mostly mono signal and adding stereo information to it.

## Compact Time Glue
There is also a more compact version that uses a single plugin instance instead of two if your DAW allows it.  For example, with a drum groove feeding the left SC input and say a rhythm guitar line feeding the right. Then for the mains, put the guitar on the left, so that the drum groove interacts with the rhythm guitar, and the drums on the right, so that they are conditioned by the rhythm of the guitar.  

## A Handy Reminder
Early in the development process, I would put the SC monitor on and forget, and then wonder why the plugin no longer worked. to avoid that, a gray fog descends over everything but the SC input controls when the SC monitor is on and the non-SC controls are inoperable.  When in internal SC (no SC input=main input is what gets sensed) or MIDI mode, the SC monitor is disabled to avoid confusion.

