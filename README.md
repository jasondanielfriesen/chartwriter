[CHANGELOG.md](https://github.com/user-attachments/files/36688165/CHANGELOG.md)
# Chartwriter: Changelog

A ChordPro lyric and chord chart editor for Mac, added to the Dock from Safari. Songs and presets are stored on the Mac. Version numbers match the cache version in `sw.js`.

Files: `index.html`, `sw.js`, `manifest.json`, `CHANGELOG.md`.

## v3: Mac redesign
- Song library is now a sidebar, with All Songs and Recent (last 10 edited) tiles.
- Write, Split and Preview views.
- Slim toolbar: **Add** holds sections and converters; **Share** holds import, export, print and backup.
- Chords and Format share a right panel that can be hidden.
- Dimmed ChordPro tags in the editor and new layered dark mode.

## v2: Setlist look, editor dragging and verse copying
- Same design as Setlist, with Classic, Forest and Ember themes in Auto, Light or Dark, and an interface size setting (⋯ menu).
- Chords are highlighted in the editor and can be dragged between any two letters.
- Hold **Option** while dragging a placed chord to copy it.
- A drop spot before each line's first letter adds an off-beat (lead-in) chord.
- **Copy verse chords** applies one verse's chords to another, matched word by word.

## v1: First release

### Writing charts
- Type ChordPro on the left and see the finished sheet update on the right.
- Buttons to insert Verse, Chorus, Bridge and Note.
- **Convert chords-above-lyrics** turns pasted charts into ChordPro.

### Chords
- Search chords, including slash chords.
- Drag a chord onto any letter in the sheet; drag to move it, double-click to remove it.
- Related chords, chords in the key, and chords used in the song.
- Change key or transpose by half steps.
- Optional Nashville numbers (minor keys are numbered from the relative major).
- **Show chords** checkbox for a lyrics-only view and printout.

### Library
- Search, sort, open, duplicate and delete songs. Edits save automatically.
- Import ChordPro files and export the current song as `.cho`.
- **Export all** and **Restore** for backups of songs and presets.

### Formatting
- Font, size, bold, italic and colour for title, subtitle, headings, lyrics and chords.
- Line spacing, chord gap, section space, page margins, alignment and one or two columns.
- Save, delete and set default presets. Formatting applies to all songs.
- Exported `.cho` files carry the current formatting.
- Print or save as PDF.

## Known limitations
- Songs live only on this Mac. Use **Export all** regularly.
- Uses its own ChordPro reader, so not every directive is supported.
- Fonts you installed yourself may not be available in Safari.

## Not done yet
- Setlist import of `.cho` files (view, transpose, hide chords, formatting).
