# Northern Lights

`5-northern-lights.mmp` is an uplifting trance song, 5:11 long, at 142 BPM in F# minor. The chords are D, E, F#m, C#m, D, A, Bm, C#.

Set the zoom box at the top of the Song-Editor to **25%** or lower to see more of it at once.

| Bars | Time | Section | What plays |
|---|---|---|---|
| 1-16 | 0:00 | Intro | Kick, then chopped "gated" chords fading up from the dark, then hats |
| 17-32 | 0:27 | Groove | Rolling bass under one held chord |
| 33-48 | 0:54 | Groove 2 | The chords start moving, the pluck joins at bar 41 |
| 49-64 | 1:21 | Piano breakdown | The tune on piano, low and then high, with strings |
| 65-72 | 1:48 | Theme | The lead takes the tune, starting muffled and opening up |
| 73-80 | 2:02 | Build | Snare and riser, then half a bar of near silence |
| 81-96 | 2:15 | Drop 1 | The tune with everything; harmony joins at bar 89 |
| 97-112 | 2:42 | Dark section | A low riff whose filter opens for 12 bars, then shuts |
| 113-128 | 3:09 | Second breakdown | A slower second tune on piano, then choir |
| 129-136 | 3:36 | Build | Snare and riser again |
| 137-152 | 3:50 | Drop 2 | The tune with a fast high answer in the gaps |
| 153-168 | 4:17 | Lifted drop | The same music, every note two semitones higher |
| 169-184 | 4:44 | Outro | Beat and bass, then only the kick |

## Edit one loop, change every copy

Almost everything that repeats is a **Loop** track: drums, bass, chords, pluck and the lead tune. All blocks on a Loop track play the same notes, so one edit changes them all.

1. In the Beat+Bassline Editor, pick `Loop: Theme` from the box at the top.
2. Find the **Lead** row, right-click its notes and choose **Open in piano-roll**.
3. Move a note. It changes in the theme section and in drops 1 and 2.

The lifted drop has its own loop, `LIFTED: everything up 2 semitones`, so make the same change there if you want it to match. The piano, strings, choir and effects are ordinary blocks in the Song-Editor.

## Three things to try

1. **Hear what the key lift does.** Play from bar 145 through bar 153. Moving the whole tune up just before the end is an old trick for making the last drop feel bigger.
2. **Hear what the gate does.** Mute `Loop: Gate groove` and play the intro. Those chopped chords are one held chord with pieces cut out of it.
3. **Redraw a sweep.** The `Sweep` tracks open and close filters. Double-click a block on `Sweep: dark riff filter` and drag the line.

The `Pump` track dips the synths on every kick. Mute it to hear the difference.

MIDI for each part is in [`midi/northern-lights/`](../midi/northern-lights).
