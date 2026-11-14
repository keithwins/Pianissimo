# Named fingerings: whose fingering you play with

November 14, 2026. Keith and Claude. Built in version 261114T1256.

## In short

A piece can carry several people's fingering side by side, each under the name of whoever made it. Each player chooses which one to play with. Nothing is merged: fingering is a matter of style, hand size and context, and the aim is to let people play the way they want to play.

## Where it lives: in the score

- **Printed fingering** is never changed.
- **Pianissimo's suggestion** is written as before, in a block labelled "fingering suggested by Pianissimo".
- **A named fingering** is written on the notes it sets, in blocks labelled "Pianissimo fingering layer <id>". The suggestions worked out to fit that person's choices are labelled "Pianissimo fingering layer <id> suggested", so one person's changes never shift what anyone else sees.
- **Each named fingering is described once**, in the score's header (`<identification><miscellaneous>`, field `pianissimo-fingering-layer-<id>`): who made it (the name from Who's playing?), the date (yymmdd), what it started from, and a short note such as "small hands".

Both places are standard MusicXML: `<level>` is the format's way of marking an editorial layer, and `<miscellaneous-field>` is its place for an application's own information. The file stays valid and opens elsewhere.

## How it behaves

- **Choosing.** In the fingering bar (Edit fingering), a list: "The score's own (printed, the rest suggested)", then each named fingering. The list shows only once a piece has a named fingering. Each player's choice is kept per piece, in this browser. With nothing chosen yet: your newest, else unnamed earlier changes, else the score's own.
- **Changing a finger** goes into your own fingering. If you were looking at someone else's (or at the score's own), a new one of yours is made first, starting as a copy of what you were looking at. Theirs stays as it was.
- Choosing the printed finger for a note takes yours away there; the printed one shows.
- **About this fingering** (shown when the chosen one is yours) adds a few words for whoever plays with it.
- **Bring in fingering** takes the score file someone sent (the same piece) and adds the named fingering in it. Notes are matched by hand, pitch and place in the score. Notes that don't line up are left out and counted in the message; if none line up, nothing is added and the message says it was made for a different version. A fingering already in the piece is skipped, so a file passed back and forth doesn't double anything.
- **Sharing yours:** send the score file.
- **Older scores:** fingering saved before this, labelled "fingering chosen in Pianissimo", shows as "Earlier changes (no name)". The first change made to it turns it into a named fingering of yours. A printed finger that an older save had marked as the alternative is read as the printed one again.

## Limits

- **Another key:** fingering in a transposed key is kept in the practice file, one per piece, not per person, for now.
- **Exercises, drills and MIDI files** have no named fingering.
- **Live fingering edit** hides the fingering bar, so whose fingering is chosen with Live off.
- **Edited in other software:** if a score is changed and saved again in other notation software, names and layers may be dropped, and notes may no longer line up. Bring in fingering then reports what doesn't fit rather than guessing.
- **Names aren't checked:** a name is whatever is typed in Who's playing?.
- **The choice is kept in the browser**, not the music folder: on another computer, you choose again.

## Possible next steps

- Two fingerings side by side on a hard passage, to compare (not merge).
- Taking one passage from someone else's into yours.
- A hand-size note in the player's profile, offered when a new fingering is made.
- In the session log: `fing-new`, `fing-from`, `fing-in` (see docs/session-log-format-261113.md).
