# Pianissimo

A piano practice player that runs in the browser (Chrome). Open a MusicXML score, connect a MIDI keyboard, and practise with a staff, falling notes, fingering, sections, simple games and a harmony strip.

Your scores, fingering and practice records stay in a folder on your own computer. Nothing is uploaded.

The library can be searched and filtered by composer, era, key, meter, tempo and your own tags (kept in each piece's sidecar file). Pianissimo suggests tags from what it sees in the notes; you keep or dismiss them. The library also holds generated exercises (scales, arpeggios and patterns in any key, five-finger patterns, and chord progressions) that play like any piece. A section of a piece can be turned into a matching drill, and Wait for me can listen through the microphone when there is no MIDI keyboard. See `docs/` for the design notes.

**Use it:** https://keithwins.github.io/pianissimo/ (once Pages is switched on)

**Test version:** https://keithwins.github.io/Pianissimo/wobble/ carries work still being tried out (wobbling, strict wrong notes, intervals, key colours, landmark lines). It shares the same browser storage and music folder as the main page, so the library, players and records are the same in both.

Requires Chrome (or another Chromium browser) for keyboard and folder access.

## Privacy

Nothing you play, record or store leaves your computer. There is no server, no account and no analytics. Fonts are bundled in the page. The page loads three code libraries from public CDNs (see THIRD_PARTY.md).

## Scores

The starter pieces are public-domain compositions with notes-only encodings. Details and credits are in [THIRD_PARTY.md](THIRD_PARTY.md). If you contribute a score, it must be public domain or openly licensed, with its source noted.

### Your own scores

Pianissimo is a player, not a distributor. It supplies no music beyond the public-domain starter pieces, and it never fetches, sells or shares scores or links to score stores. Scores you add stay in your browser or your own folder, and you are responsible for having the right to use them.

Pianissimo reads MusicXML and MIDI, not PDF. Free and paid tools online can convert a PDF to MusicXML. For good results, start from a clean, printed score, and check the converted file against the original before adding it. (This is not legal advice; some sellers' terms limit file conversion.)

## License

MIT, see [LICENSE](LICENSE).

## Libraries

`lib/` holds the three outside libraries the test version (`wobble/`) uses, pinned to the versions it was built with: JSZip 3.10.1 (reading .mxl files), OpenSheetMusicDisplay 2.2.0 (the notation) and VexFlow 4.2.3 (the small staff in games). The page loads them from there, so it works offline and no outside copy can be swapped underneath it; a copy of the page served without `lib/` falls back to the same versions on their public CDNs. Imported files over 20 MB are refused, and so is a .mxl whose score would unpack past that.
