# Changelog

*🇮🇹 [Versione italiana](CHANGELOG.it.md)*

All notable changes to **Fase Groove Guitar**.

## [0.20.0] — 2026-12-23

- **Date and time in every file.** Dragged clips, saved MIDI, the whole song, song sections, WAV files, stems, presets and grooves have the date and time in their name, for example `Guitar Groove 124bpm 8 bars 2026-12-23_18-05-42.mid`. Files of one export share the same date; the name of the track in the DAW stays without it. Files already saved keep their name.
- The groove generator knows three more genre rows, outside the browser (used by Fase Groove Arranger): Latin House (montuno chanks and picking), Techno (sparse offbeat stabs, a hypnotic 16th arp) and Electro House (syncopated stabs and power hits); their sections and fills follow Afro and Dance Stabs. The browser and every existing groove stay as they were.

## [0.19.0] — 2026-12-17

- Windows writes the same patterns as macOS and Linux: a lick's bar and step were drawn in one expression, in an order C++ leaves open, and the Windows build placed them elsewhere.

## [0.18.0] — 2026-12-17

- JUCE 8.0.18-security: protection against malformed audio and image files, invalid input from VST3, AU and other hosts, ZIP entries through symbolic links, deeply nested JSON, XML and saved state, and overflows with very large strings and buffers.

## [0.17.0] — 2026-12-11

- A build-up plays at the section's level with a slight crescendo (it started at 0.65, the section at 0.95): a lift lowers the energy, never the level.

## [0.16.0] — 2026-12-04

- Accessibility: buttons and knobs have names for screen readers (their tooltip or caption), from the shared module.

## [0.15.0] — 2026-11-30

- The groove browser's pictures redraw when the groove changes and once a second (it was ten times a second); the velocity view redraws only when something in it moved (it was thirty).
- TEMPO is translated.
- Buttons are reachable with Tab again (a click still leaves the keyboard focus where it was, so the space bar keeps playing).

## [0.14.0] — 2026-11-30

- Random Afro guitars no longer get a chord on the one: when an Afro pattern has no chord lane, the added part is offbeat chanks (the stab on "X..." put a chord with the kick in 73% of seeds).
- The swing table has its Latin House value (0.25).

## [0.13.0] — 2026-11-30

- Swing follows the family's one table (Jackin' 0.72, Afro 0.30, as in Fase Groove Drums).
- Random Afro guitars never strike a chord on the one with the kick (73% did).
- Three new Afro & Latin grooves at the end of the list: Afro Pluck (plucked chord tones around the clave), Afro Palm 16ths (palm-muted root in 16ths) and Afro Answer Lick (offbeat chanks with a lick answering at the end of bar 2). 46 grooves.

## [0.12.0] — 2026-11-28

- Notes ending in a host's count-in or pre-roll (before beat 0) get their note-off: they hung, and through MIDI out they held external instruments too.

## [0.11.0] — 2026-11-28

- The ROOT lane plays the chord's root on the low string (it played the shape's lowest note: the 3rd of a Cmaj7, the 7th of a C7).
- An edited groove keeps the genre it was chosen in: voicings, licks, intros and fills stay.
- The arpeggio uses all four strings on 8ths (it only reached two).
- Fills and turnarounds are counted from the section start; the bass walk heads for the next chord's root and lands a half step away; the octave run tops out on the chord's own fifth (flat on m7b5).
- CHORD COLOUR recolours the chords on screen (your edits included) instead of reloading the progression.
- New chord types m(maj7), dim7 and 7b9; chords can last other than a bar (shared with Fase Groove Arranger).
- Release notes list only this version, with the Windows installer.
- Chords held on the MIDI input are read whole (root and shape together); the bass note decides ambiguous chords (C E G A is C6, C D G is Csus2).
- Uplifting Chords: the up-strum on the 16th after another becomes a down-strum, as a hand alternates. Preset names match their chords (Dark Deep I - bII, Chill Seven, Jazz Turnaround, Dorian Lilt).
- Loading a groove file clears the lanes it does not have and takes its length; the Jackin' preset resets chance and rolls too.
- Audition plays the groove's own voicing colour; the grid redraws only what changed; a dense block never grows the event list on the audio thread; a settings change is ready for the very next block.
- Release builds check that the tag matches the version and the changelog; plug-ins are validated with pluginval.
- The grid follows everything it shows (lights, selected lane, octaves, velocity, chance and roll changed from other panels).
- STYLE and RESET prepare the groove once, not once per setting. Phrygian Deep is named i - bII - i - bvii.

## [0.10.12] — 2026-11-22

- Every render of a song is sample-identical: the pick noise of each note is seeded from the note and velocity.

## [0.10.11] — 2026-11-01

- Fix macOS builds incorrectly requiring the runner OS (macOS 26, or 15 for Arranger). Apply the macOS 11 deployment target before compiler initialization, including existing CMake caches.
- Verify both Intel and Apple Silicon deployment targets and bundle metadata before signing; align the documented minimum to macOS 11+.

## [0.10.10] — 2026-10-26

- Pinned shared-module SHA and complete inventory checked offline and against its canonical source in CI; Lead included in default sync/check.
- Translation catalogs checked for duplicate keys, including multiline entries; intentional common/product overrides remain supported.
- Shared panel drawing replaces identical local helpers; layout, controls and musical generation remain unchanged.

## [0.10.9] - 2026-10-25

- Changing the language keeps the selected item of every menu.
- Link between FaseGroove plugins from the shared module (same Link.xml protocol).

## [0.10.8] - 2026-10-25

- Safer updates: the download is checked (SHA-256, archive paths, size and time limits) and the installed version stays intact if anything fails. Same notice and buttons.
- Translations from the shared FaseGroove module, with a faster lookup. Texts unchanged.

## [0.10.7] - 2026-10-24

- The overview shows the bars as they play, fills and variations included.
- The step lights and the playhead follow the sound without lag: the position is carried forward between audio blocks and drawn at 60 Hz, redrawing only what moves.

## [0.10.6] - 2026-10-24

- Louder guitar: +8 dB of make-up gain under the Volume knob (short stabs read quiet next to piano and drums), with a soft limiter that never passes full scale. Audio export included.

## [0.10.5] - 2026-10-24

- Editor widgets and the update overlay now come from the shared FaseGroove module. Look and sound unchanged.

## [0.10.4] - 2026-10-24

- Lighter internals: parameters read through one shared table, timers on JUCE's TimedCallback (shared FaseGroove module). Sound unchanged.

## [0.10.3] - 2026-10-24

- Genre presets and Total random no longer drop the guitar volume to about -27 dB: the Volume knob keeps your level, so the plugin is audible on its own.

## [0.10.2] - 2026-10-24

- Every random groove has an audible chord part (a few were almost silent).
- The grid lights follow the sound again (they lagged since 0.10.1).
- Shared FaseGroove code now comes from the common module; no change to saved projects.

## [0.10.1] - 2026-10-24

- The groove is built off the audio thread and swapped in: changing a setting no longer allocates memory on the audio thread.
- Lighter editor: redraws and rebuilds only when something changes, presets indexed by genre, unused code removed. No change to the sound.

## [0.10.0] - 2026-10-23

- Random grooves more varied: nearby seeds no longer give near copies, single-lane dice vary the second bar, Jackin' Piano adds 16th pushes, '90s octaves on the beats, Funky & Disco Nile-style 16ths and disco octaves, Gospel 8th-note licks, Dance octaves; busy scratches leave holes.
- Fixed: parameters read without allocating on the audio thread (over 100 allocations per block before); the editor no longer rebuilds the groove 30 times a second.

## [0.9.0] - 2026-10-22

- Random grooves stay in the selected genre: funk and jackin' on 16th chank and scratch, house and '90s on offbeat stabs, garage on 2-step skips, deep and soulful on sparse extended chords, afro on picked clave, neo-soul and chill on laid-back voicings with a lick, dance on short stabs, gospel on 8th strums.
- A new seed changes the groove, and bar 2 is its own bar rather than a copy of bar 1.

## [0.8.0] - 2026-10-22

- Fixed: some generated grooves were silent. A pattern of only weak 16ths on an up-strum, chank or scratch fell to about MIDI 60, and the guide guitar (velocity squared) made that nothing. Every generated bar now keeps a speaking accent. Ghosts stay quieter than the beat, and the offbeat stays the loudest 16th.
- A funk, jackin' or jackin' piano intro that was only a ghost scratch now has one chank on the "&".

## [0.7.0] - 2026-10-22

- Random grooves follow the genre: funk stays on alternate 16ths, gospel on 8ths, afro on tumbao and partido alto, neo-soul and pads stay sparse, dance power sits on the downbeats. Bar 2 answers bar 1.
- Turnarounds and section variations keep that grid, and do not add a lick or a scratch to a genre that does not play one.
- Funky chord dice stay in the funk progressions. Dance stabs have their own minor power vamps.
- A random groove is voiced in the style (shells and drop-2 for gospel and neo-soul, triads for house and dance, small grips for funk). The lick phrase follows the style. Preset grooves keep their voicing.
- Intros, build-ups and mix fills follow the genre: funk keeps the scratch, gospel a soft strum, dance the power chords, pads the swell.

## [0.6.0] - 2026-10-22

- Fixed: "Always" in the grid's Chance menu was read as a roll, so the chance stayed put and the roll was cleared.
- Fixed: "The same chord as..." did nothing for bars 5–8.
- Fixed: an edit on a 2-bar pattern changed only the first half; switching to 4 bars played a stale second half (symbol, velocity, chance and roll).
- Fixed: a slide on beat 1 put its grace note before the start, so it never sounded.
- Fixed: humanize revoiced every stab, slide and chank on the last bar of a phrase. It now does so only now and then, and more often as humanize rises.

## [0.5.0] - 2026-10-20

- Thirteen additional `Arranger:` presets coordinate palettes, articulation and balance with Fase Groove Arranger 0.4.7, including the updated Jackin in the funky/disco direction.
- Previous preset indexes and values remain available; saved projects are not rewritten and the theme and control layout stay unchanged.

## [0.4.0] - 2026-10-19

- Real guitar shapes: every chord type on every root is voiced as a playable shape (one note per string, within four frets, a barre and three fingers), the 3rd and 7th always there. The shapes move with the progression: each chord stays close to the one before.
- Strums: up strums quicker and on the top strings, accents quicker, the middle strings of a down strum loudest, ghost strums on the top strings only, a tiny per-string humanize; a plain strum never takes longer than most of a 16th.
- Chank on the top two strings of the stab (funk style); the muted scratch and ghost strums are dead notes for sampled guitars.
- New PLAYING... menu: Let ring (strums sound until the next chord), Room for bass & piano (no low strings, stabs higher), Push chord changes (the last 8th plays the next chord), Keyswitches for sampled guitars (sustain, palm mute, dead note, slide; notes C-2..D#1) with CC 11 volume swells, also in exported per-lane tracks.
- Slides overlap their target (legato on sampled guitars); a new chord no longer cuts the grace note.
- Fixed: chord tones dropped in some voicings (C# maj9/9/13/6/9 lost the 3rd); the power chord takes the chord's own 5th on diminished and augmented chords; the lick scale follows the chord (dominant, half-diminished, diminished, augmented, sus).
- Fixed: a chord held as an inversion (C/E) was read with the wrong root.
- Fixed: two chord hits on one step (or a big strum over a scratch) cut strings to nothing: they are one strum now, and a string always sounds at least 30 ms.
- Fixed: choosing the relative key (C major to A minor) on the circle or over KEY link moved the chords; a key changed by the host now moves them too.
- Fixed: no memory allocated on the audio thread for chords and notes; octaves stay within the guitar's range; the turnaround bar follows a new random seed; "Lydian Jack" named bVII+.

## [0.3.4] - 2026-10-19

- Preserve early template/push hits at high tempos; regression checks compare different block sizes. README and privacy now describe the existing optional update check.
- Shared Piano/Drums/Guitar control theme: matching buttons, menus, embedded Inter fonts, focus and active states; existing layouts are preserved.
- Note-offs keep the channel used by their note-on, including a channel change while playing.
- Old presets restore defaults for missing parameters instead of inheriting the previous preset.
- MIDI Start and Song Position Pointer replace the old clock position in the current block.
- Equal-time event ordering no longer needs the temporary allocation used by stable_sort.
- Empty audio blocks are handled without invalid sample positions.
- Slow rakes retain all delayed strings with small audio blocks and high tempos. Manual auditions preserve the strum across blocks; All Notes Off also stops guide voices.

## [0.3.3] - 2026-10-19

- KEY shows the key itself ("KEY  A Dorian"); the groove's display is a little narrower to make room. KEY can be switched on before LINK: it works once linked.

## [0.3.2] - 2026-10-19

- Safer exports: every .mid (and .wav) is written to a temporary file first; the one already there is replaced only once the new one is complete (a full disk or no permission keeps the old file).
- Room reserved for very large audio blocks (offline rendering): nothing grows on the audio thread.
- MIDI chord input: the same note struck twice stays held until both are released; All Notes Off lets go of all.

## [0.3.1] - 2026-10-19

- **KEY** beside Sequencer (with LINK on): the same key and scale as Fase Groove Piano; the chords move the shortest way. The panel's title is now just TEMPO.
- Dragging a clip: the window shrinks at once to the small strip of Fase Groove Piano (it waited for the drop before, so it often didn't), and comes back by itself.

## [0.3.0] - 2026-10-19

- **LEAD** (in the guitar part's heading, with LINK on): the guitar plays the main riff and a linked Fase Groove Piano only fills in a chord now and then. Off, or without LINK, nothing changes.
- MIDI export rebuilt: every note paired with its end, a string struck again ends the note before, two lanes on the same note at once give one note, nothing hanging or zero-length.
- MIDI chord input: no memory allocated on the audio thread.
- New tests on every preset groove: clean notes, one track and the tracks per lane alike, the same settings the same clip.

## [0.2.2] - 2026-10-19

- The interface always in the chosen language (some texts stayed in English when the plug-in opened).
- Song window identical to Fase Groove Piano's: orange drag tiles, total on two lines, fills as wide as the row, "Main groove" on the timeline, RESET beside the title.
- Bigger PUSH and SWING knobs in the mixer.

## [0.2.1] - 2026-10-19

- Much lighter interface: the undo history is saved only after an edit (no more snapshots of the whole state twice a second) and the panels refresh 10 times a second, the lights 30.
- While a clip is dragged the window shrinks to a small strip, as in Fase Groove Piano, so the DAW's tracks are in view.
- The song window laid out as Fase Groove Piano's: the three drag tiles, SAVE and CLOSE on one row.
- MIDI export cleaned up: note-offs before note-ons on the same tick, a chord note struck again is ended first, no zero-length or hanging notes. Chords now sound in any instrument as they do in the plug-in.
- Audio thread: no more sorting with allocations in every block.

## [0.2.0] - 2026-10-19

- **174 chord progressions in a browser**, as the grooves': ten categories, every progression with
  its chords in the key. Fase Groove Piano's progressions (built on 13 scales as the piano builds
  them: triads, 7ths or 9ths, chords from outside the scale) and more for the guitar (disco &
  '90s, garage & UK, afro & latin, neo soul & jazz, gospel, circle of fifths).
- **The circle of fifths** of Fase Groove Piano in the browser: change the key, drag a chord onto
  another, see how well the chords follow each other; **NEW ROUND THE CIRCLE OF 5THS**.
- **1 to 8 chords**, one per bar (two rows of slots from five on); chord types m7b5, dim and aug.
- **A smaller window and a big editor.** The main window shows the groove at a glance (click it to
  edit) and, in a second tab, the volume faders; the dice, MY GROOVES, IMPORT, TEMPLATE and CLEAR
  stay there. **EDITOR...** opens the editor over the whole window, as Fase Groove Piano's piano
  roll: transport, a brush (accent, hit, ghost, rake), step grid, velocity, mixer and fill. The
  right-click menu of a step can delete it or move it one 16th left or right.
- **LINK and PLAY: no more stutters** (the beat goes on block by block, following the shared clock gently).

## [0.1.0] - 2026-10-19

The first version: the guitar of the Fase Groove family, with the same interface as
Fase Groove Piano and Fase Groove Drums.

- **43 guitar grooves in 13 genres** (the same as the piano and the drums): offbeat chords, house
  strummers, the Nile Rodgers chicken scratch, disco octaves, highlife picking, montunos, two-step
  chops, gospel strums, neo soul licks, chill swells, dance power chords...
- **12 ways to play a chord**, one per row of the grid: down strum, up strum, stab, chank, muted
  scratch, slide, swell, arpeggio, lick, octaves, power chord, root. Each voiced as a guitarist
  plays it in standard tuning; a new chord stops the one still ringing (one guitar, six strings);
  the muted scratch fills the 16ths between the other hits by itself.
- **Chords:** the key, 18 progressions by genre, four chord slots (one per bar), a die for new
  chords. **MIDI IN**: a chord held on the MIDI input (your keyboard, or Fase Groove Piano's MIDI
  out) is what the guitar plays.
- **The strum:** the time between two strings (0–40 ms), down strums low to high, up strums high to
  low, the rake (`f`) slower; in the guide sound and in the MIDI.
- **Guide guitar:** synthesized plucked strings in four sounds (Clean Funk, Warm Jazz, Disco Chorus,
  Nylon), with tone, reverb and volume.
- **NEW GROOVE** (random grooves by genre, from a few chords to busy 16ths), dice per row and per
  part A-D with locks, **TOTAL** random, **STYLE** setups by genre, **RESET**.
- **Fills** (strum build, octave run, scratch build, chank lift, slide up, stab stutter, lick run,
  arpeggio run, bass walk, swell, drop out, mix, custom), a **big strum** after every fill,
  **variations**, **song sections** and the **song window** with the whole song as one clip.
- **VELOCITY**, **MIXER** (with push / pull and swing per row, **TIMING** feels) and **FILL** views,
  groove **templates**, undo / redo, presets, **MY GROOVES**.
- **MIDI import**: a MIDI file's rhythm into the grid and its chords into the chord slots.
- **Export**: drag the MIDI clip into the DAW (one track or one per row), save `.mid`, WAV export
  (loop, song, stems).
- **LINK** with Fase Groove Piano and Drums: the same genre, swing, tempo and play button, on the
  same beat.
- Interface in 6 languages, automatic updates, Windows installer.
