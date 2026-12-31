# Space game soundtrack

Nine tracks, each made to loop forever without a gap. The files to put in the game are in [`loops/`](loops). The `.mmp` files here are the LMMS projects they came from.

| Track | Use it for | Length | What you hear |
|---|---|---|---|
| `1-open-space` | Normal levels | 2:24 | Warm pads, a harp like stars going by, slow bells, a soft heartbeat later on |
| `2-black-hole` | Black hole levels | 2:40 | Tones that seem to fall forever, a clock ticking slower and slower, uneasy choir |
| `3-fluid` | Fluid level | 2:25 | Rolling mallets, bubbles, pads that brighten and darken like light through water |
| `4-space-whale` | Space whale level | 2:34 | A huge whale sings, a calf answers, over strings, choir and harp |
| `5-boss-rail-gun-base` | Rail gun base boss | 2:34 | Machinery, an engine bass, and a gun that charges, fires and reloads |
| `6-boss-mothership` | Mothership boss | 2:40 | Organ, war drums, low horns and choir; the harmony keeps circling and never settles |
| `7-boss-flying-saucers` | Flying saucer boss | 2:08 | A swinging B-movie beat with a theremin tune |
| `8-boss-black-hole-monster` | Tentacle black hole monster boss | 2:29 | The black hole level woken up: the falling tones return, the clock now speeds up, and tentacles slither from side to side over a lurching beat, growls and roars |
| `9-bug-planet` | Bug planet levels | 2:17 | A proud military march with brass, snares and choir, on a desert world where something keeps skittering; halfway through, the swarm takes over |

One short tune, "the call", turns up in all nine: gentle in open space, stretched out near the black hole, hostile at the gun base, enormous on the mothership, wobbly for the saucers, hungry for the monster, and on parade against the bugs. It makes the game sound like one place.

## Using them in the game

- The loops are OGG Vorbis, stereo, 44.1 kHz. Turn on looping for the music in your engine and loop the **whole file**.
- The ends are already joined up, so don't add a fade.
- The five level tracks are at -18 LUFS and the four bosses at -16, so bosses come in slightly louder.

## Changing them in LMMS

Each project opens with the loop markers set to the whole track, so **Space** plays it round and round. The green blocks are ordinary clips.

**The teal blocks are linked loops.** Their notes live in the Beat+Bassline Editor, and every copy of a loop changes when you edit it once. Try it in `5-boss-rail-gun-base.mmp`:

![The rail gun boss open in LMMS](../docs/space-game-in-lmms.png)

1. Click the name **Loop: Charge, fire, reload** on the left. The Beat+Bassline Editor switches to that loop.
2. Change something there, such as moving the "Shot zap" note.
3. All four teal blocks in that row now have your change. (The double shot near the end is a loop of its own.)

To put a loop somewhere new, click an empty spot in its row, or drag the right edge of a teal block to repeat it for longer.

To make a new game file, use **File > Export**, pick OGG and tick **Export as loop (remove extra bar)**. A plain export drops the echo that rings past the end, so the join may be a little more noticeable than in the files here.

Everything uses sounds that come with LMMS. Made and checked in LMMS 1.2.2.
