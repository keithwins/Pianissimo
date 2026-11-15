# Wobbling: reading a stuck place by rocking through it

November 14, 2026. Keith and Claude. First version built 261115 (see the last section). Builds on "Wobbles" in docs/practice-agent-261113.md and changes its moves and its look-ahead (see the last section).

## In short

Pia watches where the player hesitates. Around that spot it works a small window of the piece's own notes, back and forth: forward a note, back two, forward two, back one. Once the turn-around is smooth, it moves on a note. Every so often it sweeps back further to check that the earlier part still holds. Because the path is made on the fly from how the player is doing, it can't be played from memory; it has to be read. The aim is reading and playing together, from the very first lesson. As far as Keith knows, nobody has done this before, so it is built to be changed.

## The moves

- **The window** is a few notes around the stuck note. A move is a step through the piece's own notes: forward some, back some.
- **The next move depends on the last.** Played well: bigger steps forward, smaller ones back. A stumble: smaller steps, right around the spot.
- **Moving on:** once the transition is smooth by the current standard (below), the window moves on a note, adding forward.
- **Sweeps back:** every so often it goes back further (around ten notes) and plays forward through, to check the earlier part is still in the eyes and the hands.
- **Back into the piece:** when a sweep goes through smoothly, it rolls on into the piece.
- **A cap**, so it never traps anyone: after a number of rounds without progress, it offers the plain micro-loop or moves on.
- **Only the piece's own notes, in its own key.** Shifting the stuck notes up or down a step (the Nov 13 plan) is not part of wobbling: practising wrong notes in context is to be avoided, perhaps entirely. That idea moves to side trips, below.

## Good enough is relative

- The standard is the player's own, worked out from the record of everything they've played, and this spot's history.
- **A rank beginner** may have rhythm dropped entirely: just the right notes with the right fingers. If they can get through the fingering, they go on through the whole piece that way, then again, tightening each time.
- **Tightening in steps:** fingering, then evenness, then timing against the beat. Before each step, a short friendly word: "You're doing great; let's tighten the timing a little."
- **Timing error bars** (showing how early or late a note was) belong here: the allowed band narrows as the player steadies.

## The staff while wobbling

- The notation normally moves through the piece in groups of bars. While wobbling it unrolls continuously, a few notes ahead of the playing.
- **Flowing:** the notes to come show in mid gray (dark enough to read, light enough to tell apart), well ahead.
- **A stumble:** the gray fades back, leaving the next moves in full black; as the player recovers, the gray creeps back out. It fades rather than snaps, so it doesn't feel like a punishment.
- **The sweep back is the visible event:** a brief highlight on the part being revisited. An easy rock forward looks just like playing.
- **No keyboard hints** during wobbling (from Nov 13): the eyes stay on the staff.

## How far ahead to show: a setting, on purpose

The Nov 13 note said wobble notes should appear at least a bar ahead, because fluent readers keep their eyes ahead of their hands, and notes that appear just in time train note-by-note reading. Today's design collapses to the next note or two at a stumble. And each move depends on how the last one went, so a path can't simply be written a bar ahead. Keith (261114): this is new territory; build it so it can be changed.

So look-ahead is one policy, kept in one place, with presets:

1. **Plan a few moves ahead** (to try first): pia lays out the next three or four moves at once and writes them ahead. A stumble re-plans from there and fades the gray, but never shows less than those moves.
2. **Collapse to one or two notes** at a stumble, regrowing as the player recovers.
3. **By level:** collapse for rank beginners; past that, never less than a beat ahead.

Each pass records which policy was in effect, so they can be compared from the record later. A teacher can set it (the teacher slot in the practice-agent note).

## Blocks: a few iterations laid out at once (Keith, 261115: the first version to build)

Rather than adapting move by move, pia lays out a **block** of several iterations of one wobble pattern at once (say forward 1, back 2, forward 2, back 1, at least twice), written ahead on the staff.

- **Choreography and notes come apart.** A fixed pattern, repeated at least a minimum number of times (2 to start), lets the shape of the movement be learned once; then attention goes to reading the notes. It still can't be played from memory: the notes under the pattern change as the window moves.
- **Adapt at cycle boundaries, not mid-cycle.** Step sizes, the window's position and the pattern change only between iterations, so every change lands at a seam the player can see coming.
- **Never rewrite what's already been read.** Real-time editing only touches iterations beyond the current one and the next (already in the player's eyes). Further ones can be re-planned freely; a change shows with the same gentle fade as the gray future.
- **Written out, seams visible:** the block is one continuous passage on the staff with light marks between iterations, so the pattern shows. No repeat signs; they would remove the reading.
- **A stumble inside a block:** strict wrong-note handling backs up within the block and replays; the block itself is left as it is, and the response comes in the next cycle.
- **Easier to build first:** a block is a fixed fragment, like those the hard-moves drill already makes and draws, so the first version doesn't need the continuously unrolling staff. That stays as the later presentation.
- This replaces look-ahead preset 1 ("plan a few moves ahead") as the first thing to try. The other presets stay as settings.

## Side trips (a separate idea, with room left for it)

Sometimes it makes sense to stop for a moment in the middle of a song to practise a scale, an arpeggio or another figure the passage is built on, then shift smoothly back into the song. Transposed or shifted versions of a pattern belong there, as exercises in their own right, not as altered notes inside the piece. This connects to Drill this and the exercise pool.

## Moments of insight

Wobbling puts the player's attention on a few notes at a time, which is where a harmonic detail lands best. When someone is flowing through a passage they know well, pia can pause the gray future and show a small overlay on the notes just played: the dominant resolving, the same figure a step lower. Once only, and only when fluent: struggle drives the window, fluency drives the insight. Asked as a question first ("notice what this chord does?"), so someone who knows the piece by ear isn't told what they already know. It uses the same machinery as the theorist and the harmony strip already on the list.

## What it needs first

From docs/next-update.md, not built yet:

- Each pass records where it stumbled or went wrong (the step, and the kind: a pause before correct notes, or wrong notes and unevenness).
- Strict wrong-note handling in Wait for me.

Then, in order: the stuck-spot finder; the path maker (the piece's notes, the spot, the player's history and the policy in; the next few moves out, as a plain function that can be swapped); the unrolling staff with the gray future; the look-ahead presets.

## First slice

Wait for me only (no tempo, so moves are easy to insert). One hand at a time. Blocks of at least two iterations, drawn as a fixed fragment; the unrolling staff and the other look-ahead presets later.

## What changed from Nov 13

- **Moves:** rocking through the piece's own notes, not shifted versions of the stuck notes. Shifted versions become side trips, if anything.
- **Look-ahead:** was "at least a bar ahead"; now a policy with presets, to be tried and compared.
- **Staff:** the gray future, fading back at a stumble and regrowing.
- **Standard:** relative to the player, tightened in steps.

## Built 261115: the first version

- **Offered by the coach.** After a pass in Wait for me, a step that stumbled or went wrong in two of the last three passes (or badly in this one) is a stuck spot; the coach card names it ("bar 5, F♯ to G, right hand") with a **Wobble it** button. **Wobble here**, in the Wait for me menu, starts one at the current note by hand. Settings, Practice turns the offers off.
- **Blocks.** A block is two or more iterations of `s-1 s | s-2 s-1 s | s-1 s s+1 | s-2 … s+1` around the stuck note s, built as a short fragment score (as a hard-moves drill is), each run its own bar so the seams show, the piece's fingering carried along. It is played in Wait for me with no key lights: the eyes stay on the staff.
- **Between blocks.** Clean (no wrong notes, no pauses): one sweep from six notes before to three after, then back into the piece just past the spot, waiting for the next note. Rough: another block with one more iteration, up to three blocks, then back into the piece regardless. Wrong notes inside a block back up as strict Wait for me does.
- **Recorded, not scored.** Each block is a `pass` line marked `wob`, and start, block, sweep and return go in as `wobble` lines; blocks earn no points, so they can't be farmed.
- **Limits for now:** one hand at a time (the hand of the stuck note); chords read as one note per hand (top note right, bottom left); Wait for me only, no tempo; the fragment is drawn whole rather than unrolling, so the gray future and look-ahead presets are still to come.
