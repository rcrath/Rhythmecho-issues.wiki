I have done many years of research on how to best detect transients. The better and more accurately RhythmEcho can do that, the better it can track *your* rhythm.

The traditional way, used on gates, transient shapers, de-essers, compressors, and so forth, sets a threshold and once a signal passes the threshold it is considered a transient. This works under certain optimal conditions with careful tuning but we need something way more accurate and faster if we want RhythmEcho to be playable without infinite tweaking.  

I developed my own version of a crest factor algorithm: instead of a threshold, earlier versions of  the onset detector compared the signal over time with a ratio, say 3db over 5 milliseconds, then disregard everything until a downward slope is detected to avoid "chatter" -- multiple firings on the same transient.  Setting a steeper change, say 8db over 5 ms, will be pickier than say a 3db rise in 7 ms.  Leaving those two parameters, slope and time, adjustable worked really well, but with a bunch of research I found something better. 

The approach in today's RhythmEcho does the rise over time thing but for a bunch of different frequencies, giving them a weighted average score that is the most accurate real-time transient detector available. it can pull quiet transients out of loud signals and even pick up the onset of bowed notes or woodwinds, which have much less in the way of traditional transient spikes.

If you want to go deep on what makes RhythmEcho's transient detection the best, see these resources:
Go technical on the onset detector. [[onset-detect-compare]]
For the papers consulted, see [this folder](https://www.dropbox.com/scl/fo/6o9vv5ccc4popt9u2pz1r/AK4xs_ZU4EFYJAq-e2Rab2k?rlkey=rjwbe7wcwl09actxyva2v6ppw&st=32511eqf&dl=0)
