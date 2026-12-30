# Music

Trance in LMMS. Two songs so far:

- **The first one**, in three sizes (`1-loop`, `2-full-song`, `3-extended-song`): 138 BPM, A minor (Am, F, C, G).
- **[Acid Sunrise](#acid-sunrise)** (`4-acid-sunrise`): 140 BPM, E minor.

## Start here

1. Open `1-loop.mmp` in LMMS and press **Space**. Four bars play round and round.
2. Change something while it plays.
3. Use **File > Save As** to keep your version under a new name, ending in `.mmp`.

![The loop open in LMMS](docs/loop-in-lmms.png)

You only need two windows: the **Song-Editor** on the left and the **Beat+Bassline Editor** on the right (newer versions call it the Pattern Editor). Close the others.

## Five changes to try, easiest first

1. **Mute a part.** Click the green light beside Lead, Pluck or Bass.
2. **Change the beat.** Click squares in the Beat+Bassline Editor to turn drum hits on and off.
3. **Balance it.** Turn the VOL knob on any track.
4. **Change the tune.** Double-click the green Lead block to open its notes. Drag a note to move it, click an empty spot to add one, right-click to delete one. A, B, C, D, E, F and G (the white keys) all fit.
5. **Change a sound.** Click the name Pluck or Lead, open the second tab (the small envelope shape), and turn the FREQ knob under FILTER. Lower is darker, higher is brighter.

## Then the full song

`2-full-song.mmp` uses the same parts laid out as a 1:51 track. Scroll right, or lower the zoom, to see it all.

| Bars | Section | What plays |
|---|---|---|
| 1-8 | Intro | Kick, then the full beat |
| 9-24 | Groove | Bass joins, then the pluck |
| 25-40 | Breakdown | Drums and bass stop, chords and lead enter, snare roll at the end |
| 41-56 | Drop | Everything |
| 57-64 | Outro | Beat and bass, then only the kick |

To rearrange it, drag blocks. **Ctrl+drag** copies one. Drag the right edge of a drum block to repeat it for longer.

## The extended version

`3-extended-song.mmp` grows the same track to 4:52, with a second theme, new chords, a lead harmony, builds and drum fills.

| Bars | Section | What plays |
|---|---|---|
| 1-16 | Intro | Kick, then the full beat |
| 17-48 | Groove | Bass, ride cymbal, then the pluck opening up |
| 49-64 | Breakdown 1 | Chords and deep bass, then the hook |
| 65-72 | Build | Snare speeds up under a noise riser |
| 73-88 | Drop 1 | The hook and its answer, with chord stabs |
| 89-96 | Breather | Beat, bass and pluck |
| 97-112 | Breakdown 2 | New chords (F, G, Em, Am) and the second theme |
| 113-120 | Build | Snare and riser again |
| 121-152 | Drop 2 | The hook, then the hook in harmony, then the second theme |
| 153-168 | Outro | Beat and bass, then only the kick |

## Acid Sunrise

`4-acid-sunrise.mmp` is a separate song, 4:34 long, built around one squelchy riff and a filter that opens and closes on it. The chords are Em, D, C, C, Am, Em, C, B.

Set the zoom box at the top of the Song-Editor to **25%** to see nearly all of it at once.

![Acid Sunrise open in LMMS](docs/acid-sunrise-in-lmms.png)

| Bars | Time | Section | What plays |
|---|---|---|---|
| 1-16 | 0:00 | Intro | Kick and the acid riff, very dark; hats from bar 9 |
| 17-48 | 0:27 | Groove | Bass on the offbeat, the acid slowly opening, then the arp |
| 49-64 | 1:22 | Breakdown | Drums stop; chords and a slow bell version of the tune |
| 65-72 | 1:50 | Theme | The lead plays the tune, starting muffled and opening up |
| 73-80 | 2:03 | Build | Snare speeds up under a riser, then half a bar of near silence |
| 81-96 | 2:17 | Drop 1 | The theme with everything; harmony joins at bar 89 |
| 97-112 | 2:45 | Acid section | The riff returns and follows the chords |
| 113-128 | 3:12 | Second break and build | Bell, then the acid opens fast under the snare |
| 129-144 | 3:39 | Drop 2 | Theme, harmony and acid together |
| 145-160 | 4:07 | Outro | The acid closes again, then only the kick |

### Where the sweeps are

Each purple **Sweep** track sits directly under the part it moves. Its blocks are named with where the filter starts and ends, such as `500 to 1500 Hz`.

| Track | What to listen for |
|---|---|
| Sweep: acid filter | The long one. It takes 44 bars to open, then shuts in 4 |
| Sweep: arp filter | The arp brightening into each drop |
| Sweep: lead filter | The tune coming out of the fog at bar 65 |
| Sweep: riser | Hiss rising for 8 bars before each drop |
| Sweep: downlifter | The same hiss falling, at the start of a section |

Three things to try:

1. **Hear it without the sweep.** Click the green light beside "Sweep: acid filter" to mute it, then play from the start. The riff stays the same shade all the way through.
2. **Redraw it.** Double-click a purple block. Left to right is time, and height is how open the filter is. Drag the dots.
3. **Change the squelch.** Click the name Acid, open the second tab, and turn the **Q/RESO** knob. More makes the sweep whistle; less makes it smoother. Turning FREQ there won't stick while the song plays, because the purple track is moving it.

### The pump

The last track, "Pump", dips the volume of all the synths on every kick and lets them swell back. That breathing feel is a big part of how trance sounds. Mute the track and play a drop to hear what it does.

## MIDI

`midi/` has each part as a four-bar file for use in any music program. MIDI holds notes only, so you choose the sounds after importing. The parts of Acid Sunrise are in `midi/acid-sunrise/`, eight bars each.
