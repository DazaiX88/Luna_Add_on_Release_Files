# Step Sequencer for LUNA

A LUNA Add On, built with UA's `ua-luna-builder` plug-in (`/create-add-on`) and
`@uaudio/luna-builder-sdk` 3.1.3. It brings FL Studio's Channel Rack and Piano roll into LUNA
Studio, adds Ableton Live 13's step-sequencer ideas, and has a Mix window with an SSL-style
console on every channel and a Neve 1073 Color switch. It uses LUNA's own colours, from UA's
`luna-ui-kit` tokens (`luna-tokens.css`).

## Install

- **Quick:** open `Step Sequencer.lunaaddon` with LUNA (3.1.2 or later).
- **From source (live edits):** with the `ua-luna-builder` plug-in installed, run
  `npx ua-builder install` in this folder. Run `npx ua-builder serve` to try it in a browser
  against a running LUNA. In `package.json`, point `@uaudio/luna-builder-sdk` at your copy of
  the plug-in folder, then run `npm install && npm test`.

It opens from **Add Ons > Windows** and shows while a session is open.

## Docking (attach and detach)

The manifest lists `"targets": ["window", "editor"]`. LUNA puts a host switch in the Add On's
header: one click docks it in the editor panel under the Timeline, in place of the Clip
Editor, and one click floats it again as its own resizable window. The window is 1100 x 640 by
default and can't be made smaller than 640 x 300. When docked, the layout gets more compact.

## What's in it

### Channel Rack (FL Studio)
- Each channel is one of the session's LUNA **instrument tracks**. **+ ADD CHANNEL** makes a new one.
- On each row: a mute LED, pan and volume knobs (these are the track's own LUNA controls), the
  mixer-track box (click it to route), the channel button, a select LED, and 16/32/48/64 steps
  in FL's alternating groups of four.
- Click a step to turn it on or off, drag to paint, right-click to clear. You hear a preview
  when the transport is stopped.
- **Right-click the channel button** for FL's channel menu:
  - **Piano roll**, or **Send to Piano roll** when the channel has active steps (this follows
    FL's rule).
  - Rename, Color (LUNA's 16 track colours), Fill each 2/4/8 steps, Clear, Rotate left/right,
    Cut itself, Root note, Swing mix, Open instrument, and Route to own insert.
- Swing, pattern selector, new and clone pattern, and a graph editor for velocity, note
  pitch, release, fine pitch, pan, Mod X and Mod Y.
- While LUNA plays, a step light follows the playhead.

### Ableton Live 13 step-sequencer features
- Per-step **probability**, **repeats** (ratchets), **timing** offset and **note length**,
  set in the graph editor.
- Per-row **length** (polyrhythms, such as a 4-step kick against a 7-step percussion line),
  **rate** (1/8, 1/8T, 1/16, 1/16T, 1/32) and **direction** (forward, reverse, ping-pong,
  random).
- **PASSES** writes the pattern several times in a row, so the probability and random rows
  come out different on each pass. **ROLL** re-rolls them.

### Piano roll (FL Studio)
- Tools, with FL's keys: Draw **P**, Paint **B**, Delete **D**, Mute **T**, Slice **C**,
  Select **E**, Zoom **Z**, Playback **Y**.
- Mouse:
  - Left-click an empty spot to add a note at the last-used length.
  - **Left-click a note again to delete it** (a quick click without dragging).
  - **Hold the left button on a note and drag** to move it (time and pitch). Holding without
    moving changes nothing.
  - **Hold the right edge of a note and drag** to make it longer or shorter (snaps to the grid;
    hold Alt for free length).
  - Right-click deletes, and keeps deleting as you drag.
  - Ctrl/⌘-drag draws a selection box. Shift-drag copies notes. Hold Alt to bypass snap.
  - Note properties: double-click a note with the Select tool (E), or press Enter on selected
    notes. Alt+wheel changes velocity, Ctrl/⌘+wheel zooms,
    and the wheel scrolls.
- Keys:
  - Ctrl/⌘ + A, D, C, X, V, B (duplicate), Q (quick quantize), L (legato), U (chop),
    G (glue), Z / Shift+Z (undo/redo).
  - Shift+Q quantizes start times only, and Shift+I inverts the selection.
  - Shift+↑/↓ moves notes a semitone, and Ctrl/⌘+↑/↓ an octave. Shift or Alt+←/→ nudges.
  - Del deletes. Alt+V shows ghost channels, and Alt+C sets the color group.
  - S and O toggle slide and portamento.
- Tools menu: Quantize, Arpeggiate (Alt+A), Strum (Alt+S), Flam (Alt+F), Limit to key
  (Alt+K), Flip (Alt+Y), Randomize (Alt+R) and Scale levels (Alt+X).
- Snap from 1/6 step to a bar, chord stamps, scale highlighting, 16 note colour groups, ghost
  notes from the other channels, an event editor lane, a ruler that locates LUNA, and keys
  you can click to preview.

### File browser (left side, collapsible)
- Click ◀ to collapse it to a thin rail, and ▶ (or the rail) to open it again.
- **+ FOLDER** asks LUNA to let Add Ons read a folder (for example `~/Music/Samples`). LUNA
  shows its own "Allow Add Ons to Read a Folder" prompt. An Add On can only see folders you
  allow this way.
- Expand folders, or **search** every allowed folder by name. ALL, KITS, ONE-SHOTS and LOOPS
  filter the results; loops are spotted by names like "loop", "break" or "140 BPM".
- Click a sample to preview it.
- **Drag a WAV (or any audio file) onto the Channel rack.** This works from this browser and
  from Finder or Explorer. The whole rack is the drop zone, and it lights up while you
  drag:
  - Dropped on a sample channel, it replaces that channel's sample.
  - Dropped anywhere else, it makes a new channel.
  - Double-clicking a sample does the same. Files dragged from Finder or Explorer work too.
- **LOAD KIT** appears on folders that look like a drum kit. It makes one channel per sound
  (up to 16), in drum order: kick, snare, clap, rim, closed hat, open hat, toms, percussion,
  cymbals.
- **How a sample plays:** LUNA has no sampler that an Add On can load, so a sample channel is
  an **audio track**:
  - Every note the channel plays becomes an audio clip of the sample, cut where the next note
    starts.
  - Velocity becomes clip gain. When steps have velocities other than 100, that's a second
    undo step.
  - Note pitch re-pitches the sample from the root (see Edit MIDI).

### Edit MIDI (right-click any channel > Edit MIDI…)
Opens that channel's notes in the Piano roll without touching its sample. If the channel is
using steps, they become notes first, as with FL's Send to Piano roll, so nothing is lost.

On a sample channel, note pitch works like a sampler:
- C5 (the channel's root note) plays the sample as it is.
- Other notes play re-pitched copies of that channel's sample, where speed and pitch move
  together. Each copy is made once and added to the session.
- Per-step pitch in the graph editor works the same way.

### Sample editor (right-click a channel > Edit sample, or double-click a sample channel)
**Edit sample only ever changes the channel you opened it from.** Two channels can use the
same file, and editing one leaves the other alone. Each channel keeps its own edit, its own
rendered file and its own re-pitched copies. The window title names the channel.
- Opening the editor on another channel switches the window to that channel.
- Dropping a new sound on a channel clears that channel's edit and closes the editor if it
  was showing that channel.
A floating window you can move, resize and maximize, laid out like Ableton Live's audio Clip
View.
- **Clip panel:** Start and End, Loop with Position and Length, and Signature. Positions
  show as bar.beat.sixteenth when Warp is on, and as min:sec:ms when it's off.
- **Audio panel:**
  - Warp and Seg. BPM, which is guessed from the sample's length the way Live does for
    loops.
  - The six warp modes, with Live's controls for each:
    - Beats: Preserve, Transient Loop Mode, Envelope.
    - Tones: Grain Size.
    - Texture: Grain Size, Flux.
    - Re-Pitch: none, and transpose is off as in Live.
    - Complex: none.
    - Complex Pro: Formants, Envelope.
  - REV, HiQ, FADE (a 4 ms clip fade) and RAM.
  - Gain, Transpose (±48 st), Detune (±50 ct), CROP and a volume ENVELOPE.
- **Sample display:**
  - Transient markers, and warp markers: double-click the top half to add one, drag it,
    double-click it to delete it.
  - Pseudo-warp markers on transients, which become real when dragged.
  - Start and end flags, a loop brace, and click-drag time selection.
  - Click the bottom half to scrub. Ctrl/⌘+wheel zooms.
- **Right-click menu:**
  - Warp From Here, Warp From Here (Straight), Warp *n* BPM From Here, Quantize.
  - Insert and delete warp markers and transients, Reset Transients.
  - Crop Sample, Crop Sample to Time Selection, Set Start/End Here, Reverse, Zoom to Fit.
- **Keys:** Space previews. Ctrl/⌘+I inserts a warp marker, Ctrl/⌘+U quantizes, and
  Ctrl/⌘+⇧+J crops to the selection. Del deletes the selected warp marker, R reverses, and
  ←/→ nudges the selected marker.
- **SLICE (sample chopping, as in Live's Simpler Slicing mode and Slice to New MIDI Track):**
  - **Slice By:** Transient (with Sensitivity), Beat (Division from 1/32 to 4 bars), Region
    (a number of equal slices), Warp Markers, or Manual. You can have up to 128 slices.
  - Slices show as numbered lines. Click the lower half to hear a slice, and double-click it
    to add a slice.
  - Drag a slice line to move it, and double-click a slice line to remove it. Moving or adding
    a slice by hand switches Slice By to Manual, as in Live.
  - **Notes pick slices:** slice 1 is C1 (MIDI 36), slice 2 is C#1, and so on. Steps on a
    sliced channel play slice 1, and step pitch picks another slice.
  - **Trigger** plays a slice to its end. **Gate** plays it only while the note is held.
  - Playback is **Poly** by default: every slice rings out, even when they overlap. Choose
    **Mono** in the Playback menu to have each slice stop the one before.
  - **SLICE TO MIDI** writes one note per slice into this channel's Piano roll, in the
    sample's own rhythm at the session tempo.
  - **TO NEW CHANNEL** (Live's Slice to New MIDI Track) makes a new channel with the same
    sample, its slices and those notes, and leaves this channel as it was.
  - In LUNA, each note becomes an audio clip that plays just its slice of the file.
  - RESET goes back to automatic transient slices. The right-click menu also has Insert and
    Delete Slice Marker, and Reset Slices.
- **APPLY** renders the edit, adds it to the session as a new file, and the channel plays it.
  The edit is kept, so you can reopen the editor and change it. **REVERT** goes back to the
  original file.

### Mix window, consoles and multi-out
- There is one strip per channel. Each has an output selector, the console, pan, M/S, a fader
  and a meter.
- Console models: **SSL 9000 J** (with its **E/G EQ switch**), **SSL 4000 G** and
  **SSL 4000 E**. **NEVE 1073** (formerly COLOR) swaps that channel's console for a **Neve 1073**, in the same
  insert slot. Click it again to go back to the SSL.
- The console inserts the real plug-in on the track. It looks for these names, best match
  first:

  | Model | Plug-ins it looks for |
  |---|---|
  | SSL 9000 J | bx_console SSL 9000 J |
  | SSL 4000 G | bx_console SSL 4000 G, SSL 4K G, SSL Native Channel Strip 2 |
  | SSL 4000 E | UAD SSL 4000 E Channel Strip, bx_console SSL 4000 E, SSL 4K E |
  | Neve 1073 | UAD Neve 1073, then any "1073" |

  Bus compressors and Legacy versions are skipped. If nothing matches, the strip lets you
  pick a plug-in from your list.
- **BYPASS** on each console switches its plug-in out of the signal path and back (LUNA's own
  insert bypass, so it is undoable in LUNA). A bypassed console turns its button amber and dims
  its knobs.
- **Each SSL strip is laid out like that console's channel module:**
  - DYNAMICS is on top: compressor with F.ATK; gate (expander/gate with HOLD on the 9000 J).
  - Then FILTERS, then EQUALISER: HF, HMF, LMF and LF bands, plus EQ IN, BYPASS, OPEN
    PLUG-IN and NEVE 1073.
- **Knob colours change with the console:**
  - SL 4000 E ('242 "Black Knob" EQ): HF red, HMF green, LMF blue, LF black, filters white,
    compressor white/grey, gate green, with BELL switches.
  - SL 4000 G ('292 "Pink Knob" EQ): HF magenta instead of red, with ×3/÷3 switches.
  - SL 9000 J: graphite panel and an **E** switch. In G mode it shows the G colours and
    switches; in E mode, the E ones.
- **The Neve 1073 panel** is battleship grey with white legends. It has the red MIC/LINE
  gain knob, dual-concentric HF/MID/LF controls (grey fluted gain knobs inside the frequency
  rings, with the HPF on a blue ring), white EQ and phase (Ø) buttons, and output.
- **The Color button loads UA's native 1073 first:** the UADx "Neve 1073 Preamp and EQ",
  then the UAD-2 "Neve 1073", then UA's Legacy versions, then any other 1073 emulation you
  own.
  - Each Neve strip has a menu to choose a different 1073 plug-in, or any other channel
    strip.
  - The ALL CHANNELS column sets the default Color plug-in.
  - If you have no 1073 at all, the strip tells you and lets you pick one.
- **Faders are drawn like LUNA's:** LUNA's own fader taper and its hash marks and labels
  (from the SDK's `Taper.marks()`), a dB readout above and the meter beside. Double-click a
  fader for 0 dB.
- All knobs and switches move the plug-in's own parameters, matched by name. Brainworx's
  joined-up names such as "EQHiMidGain" are understood. **OPEN PLUG-IN** opens the full
  plug-in window.
- **MULTI-OUT → INSERTS** gives every channel its own aux bus ("Insert N - Name") and routes
  the channel's output to it, like FL's per-channel mixer tracks. LUNA's own multi-output
  instrument tracks appear in the rack as channels too.

## Research notes (what the numbers on the strips come from)

- **SSL 4000 E ('242 "black knob"):**
  - HF 1.5–16 kHz, HMF 600 Hz–7 kHz, LMF 200 Hz–2.5 kHz, LF 30–450 Hz.
  - ±18 dB (±15 dB on the earlier '02 "brown"). Mid Q 0.5–4, constant Q.
  - HPF 16–350 Hz at 18 dB/oct. LPF 3–22 kHz at 12 dB/oct.
  - Compressor 1:1–∞, threshold +10 to −20 dB, release 0.1–4 s, fast attack 3 ms.
  - Sources: SSL XLogic E Signature manual, UAD SSL 4000 E manual, Waves SSL manual, SSL
    channel strip guide.
- **SSL 4000 G ('292 "pink knob"):** variable (proportional) Q, HMF ×3 and LMF ÷3 switches.
  HF 1.5–16 kHz, LF 30–450 Hz. Sources: SSL channel strip guide, Waves SSL G manual.
- **SSL 9000 J (SuperAnalogue):**
  - G mode: variable-Q mids, HF/LF shelf or bell. The E switch gives '242-style constant-Q
    mids and a gentler HF slope.
  - Dynamics: compressor Peak/RMS, expander Hold.
  - HF 1.5–22 kHz, HMF 600 Hz–7 kHz, LMF 200 Hz–2 kHz, LF 40–600 Hz, ±20 dB, Q 0.5–2.5.
  - Sources: SSL channel strip guide; SSL Duende manual (the same 9000-series EQ).
- **Neve 1073:**
  - HF shelf fixed at 12 kHz, ±16 dB.
  - Mid 360 Hz / 700 Hz / 1.6 / 3.2 / 4.8 / 7.2 kHz, ±18 dB, fixed Q.
  - LF shelf 35 / 60 / 110 / 220 Hz, ±16 dB.
  - HPF 50 / 80 / 160 / 300 Hz at 18 dB/oct.
  - Sources: AMS Neve 1073 documentation, Vintage King, MusicTech.
- **FL Studio:** Channel Rack, channel menu (Piano roll / Send to Piano roll / Fill each N),
  Piano roll tools and shortcuts. Source: Image-Line's FL Studio online manual.
- **Ableton Live 13** (public beta, release planned for early 2027): Step Sequencer with
  per-step velocity, timing, probability, note length, repeats and pitch bend, and rows with
  their own length, speed and direction. Source: Ableton's announcement and press coverage
  from November 2026.

More sources for this version:
- **SSL knob colours:** UA's SSL 4000 E manual (HF red, HMF green, LMF blue, LF brown or
  black; compressor grey, gate green), and Waves' SSL E/G-Channel manual (G-Channel HF
  magenta; filters and compressor white). SSL's Super 9000 guide covers the 9000-series E/G
  ('242/'292) EQ switch.
- **1073:** Sound On Sound's 1073 reviews (battleship-grey panel, red stepped gain switch,
  grey fluted EQ knobs, concentric frequency switches, blue HPF, white push buttons), and UA's
  1073 manual (the UADx native title is "Neve 1073 Preamp and EQ"; UAD-2 is "Neve 1073").
- **Live:** Ableton's Live 12 manual, chapters 8 and 9: Clip View controls, warp modes and
  their parameters, warp marker commands, Quantize, Crop. Live 13's new ARA/Melodyne Clip View
  editing can't be reproduced in an Add On.

## Limits

- **No audio in the Add On.** UA's SDK can't process or stream audio, so the consoles are the
  real plug-ins on each track, and this Add On controls them.
- **Knob matching is by parameter name.** Each plug-in names its parameters its own way. A
  knob shows greyed out when no parameter matches, and OPEN PLUG-IN always works.
- **Values marked \* are stored but not sent.** Release, fine pitch, pan, Mod X and Mod Y are kept
  with the pattern but not written to LUNA's clips: the SDK's note writer has no fields for them.
  Slide and porta are played as MIDI pitch bend (see 0.9.10).
- **Live 13's per-step pitch bend** is not included.
- **The pattern belongs to the Add On.** It writes to LUNA's clips, and the Add On has its own
  undo (Ctrl/⌘+Z in the rack and the Piano roll). If you edit a pattern's clip in LUNA's own
  editor, use **FROM LUNA** in the Piano roll to read it back.
- **Sample editor warp modes approximate Ableton's.** Live's algorithms are Ableton's own.
  The six modes and their controls follow Live, but the processing is this Add On's:
  - Beats uses transient slicing, Tones and Complex use WSOLA, Texture is granular, and
    Re-Pitch resamples.
  - Complex Pro's "formants" is a spectral tilt correction, not true formant preservation.
  - Long Complex Pro renders take about a second.
- **The SSL 9000 J's knob colours are inferred.** No source I found gives the 9000 J's cap
  colours, so it follows the colours of the EQ circuit it's switched to.
- **No exact match from photos or LUNA.** I couldn't view LUNA or the hardware. The panels
  and the fader are built from the published descriptions and LUNA's own scale data, not
  traced from them.
- **Tested on a simulated LUNA.** Every version is checked against UA's `Luna.MockEngine`: 154 unit
  tests and 110 browser checks for 1.0.0, plus random-click tests. The simulator has no real audio
  or plug-ins, so try recording, console knobs and multi-out in a scratch session first.

## Every note plays on WAV channels (0.4.1)

A LUNA track plays one audio clip at a time, so a clip per note loses chords and cuts
overlapping notes short. Sample channels therefore default to **Poly** playback: the Add On
mixes every note of the pattern (each re-pitched to its note, or playing its slice, at its own
velocity) into one file and places it as one clip over the pattern. Chords, overlaps, rolls and
long tails all sound. The mix is redone only when the notes or the sample change.

**Mono (one clip per note)** is still there (channel right-click menu, or Playback in the sample
editor's Slice panel). It keeps each hit as its own clip, but a note stops the one before, and
for notes that start together only the loudest plays.

Also fixed for both modes:
- A step nudged before the pattern start now plays at the start instead of being dropped.
- A note above or below the slices wraps round to a slice instead of staying silent.
- Clips are never asked to read past the end of their file. One bad clip used to make LUNA
  refuse the whole write, so no notes played at all.

## Row direction while playing (0.4.2)

Each step row has a direction badge next to its channel button: ▶ Forward, ◀ Reverse,
⇄ Ping-pong, ⚄ Random. Click it to cycle through them (the same setting as the ROW direction menu below the rack).
While the song plays, the badge lights amber. A ping-pong row's badge flips between ▶ and ◀ as it changes way.
The playing step is lit with an arrow for the way the row is moving, or a dot for Random.
The light follows each row's own direction, length (ROW) and rate, so a 6-step ping-pong row
at 1/8 lights the step you're actually hearing. Random rows light the same step that was drawn
when the pattern was written.

## Layers in the Sample editor (0.5.0)

The Sample editor's LAYERS panel stacks sounds on a sample channel: drums on drums, a sub
under a kick, a clap on a snare, an octave above a lead.

- **MAIN** is the sample itself. **+ LAYER** adds an audio file or a copy of the sample (also an
  octave up or down). You can also drag samples from the browser, Finder
  or Explorer onto the waveform: the layer starts where you drop it.
- **DUPLICATE** (or ⧉ on a row) puts the selected layer, or the sample, on top again. It keeps the
  same sound, with its own gain, pan, offset, transpose and reverse, to thicken, double or re-pitch it.
  Removing a layer that others duplicate keeps their sound.
- Each layer has ▶ (hear it alone), M (mute), S (solo), Gain, Pan (50L–50R), Offset (ms,
  earlier or later), Transpose (±48 st, re-pitched like a sampler) and REV. Drag a value's label
  up or down to change it; double-click it for 0.
- The stack is what the editor works on: Start/End, Warp, Slice, Crop and the rest apply to the
  mix. Coloured strips under the waveform show where each layer sits. APPLY renders the stack
  for the channel; REVERT removes the layers with the rest of the edit.

## Layers trigger together (0.5.1)

- A change to the layers reaches the channel straight away, half a second after your last
  change, with no APPLY needed. Every note or step then triggers the whole stack at once, in
  Poly and Mono, sliced or not, and in the rack's preview. This also applies the editor's other
  changes, as APPLY does.
- Layers line up by their first hit. A layer added from + LAYER, or by duplicating, has any
  silence before its hit skipped, so it strikes on the same instant as the sample. **ALIGN** does
  that again for every layer. A sample dropped on the waveform still goes where you drop it.

## Shortcuts and deleting channels (0.5.3)

| Keys | Does |
|---|---|
| F6, or Option/Alt+1 | Channel rack |
| F7, or Option/Alt+2 | Piano roll (of the selected channel) |
| F9, or Option/Alt+3 | Mix |
| Option/Alt+Delete (in the rack) | Delete the selected channel |

F6, F7 and F9 are FL Studio's keys for the same windows. On a Mac the F keys need fn unless
they are set to work as standard function keys, hence the Option/Alt+number keys. The shortcuts
work while the Add On has focus, but not while you type in a field. Keys the Add On doesn't use
go on to LUNA.

**Delete…** in a channel's right-click menu, after a confirmation, deletes:
- the channel's LUNA track;
- its steps and notes in every pattern;
- its sample and Sample editor edits;
- its console settings.

LUNA's Undo brings the track back, but not the steps and notes kept here.

Not possible from an Add On, as of SDK 3.1.3:
- **A shortcut that opens the Step Sequencer from anywhere in LUNA.** An Add On only gets keys
  while its own page has focus, and it cannot add to LUNA's shortcut table.
- **A shortcut to move it between Window and Editor.** The SDK has no command for this; LUNA
  moves an Add On only through the host switch in its header.

## Choke for layers (0.5.4)

Each layer, MAIN included, has a **Choke** group: Off, or 1 to 16, as in Live's Drum Rack. Click its
button for the menu, or use the arrow keys or the mouse wheel on it. It turns amber when on.

- **In the stack:** a layer that starts cuts off any layer of its group that started before it,
  so a layer offset to 300 ms stops a layer of its group that started at 0. Layers that start
  together all play. The cut has a short fade, and the strip under the waveform ends where the
  layer is cut.
- **On the channel:** each new note cuts off what its group still has ringing from the notes
  before. A long 808 tail or an open hat stops at the next hit, while layers on Off (a clap's
  room, say) ring on over the next note.
- This works in Poly playback, sliced or not. In Mono every note stops the one before anyway.
  Cut itself, in the channel menu, still cuts every layer.

## Slide and Porta for layers (0.5.6)

Each layer, MAIN included, has **SLIDE** and **PORTA** switches and a **Glide** time (1–2000 ms,
120 by default), after FL Studio's slide and portamento.

- **PORTA:** the layer plays one voice. A new note doesn't play it again. The sounding voice
  glides to the new pitch over the Glide time, like an 808 glide. When the sound has already run
  out, the note plays the layer again, gliding up from the last note's pitch.
- **SLIDE:** the layer follows the Piano roll's slide notes (S in the Piano roll). A slide note
  plays nothing itself; it bends the sounding voice to its pitch over its own length. Notes
  marked Porta in the Piano roll glide a SLIDE layer as PORTA does.
- **Neither:** the layer plays again on every note. As in FL, a slide note never plays anything.
- It works in step mode too: step pitches from the Pitch graph glide a PORTA layer.
- Chords: a gliding layer is one voice, so for notes that start together it takes the highest.
- Pitch here works like a sampler, so a glide changes speed as well as pitch.
- Gliding is off while the sample is sliced, since slices are chosen by pitch. In Mono playback
  every note stops the one before, so layers don't glide there.

## Arpeggiator (0.6.0)

Open it with **Arpeggiator…** in a channel's right-click menu. It follows FL Studio's channel
arpeggiator (Channel settings > Miscellaneous > Arpeggiator, per Image-Line's manual). It is
real-time and non-destructive: steps and Piano roll notes stay as they are, and the arpeggio is
made as the channel plays them. Instrument channels and sample channels both get it. A channel
with it on shows ARP on its button, and the settings belong to the channel, in every pattern.

- **Direction** icons:
  - Off (default);
  - Up;
  - Down;
  - Up-Down, which bounces;
  - Up-Down with the lowest and highest notes played twice;
  - Random, which picks random notes from the range and chord.
- **TIME:** the time between arpeggio notes, from 1/4 step to 1 bar. Right-click the knob for
  the Set presets, as in FL.
- **GATE:** the length of each arpeggio note, as a share of TIME. Low values give staccato.
- **RANGE:** octaves, 1 to 8.
- **REPEAT:** how many times the note or chord repeats before moving to the next octave.
- **SLIDE:** the arpeggio slides from note to note. Its notes play legato, marked Porta. Sample
  layers with SLIDE or PORTA glide; an instrument glides only if it supports glide on overlapping
  notes, otherwise it plays them legato.
- **CHORD:**
  - **None:** each note steps by octaves within the range.
  - **Auto:** FL's classic mode, which arpeggiates the chords in the channel's notes. A new
    chord restarts the arpeggio.
  - **Auto (sustain):** the same, but a single note at Range 1 plays as it is.
  - **A chord:** each note becomes that chord and is arpeggiated, and the sequence's own chords
    are not arpeggiated together.

Knobs: drag up or down, use the wheel or the arrow keys (Page Up and Page Down for bigger
steps, Home and End for the ends), or double-click to reset.

**In the Piano roll** (0.6.1): select notes, then right-click one of them for the notes menu
(**Arpeggiator…**, Quantize, Legato, Delete). Tools > Arpeggiator… (Alt+A) does the same for the
selection, or for every note when nothing is selected, as FL's Piano roll Arpeggiator does.

Here the arpeggiator rewrites the notes themselves:
- The selected notes are replaced by their arpeggio, which you hear and see as you turn the
  knobs.
- **ACCEPT** (Enter) keeps it, and **CANCEL** (Esc) or ✕ puts the notes back.
- The Piano roll keeps its own settings for next time.
- A right-click on a note that isn't selected still deletes it, as in FL.

Where this differs from FL, because the manual doesn't specify it:
- The TIME preset values and the RANGE and REPEAT limits are this Add On's own.
- The chord list is the Piano roll's chord list.
- Send to Piano roll sends the steps, not the arpeggio.

The console's COLOR button is now called **NEVE 1073**.

## Chord Pads (0.7.0)

**CHORD PADS** in the Piano roll toolbar opens a zone under the Piano roll, after Cubase's Chord
Pads (Steinberg's manual). The pads are shared by every channel, saved with the session, and
play on the channel open in the Piano roll.

**Toolbar**

| Control | What it does |
|---|---|
| STEP INPUT, step length, ⇤ | Each pad you play is written at the step cursor (the blue line), which then moves on. ⇤ sends the cursor back to the start. |
| MOVE INSERT | With Step Input, later notes move along to make room. |
| ROOT KEY, TRANSPOSE PADS, ENH. SHIFT | Transpose Pads moves every pad so the first chord sits on the root key. Enh. Shift switches chord names between sharps and flats. |
| Presets (◀ ▶, menu) | Factory presets and your own (saved in LUNA), with Load Chords & Players, Load Chords Only and Load Players Only. |
| Player | Piano, Guitar or Basic, each with voicing styles. |
| Player Mode | Plain Chords, or Pattern: built-in patterns, or **Pattern from Selected Notes** (Cubase drops a MIDI part on Pattern). |
| FUNCTIONS | Show Voicing Indicators, Show List Assistant Colors, Assign Pads from the Piano Roll's Chords, Transpose All Pads, Lock / Unlock / Unassign All Pads, Write All Pads into the Piano Roll. |
| VEL | Velocity on Mouse Click. |
| REMOTE | Remote Control, Pads Remote Range (C1–B1 by default), Modifiers, Latch Chords. |
| DISPLAY | Keyboard or grid layout, 8–48 pads, sharps or flats. |
| EDITOR / ASSISTANT | Shows or hides the right-hand zone. |

**Remote modifiers.** With Modifiers on, C2/C#2 step the voicing, D2/D#2 the tensions and E2/F2 the
transpose of the last pad played. The mod wheel sets the voicings of all pads.

**Pads**
- Each pad shows its chord symbol, its notes (the voicing indicator), its remote key, and AV
  (adaptive voicing), REF (the adaptive voicing reference, yellow frame) or 🔒 (locked). It shows
  a white frame when selected and lights while triggered. A coloured bottom edge shows List
  Assistant colours when they're on.
- On hover: ✎ Open Editor, ◀ ▶ Voicing, T− T+ Tensions, ♭ ♯ Transpose. Setting a voicing by hand
  turns adaptive voicing off for that pad, as in Cubase.
- Right-click a pad for:
  - Use as Origin for Chord Assistant;
  - Assign Pad from MIDI Input;
  - Assign Pad from Selected Notes;
  - Lock;
  - Adaptive Voicing;
  - Adaptive Voicing Reference;
  - Write into the Piano Roll at the Step Cursor, or at the Playhead;
  - Copy, Paste, Unassign.
- Dragging a pad onto another pad swaps them; Alt/Option-drag copies.

**Right zone**
- **Chord Editor:**
  - root, type, tension and bass buttons;
  - a keyboard showing the notes as voiced;
  - voicing ◀ ▶, AV and Lock;
  - MIDI INPUT, to play the chord;
  - a text box, to type a chord such as Am7 or Cmaj9/E.
- **List:** chords that could follow the origin pad, with a Complexity slider (1–5). Green is
  common; orange and red are more adventurous.
- **Circle of Fifths:** majors outside, relative minors in the middle, diminished inside, with the
  key's chords lit. Pick the key above it.
- Clicking a chord in either puts it on the selected pad and plays it.

**In the Piano roll**
- Click a pad to hear it on the channel. It sustains while held, and in Pattern mode plays its
  pattern in time.
- With Step Input on, each pad played is written in at the step cursor.
- Drag a pad onto the grid to write it where you drop it, snapped to the grid, one step length
  long, or its pattern.
- Select notes and right-click one: **Assign to Chord Pad** puts their chord on the selected pad,
  keeping those exact notes as its voicing.
- A MIDI keyboard triggers the pads (C1–B1), even with Step Input.
- With the pads focused, the computer keyboard works too: 1–9, 0, - and = play pads 1–12; the
  arrow keys select; [ ] step the voicing; ; ' the tensions; , . the transpose; Enter writes the
  selected pad.

**Where this is not Cubase**
- Cubase's voicing rules, voicing style names, chord-type and tension button sets, preset chord
  sets, List suggestions and pattern library are not published. Those here are this Add On's own.
- Not included:
  - the Sections player mode;
  - Cubase's chord track, and Assign Pads from Chord Track (here they come from the Piano roll's
    chords instead);
  - Snap Playback to Musical Grid;
  - the Proximity assistant;
  - Output Mode.
- A MIDI keyboard's pad keys also reach the channel's instrument when LUNA is monitoring it.
  The Add On can listen to MIDI but cannot hold it back from LUNA.

## 0.7.1: fixes

- The Channel rack is back. A style rule added with the Chord Pads kept the Piano roll showing
  over it, which hid + ADD CHANNEL and MULTI-OUT and stopped the CHANNEL RACK tab (and F6) from
  bringing it back.
- A MIDI keyboard triggers the chord pads only while the Piano roll is showing, and leaving the
  Piano roll lets go of any pad still sounding.

## 0.8.0: Reason-style console strips

The SSL consoles in Mix are now drawn as the channel strip of Reason 13's Main Mixer. From top to bottom:

- **INPUT** (red header): blue GAIN knob and an INV button. SIGNAL PATH has INSERT PRE and DYN POST EQ, the cream DYN → EQ → INSERT order display, and FILTERS TO DYN S/C.
- **DYNAMICS** (green header):
  - The compressor sits on white: ON, PEAK, green RATIO / THRES / REL knobs and FAST.
  - KEY sits between the input LEDs and the gain-reduction LEDs.
  - The gate/expander sits on grey: ON, EXP, red RANGE / THRES / REL / HOLD knobs and FAST.
- **EQ** (amber header):
  - The spectrum button opens the plug-in.
  - LPF and HPF have orange knobs and ON buttons.
  - FILTERS TO DYN S/C.
  - Band knobs: HF red, HMF green, LMF blue, LF black.
  - BELL buttons on HF and LF. EQ ON sits in HMF and E sits in LMF, as in Reason.
- **INSERTS** (blue header):
  - the console device (SSL 9000 J / 4000 G / 4000 E);
  - BYPASS and EDIT;
  - NEVE 1073.
- **Fader section:**
  - black MONO pan knob with a white ring;
  - MUTE and SOLO;
  - green LED meter with a blue dB scale beside the grey fader;
  - OUTPUT.
- **Foot:** SEQ (shows the channel in the Channel rack), RACK (opens the plug-in), and the channel name on its track colour.

Section headers light a red LED while the section is active.

The knobs still move the inserted SSL plug-in. The 9000 J's E/G switch is Reason's E button. ×3 and ÷3 appear in HMF and LMF when the EQ is G-Series. BELL works only on E-Series EQs.

The SIGNAL PATH and FILTERS TO DYN S/C checkboxes change the display only. LUNA runs the plug-in in its own fixed order.

NEVE 1073 still swaps the strip to the 1073 panel.

## 0.8.1: LUNA colours, console-coloured controls

- The Reason-style strip now uses LUNA's dark colour scheme: its panel, header, field and border colours.
- The colours follow the chosen SSL console:
  - Knob caps change with the console again. HPF and LPF are white and the compressor knobs are grey. The gate knobs are green. HF is pink on the G EQ (4000 G, or the 9000 J with E off) and red on the E EQ.
  - Lit buttons, checkboxes, header lights and the console name take the console's accent colour: 9000 J green, 4000 G amber, 4000 E red.
  - MUTE (amber), SOLO (blue) and BYPASSED (amber) keep LUNA's own colours.

## 0.8.2: fix, consoles missing in Mix

The Mix view built no strips when a real SSL plug-in was inserted. The strip called its header-light update before that code had been set up, and the error stopped the whole Mix from building. The order is fixed. If one strip ever fails again, Mix still draws the other strips and shows the error on the broken one.

## 0.9.0: working DYN, EQ and INSERTS

**SIGNAL PATH**
- **DYN**, **EQ** and **INSERT** in the order box are buttons. Each switches its stage in or out: dynamics in/out, EQ in/out, or bypass/restore all of this channel's inserts. A stage that is in lights in the console's colour; a stage that is out is struck through.
- The order shown is the real order in LUNA.
- **INSERT PRE** moves this channel's own inserts before the console's DYN and EQ in LUNA's insert chain. Off puts them after.
- **DYN POST EQ** and **FILTERS TO DYN S/C** drive the console plug-in's own switches (for example "Dyn to Ch Out" and "FLT DYN S-C"). They are greyed out when the plug-in has no such switch.

**Section headers**
- Click DYNAMICS to switch the dynamics in/out.
- Click EQ to switch the EQ in/out.
- Click INSERTS to bypass or restore this channel's inserts.

**INSERTS**
- Lists the channel's insert chain in order, with the console (DYN + EQ) in its place.
- Each insert has: click the name to open it, **B** to bypass, ▲ / ▼ to reorder, × to remove.
- **+ ADD INSERT…** lists the plug-ins LUNA offers for the slot, grouped by maker. A new insert goes on the INSERT PRE side of the console.

**Assigning controls**
- Right-click any knob, button or checkbox to choose which of the plug-in's parameters it drives, or to go back to Automatic (match by name).
- Choices are saved per plug-in. Use this when a control is greyed out or drives the wrong parameter on your plug-in.

## 0.9.1: VU meters and a bigger plug-in picker

- **VU meter at the top of every console strip.** This includes SSL and NEVE 1073 strips.
  - The face is cream with a black scale from -20 to 0 VU and a red scale up to +3.
  - The needle uses VU ballistics, about 300 ms. 0 VU equals -18 dBFS.
  - A peak light comes on above -3 dBFS.
- **+ ADD INSERT is now a full-width button.** It opens a large plug-in window with:
  - a search box (plug-in, maker or category);
  - category filters and Favorites;
  - large rows grouped by maker, showing each plug-in's name and categories;
  - a note at the top saying which channel it goes on and whether it lands before or after the console.
- **Picking a plug-in:** click it, or use ↑ / ↓ and Enter. Esc closes the window.

## 0.9.2: readable console sizes

- **Wider strips:** console strips are 156 px wide (were 104).
- **Larger text:** labels are about 9–11 px (were 6–7), and section headers are 10 px.
- **Bigger controls:**
  - knobs are 27 px with a 38 px tick ring (were 18 / 26);
  - buttons are 19–24 px tall;
  - checkboxes are 13 px;
  - the DYN / EQ / INSERT boxes are larger;
  - insert rows, + ADD INSERT, the console selector, BYPASS / EDIT / NEVE 1073, pan, MUTE / SOLO, OUTPUT and the channel name are larger too.
- **Longer fader:** the fader travel is 330 px (was 150), or 220 px when docked in the editor, with a larger cap and a 10 px dB scale.
- **Larger dB readout:** 16 px bold.
- **NEVE 1073 strips** get the same fader, readout, labels, pan and M / S sizes.
- **VU meter numbers** are larger.

## 0.9.3: smooth console, calibrated VU, working GAIN

- **VU meters**
  - They follow average loudness with VU ballistics (about 300 ms) instead of feeding peak levels into the needle, which pinned it in the red.
  - 0 VU = -10 dBFS by default, which suits full-level samples. Right-click a meter to set this channel, or every channel, to -6 … -20 dBFS (-18 = classic analogue). The setting shows under the needle.
  - The peak light comes on above -1 dBFS.
  - The face is drawn once. Only the needle moves, by CSS transform on its own layer, and only while Mix is shown (SDK DRAWING.md).
- **No more console refreshes**
  - The Mix view no longer rebuilds when LUNA reports a session change (pressing Play, opening a plug-in with EDIT, writing patterns). Strips follow LUNA through their own bindings, and only adding or removing a channel rebuilds the Mix.
  - Changing the SSL console, the E button, adding, moving or removing inserts, or assigning a control now rebuilds just that strip. It is built off-screen and swapped in, with the scroll position kept, and waits for a knob or fader drag to end.
  - A plug-in changed in LUNA's own mixer redraws only its strip.
- **GAIN** is now LUNA's channel input trim (gain_trim), which every channel has.
  - The value shows under the knob, and the INPUT light comes on when it isn't 0 dB.
  - Double-click to reset to 0 dB. Right-click to drive a console parameter instead.

## 0.9.4: per-channel time signature, plug-ins in the browser

**TIME SIG column**
- A column on the left of the Channel rack gives each channel its own time signature (polymeter).
- Click a channel's cell to pick a signature: 2/4–7/4, 3/8–15/8, 5/16, 7/16, 9/16, or Custom… (beats 1–32, unit 2/4/8/16). You can also go back to Follow the pattern, or use one signature on every channel.
- The row loops every bar of its signature at its own rate, in whole bars that fit the pattern. For example, 3/4 = 12 sixteenths and 7/8 = 14.
- Bar starts are marked in amber and beats in white on the steps. A cell with its own signature is amber.
- If a bar is longer than the pattern, the pattern grows (32 / 48 / 64 steps) so the whole bar can be edited.
- Changing the row rate or the pattern length keeps the signature. Typing a row length clears it.
- **▾ TIME SIG** collapses the column to **▸ TS** and back. The choice is saved with the session.

**PLUG-INS in the browser**
- Lists LUNA's instruments and effects, grouped by maker, with search. The sections can be collapsed.
- **Instruments:** drag one onto empty rack space to make a new channel with it, or onto a channel to swap its instrument (LUNA Undo restores the old one). Double-click makes a new channel.
- **Effects:** drag one onto a channel to add it to that channel's inserts, on the INSERT PRE side of the console. Double-click adds it to the selected channel.

## 0.9.5: accurate VU meters, G BUS glue compressor, G BUS sends

- **VU meters**
  - The needle now averages left and right. Before, it followed the louder side, which read up to 6 dB hot on panned or wide sounds.
  - LUNA reports peak levels, and a VU reads on an RMS scale, so the needle applies a sine's peak-to-RMS step (-3 dB).
  - Ballistics are true VU (IEC 60268-17): critically damped, 99 % in 300 ms.
  - **PK** in the top-left corner shows the highest peak LUNA reported in the last 2 s, in dBFS, so you can compare the meter with LUNA's own. It turns red above -1 dBFS.
  - The meter beside each fader now sits on the fader's own dB scale, so a -6 dBFS peak lines up with the -6 mark. The DYNAMICS input LEDs light at -24, -18, -12, -6 and -3 dBFS.
  - The calibration is unchanged: 0 VU = -10 dBFS unless you right-click and pick another (-6 to -24 dBFS; -18 is the analogue console standard).
- **G BUS glue compressor**
  - The last strip in the Mix window, pinned to the right edge however many channels there are. It runs the full height of the channel strips.
  - Behind it is a stereo LUNA aux bus named "G BUS" with a bus compressor plug-in on it. The first SEND on any channel makes the bus and loads the compressor (one LUNA undo step each).
  - **E MODE** loads an SSL E/G-series console bus compressor (for example UA's SSL 4000 G Bus Compressor). **B MODE** loads the bx_townhouse Buss Compressor. If the plug-in for a mode isn't installed, pick any compressor from the list or with ANY PLUG-IN….
  - The panel follows Reason's Master Bus Compressor: a gain-reduction needle meter, then THRESHOLD, MAKE-UP, RATIO, ATTACK, RELEASE and MIX. B MODE adds S/C HPF. Each knob has its steps printed under it (Ratio 2/4/10, Attack 0.1–30 ms, Release 0.1/0.3/0.6/1.2 s or Auto) and the plug-in's live value below that.
  - The knobs move the loaded plug-in's own parameters, matched by name. Right-click a knob to pick another parameter. The GR needle works when the plug-in reports its gain reduction to LUNA; otherwise it's dimmed and you can watch the plug-in's own meter with EDIT.
  - It also has COMP ON (bypass), EDIT, a SENDS list, SEND ALL CHANNELS, MUTE, SOLO, a fader, an output selector and its own VU meter.
  - Colours follow the console: E MODE lights red, B MODE blue, and the G BUS sends purple.
- **G BUS SEND on every channel strip** (SSL and NEVE 1073), after INSERTS as in Reason's FX SEND section.
  - **SEND** routes a free LUNA send (send 1–8) to the G BUS the first time, then switches it on and off.
  - **LEVEL** is that send's own level; double-click for 0 dB.
  - **PRE** sends before the channel fader.
  - **×** removes the send.

## 0.9.6: G MODE, live G BUS, per-channel send switches

- **E MODE is now G MODE.** Its default plug-in is UAD's SSL G Bus Compressor (UA's own version first, Legacy versions after it). Sessions saved with E MODE open in G MODE.
- **G BUS VU and signal.**
  - A new send now starts at 0 dB and switched on. A new LUNA send can start at -∞, which sent the G BUS nothing.
  - The strip also keeps hold of the G BUS straight after making it, before LUNA lists the new bus. Until then, the strip had drawn no VU or fader.
- **Per-channel send switch.** Each channel's G BUS SEND button reads **ON** or **OFF** and changes only that channel. It sets the LUNA send's enable switch and mute together. SEND ALL CHANNELS switches every channel on, and each one can still be turned off on its own.

## 0.9.7: G BUS VU always works

- The G BUS VU no longer depends on LUNA's bus meter alone. Each frame it uses the first of these that has signal, and shows which one after the calibration:
  - **BUS:** the G BUS's own output meter.
  - **SENDS:** the channel send meters that feed the G BUS, summed left with left and right with right.
  - **EST:** each sending channel's own meter times its send level (also allowing for the fader on a PRE send), then the G BUS fader.
- A source that was showing signal is kept through gaps up to 1.5 s, so the needle doesn't jump between sources.
- A channel whose send is OFF drops out of SENDS and EST straight away.
- The VU is drawn even before the G BUS exists, resting until a channel sends to it.

## 0.9.8: G BUS gain-reduction meter always works

- The GAIN REDUCTION meter (under ANY PLUG-IN…) was dimmed and still whenever the compressor doesn't report its gain reduction to LUNA. UAD's SSL G Bus Compressor is one that doesn't.
- It now uses the plug-in's own reading when there is one (shown as PLUG-IN). Otherwise it estimates (ESTIMATE): it takes the G BUS input level from the send meters, or from each channel's level times its send level, and applies the compressor's own THRESHOLD, RATIO, ATTACK and RELEASE (Auto included), read from the plug-in's knob values. Knobs the plug-in doesn't have use SSL defaults: -10 dB, 4:1, 10 ms and 0.3 s.
- It reads BYPASSED and rests at 0 when COMP ON is off.

## 0.9.9: bug sweep

- **VU needles stuck after a strip redraw (fixed).** A strip is built off-screen and swapped in a moment later. The meter loop dropped any meter that wasn't on screen yet, so the redrawn strip's VU (or the G BUS VU and GAIN REDUCTION meter) could stay still for good. Strips are redrawn after a console change, EDIT, sends and G BUS mode changes. Now a meter is only dropped once it has been on screen and left, or when its strip is thrown away.
- **Step graph for centred values (fixed).** Note pitch, Fine pitch, Panning, Mod X, Mod Y and Timing hit an error while drawing their centre line, so the graph under the Channel rack didn't draw for them.
- **G BUS deleted in LUNA.** The G BUS strip and the channel sends now notice, and show "G BUS not made yet" and SEND again. The next SEND makes a new G BUS.
- **Checked with no changes needed:** playback on the console holds 60 fps with no long tasks, and pressing Play or Stop redraws nothing in the Mix (only the PK readouts change). The checks also covered every view, switching views while playing, console models, the E/G EQ button, NEVE 1073, the insert picker, the G BUS modes, bypass and sends, and the VU calibration menu.

## 0.9.10: SLIDE and PORTA work

LUNA's notes have no glide setting, so the add-on writes slides and portamento into the pattern's clip as MIDI pitch bend. They work on any instrument that responds to pitch bend.

- **SLIDE (S key).** A slide note isn't played itself. It bends the note sounding under it to the slide note's pitch, over the slide note's length, and the pitch stays there until that note ends. Use several slides in a row for a run. A slide with no note under it is silent, as in FL Studio.
- **PORTA (O key).** A porta note glides into its own pitch from the note before it, over the GLIDE time (or the note's length if that's shorter). The note before is held on into it (legato), so mono synths don't retrigger.
- **On selected notes.** With notes selected, SLIDE / PORTA switch it on or off for those notes. With nothing selected, they set the mode for new notes, as before.
- **BEND ±2 / 7 / 12 / 24 / 48 (per channel, default ±12).** Set the instrument's own pitch-bend range to the same number, or slides land on the wrong note. Wider jumps are capped to the range.
- **GLIDE (per channel, 1/4 step to 1 bar, default 1 step).** This is the porta glide time.
- Sample layers and the step rows are unchanged. A clip that already has slide bends is made again when the pattern is next written, so old bends never pile up. FROM LUNA reads notes back as plain notes.

## 0.9.11: SWING works in the Channel rack and Piano roll

- **Piano roll.** Notes on the off 16ths (the "and-a" of each 8th) now play late by the SWING amount. Before this, swing didn't touch them at all. A note's end moves with the swung grid too, so held lines stay legato and nothing overlaps. 32nds and nudged notes keep their place in the groove. Beats and 8ths never move. You still draw on the straight grid; the swing is applied when the clip is written to LUNA.
- **Channel rack.** 1/16 rows swing as before. 1/32 rows now swing with the same grid (they ignored it before). 1/8 rows sit on the 8ths, and triplet rows stay straight.
- **Amount.** 0–100%: at 100% an off 16th moves half a step (a hard shuffle), and about 33% is a triplet feel. Each channel's **Swing mix** (channel menu) scales it, now in the Piano roll too.
- **Send to Piano roll** writes the steps straight, so their swing isn't applied twice.
- Moving the slider rewrites the pattern's clips in LUNA when you let go.

## 0.9.12: the console adapts to the plug-in

- **Only the controls the plug-in has.** Each strip reads the parameters of the plug-in in its console slot. Knobs and buttons the plug-in doesn't have disappear, along with any box or section left empty (a strip with no gate shows no GATE). With no plug-in inserted, the strip still shows the full console layout, greyed out.
- **Every other control of the plug-in, on the strip.** Parameters the console layout doesn't cover are added as working knobs and buttons in the section they belong to: INPUT, DYNAMICS, EQ, or a PLUG-IN section for the rest (output, saturation, width…). Two-step parameters become buttons; stepped and continuous ones become knobs. Each group folds with its ▾ PLUG-IN · n line. The NEVE 1073 panel does the same, for example Mic/Line, Pad, Impedance and Level on UA's 1073.
- **Values round the knobs.** Each knob shows its scale ends, and its centre where the plug-in prints one. A stepped parameter shows the plug-in's own step labels. Otherwise the strip uses the values the plug-in shows when a knob reaches its stops; it learns them as you use the knob and remembers them per plug-in. Until then, the default plug-ins use the scale printed on their panels (SSL E ±18 dB, G ±15 dB, 9000 J ±20 dB, Neve 1073 HF/LF ±16, Mid ±18…). Hover or turn a knob and its label shows the plug-in's current value.
- **Looks per plug-in.** Knobs keep the SSL cap shape and the Neve red gain knob, concentric rings and push buttons. Changing plug-ins changes only the colours (caps and lit buttons) and the values. bx_console 9000 J lights green, 4000 G amber, 4000 E red; UA's SSL E has cream switches and a brown LF; the 1073 has cream push buttons. A plug-in outside these families gets neutral grey caps.
- **Channel colour.** Right-click a strip (not a control) for LUNA's colour palette. It sets the track's colour and tints the strip's background only; knobs, buttons and values keep their colours. Turn the tint off from the same menu. Right-clicking a control still assigns its parameter.
- **ADD INSERT follows the chain.** The ADD INSERT button sits right under the last insert and is numbered (+ ADD INSERT 2, 3…). After each insert you add, the next one is ready below it, until all 8 slots are used.
- **Bug sweep.** When LUNA delivers a plug-in's parameters after its strip is drawn, the strip is now redrawn with them, instead of staying empty or dead. Playback on the Mix still holds 60 fps with no redraws.

## 0.9.13: buttons where the plug-in has buttons, its colours and its section names

- **On/off controls are buttons.** Any on/off parameter is now a button on the strip, as it is on the plug-in, never a knob. That covers parameters with two steps, two labels (On/Off, In/Out, Black/Brown), a value that reads On/Off, or a switch's name (… In, Bypass, Bell, Pad, Phase, Fast, Peak, Link, ×3, ÷3). This applies to the console's own controls and the extra MORE controls.
- **Knob colours follow the plug-in.** These follow UA's SSL 4000 E manual and the SSL panels: compressor grey, gate/expander green, HF red, HMF green, LMF blue, LF black. Filters are light grey on Black; on Brown the filters are dark grey and LF is brown. The G ('292 "pink knob") EQ has a pink HF. Plug-ins outside the SSL and Neve families keep neutral grey caps.
- **The EQ TYPE button recolours the EQ.** When the plug-in has an EQ type switch (Black/Brown on UA's SSL E, E/G on the 9000 J), the strip's button shows the type it's on and steps through the types. The EQ knobs change colour with it. The strip also follows a change made in the plug-in's own window.
- **Section names as on the plug-in.** UA SSL E: PREAMP, DYNAMICS, COMPRESSOR / LIMITER, GATE / EXPANDER, FILTERS, EQ, OUTPUT. bx_console 9000 J: INPUT, DYNAMICS, COMPRESSOR, EXPANDER / GATE, EQUALISER, FILTERS, OUTPUT. bx_console 4000 E/G and Waves SSL use their own names too. The NEVE 1073 panel is now headed INPUT, EQ and OUTPUT.
- **Colour wheel.** Right-click a strip, then choose Colour wheel…. Pick on the wheel, or use the HUE, SATURATION and CONTRAST (dark to light) bars, or type a hex colour. The strip previews it live. APPLY sets the track's colour in LUNA; CANCEL or Esc puts it back.
- **Any SSL plug-in you own.** Under INSERTS, a menu lists every SSL channel strip installed (bx_console 9000 J / 4000 E / 4000 G, UA SSL 4000 E, Waves SSL, SSL's own…). Picking one loads it as this channel's console and switches the strip to its model. "Default" goes back to the usual plug-in.
- **Bug sweep:** every view, console model, insert, G BUS action and colour change ran with no errors. Playback on the Mix holds 60 fps, with no long tasks and no strip redraws.

## 0.9.14: colour and SSL plug-in easy to find; buttons where the plug-in has buttons

- **COLOUR button at the top of every strip.** It opens LUNA's colour palette, the colour wheel (HUE, SATURATION, CONTRAST bars) and the strip-background switch.
- **Colour on every right-click.** The colour options are now at the top of every right-click menu on a strip, including on knobs and buttons. Before, right-clicking a control only opened its parameter menu. The parameter assignment is still below them in the same menu.
- **SSL PLUG-IN button at the top of every strip** (and again under INSERTS). It shows the SSL plug-in in use and lists every SSL channel strip you own. Picking one loads it and switches the strip to its model, including from a NEVE 1073 strip.
- **EQ TYPE is a button**, full width at the top of the EQ section. It is found however the plug-in names it (EQ Type, EQ Mode, EQ Curve, E/G, Black/Brown...), and the EQ knobs change colour with it.
- **Buttons, not knobs, for every on/off or mode control.** On/off parameters are latching buttons. Mode selectors (EQ type, Gate/Expand select, curves, models; stepped parameters whose steps are words) are buttons that step through their settings and show the one in use. Knobs are only for values.
- **Cap colours chosen close to the plug-ins'** SSL caps: red, green and blue EQ with a black LF; grey compressor and green gate; light-grey filters (dark grey and a brown LF on Brown); pink HF on the G EQ.
- **Bug sweep:** every new control was checked (18 checks), plus every view, console model, insert, G BUS action and colour change, with no errors. Playback on the Mix holds 60 fps with no redraws.

## 0.9.15: EQ TYPE recolours the EQ properly; layout follows the plug-in

- **EQ TYPE works on every SSL.** On the SSL 4000 E, switching to Brown turns the LF knobs orange and the filters dark grey; Black brings back the black LF and light-grey filters. On the 9000 J, E/G switches the HF between red and pink. The fix: an EQ type switch that just reads On/Off is now read by the console it's on (4000 E: Black/Brown; 9000 J: E/G). Before, a 4000 E's switch was read as E/G, which left the LF black.
- **EQ TYPE changes only the EQ.** Dynamics, input and output colours stay as they are.
- **One EQ TYPE button per strip, only when the plug-in has one.** It sits at the top of the EQ. Any second EQ-type-like parameter is folded into it. Strips whose plug-in has no EQ type switch (or no plug-in) show none.
- **The plug-in's EQ buttons sit in the EQ.** Bell or SHELF switches, ×3 / ÷3, Hi Q and the like go into their own band (HF, HMF, LMF, LF). Any other EQ control goes in the EQ section, and filter controls go in FILTERS.
- **Every knob is coloured.** Knobs take the colour of where they sit on the plug-in: EQ bands in the EQ type's colours, filters grey (light or dark), compressor grey and gate green (as on UA's SSL E), input blue and output red. Plug-ins outside the SSL/Neve families use the SSL scheme instead of plain grey. On the NEVE 1073 panel, extra preamp controls are red and the rest blue.
- **Laid out like the plug-in.** FILTERS is now its own section. Sections run in the plug-in's order: UA SSL E and the 4000 E/G go Preamp/Input, Dynamics, Filters, EQ, Output; the 9000 J goes Input, Filters, Dynamics, Equaliser, Output. Extra controls sit by what they belong to (compressor, gate, band) instead of in a separate MORE list.
- **Bug sweep:** every feature was checked (EQ TYPE colours and one-button rule, band placement, colouring, order, COLOUR and SSL PLUG-IN buttons, colour wheel), plus every view, console model, insert and G BUS action. No errors, and playback on the Mix holds 60 fps.

## 0.9.16

- Real-looking knobs: every SSL knob is a black fluted knob with its knurled side showing, a coloured cap pressed into the top and a white line, lit from the upper left with a cast shadow. Neve knobs are ribbed Marconi-style skirts (red MIC/LINE, grey and blue concentric EQ knobs) with the same shading.
- Colours: on the 4000 E the LF knobs turn brown when EQ TYPE is on (Brown EQ); on the 4000 G the LF knobs are orange with EQ TYPE off; the 9000 J's dynamics knobs are light blue, its LPF pink and its HPF black.
- ALL CHANNELS: a new SSL plug-in button puts any SSL channel strip you own on every channel at once (Neve channels too); DEFAULT puts each back on its console's default plug-in.
- Fix: a knob that only reads as an amount (such as an "EQ Curve" in dB) is no longer taken for the EQ TYPE switch.

## 0.9.17

- The EQ TYPE button just says EQ TYPE (it lights when on; hover shows the type).
- EQ TYPE changes only the plug-in's EQ type and recolours only the EQ knobs in place: the dynamics, filters and the rest of the strip are not redrawn or touched.
- A dynamics or filter switch (Dyn Mode, Comp Type, Gate mode, Filters to S/C...) is never taken for the EQ type.

## 0.9.18

- 4000 G: the EQ TYPE button lights exactly when the plug-in's EQ TYPE is on. Off: HF red, HMF green, LMF blue, LF orange. On: HF pink, LF black; HMF/LMF keep green and blue. The same applies to any 4000 G or 4000 E plug-in with an EQ type switch (4000 E: LF black, or brown when on).
- 9000 J: HF stays red whether EQ TYPE is on or off.
- EQ overview on every SSL and Neve strip: a live curve of the channel's EQ (FabFilter-style). Click it to open a big EQ window: drag a band's dot for frequency and gain, mouse wheel for Q, double-click to reset the gain. Every move sets the plug-in's own parameter.
- EQ BYPASS under the overview switches the console EQ out. With a third-party EQ in the inserts (Pro-Q, any plug-in named EQ...), the overview then shows and controls that EQ; the window has tabs for both.

## 0.9.19

- The EQ overview follows a third-party EQ live: any change, made in its own window or automated, redraws the curve.
- Real-time analyzer in the overview and the EQ window (fast attack, smooth release, peak hold; PRE / POST / OFF). LUNA gives an Add On each channel's level, not its audio, so the analyzer spreads the live level over the channel's spectrum: the real FFT of its sample on sample channels, a typical shape otherwise, with the EQ curve applied post-EQ.
- STEP EQ, a built-in pro EQ, takes over when the console EQ is bypassed and no third-party EQ is in the inserts: up to 24 bands; Bell, Low/High Shelf, Low/High Cut (6-96 dB/oct), Notch, Band Pass, Tilt Shelf; per-band Q, stereo placement (Stereo/L/R/M/S) and dynamic range; GAIN SCALE, OUTPUT, AUTO GAIN; 3/6/12/30 dB display; piano display; A/B with copy; undo/redo; presets. Double-click to add a band, drag, wheel for Q, right-click for shape/slope/placement/delete, its own knobs and buttons for the selected band.
- STEP EQ plays through an EQ plug-in it drives (EQ ENGINE: any parametric EQ you own, Pro-Q recommended), because LUNA does not let an Add On process audio itself.
- Fixed: with some plug-ins (extra buttons in an EQ band, long parameter names) knobs slid out of their band or overlapped. Bands now keep their two columns and put extra controls on a row below; long names use console abbreviations and wrap instead of being cut.

## 0.9.20

- UADx Native plug-ins: the console tells UA's native UADx versions from the UAD-2 DSP ones by the format LUNA reports, and prefers the UADx version wherever both are installed (SSL strips, Neve, G BUS). Unlicensed versions go last.
- NEVE 1073 loads the UADx Native Neve 1073 Preamp and EQ by default, then the UAD-2 one, then other 1073s.
- Every plug-in picker (SSL PLUG-IN, ALL CHANNELS, NEVE 1073, Add Insert) marks UA plug-ins as (UADx Native) or (UAD-2 DSP); Add Insert has a UADx Native filter.

## 0.9.21

- **UADx Native plug-ins in every console picker.** The SSL PLUG-IN menu on each strip, the
  ALL CHANNELS SSL menu and the Neve selects now also read LUNA's plug-in browser list, where
  UADx Native plug-ins live (the plain catalog could leave them out). Each UA entry is tagged
  "(UADx Native)" or "(UAD-2 DSP)", and UADx Native is picked first when both are installed.
  The menus re-read the list every time they open. ALL CHANNELS shows how many of each were
  found, and **RESCAN PLUG-INS** asks LUNA to rescan if a plug-in is still missing.
- **GRID per channel on the Channel rack**, next to TIME SIG: 1/4, 1/4T, 1/8, 1/8T, 1/16
  (default), 1/16T, 1/32, 1/32T, 1/64. Click the cell for the list, or scroll the mouse wheel
  over it. The row's step buttons regroup by beat at that resolution (eight a beat at 1/32,
  three at 1/8T), the row plays at that rate, and the toolbar's ROW rate list follows it.
- **Mouse wheel on every list.** Every drop-down list, number box and stepping button in the
  Add On (GRID, console mode buttons, the ROW rate/length/direction, the Neve selects and so on)
  changes with the mouse wheel while the pointer is over it: wheel down for the next item.

## 0.9.22

- **A channel's time signature reshapes its row on the Channel rack**, like the GRID does.
  The step buttons group by that signature's beats at the row's grid (3/4: three beats a bar,
  6/8 and 12/8: groups of three eighths, 5/8 and 7/8: twos then a three), with a gap at every
  bar line and the steps past the row's loop dimmed. Rows that follow the pattern group by the
  session's signature. The TIME SIG cell also steps with the mouse wheel.

## 0.9.23

- **Attach the Sample editor to the Channel rack.** ATTACH in its title bar docks it along the
  bottom of the Channel rack; the Clip / Audio / Slice / Layers panels then sit in a row under
  the waveform instead of on the left. Drag the title bar up or down to size it; DETACH floats
  it again. The choice is remembered.
- **Mouse-wheel zoom.** Click the waveform and roll the wheel to zoom in (up) or out (down)
  around the pointer. Shift+wheel scrolls, Alt+wheel makes the waveform taller. Also: drag up
  or down in the ruler to zoom (Live), the overview strip under the waveform (drag to scroll,
  up/down to zoom), - / FIT / + buttons, Z = zoom to selection, X = previous zoom.
- **More of Live's clip editing:** FOLLOW (the view scrolls with the preview, Alt+Shift+F), a
  preview playhead, Shift-click to scrub, Loop Selection (Ctrl+L), Loop on/off (Ctrl+Shift+L),
  Select All (Ctrl+A), Set Start and End to Selection, Set Loop Start / End Here, Normalize
  Gain, Reset Gain, Clip Fade, Set 1.1.1 Here, Save Default Clip (settings open with that
  sample on any channel), and sample rate / channels / length in the title bar.
- **The waveform takes the channel's colour** (and changes with it); a channel with no colour
  stays LUNA yellow.

## 0.9.24

- **Fixed: the Piano roll was blank.** The 0.9.18 EQ window added a drawing function with the
  same name as the Piano roll's grid drawing, so the roll called the wrong one and stopped. The
  EQ's is renamed; a check now finds any name shared between the Add On's scripts (none left).
- **The Channel rack in each track's colour.** Every row's steps take a tint of its LUNA track
  colour and its lit steps are drawn in that colour (the graph editor's bars too); rows follow
  a colour change at once. Tracks without a colour keep the yellow.
- **Sample editor: mouse wheel on the Clip panel.** Start, End, loop Position and Length step
  with the wheel (a sixteenth with WARP on, 10 ms without; Shift fine, Ctrl coarse), LOOP turns
  on / off, and every slider (Gain) and list in the Add On moves with the wheel.
- **Sample editor: play a region on the Channel rack.** Drag across the top half of the waveform
  and click PLAY REGION (or right-click > Play Selected Region on Channel Rack): only that part
  plays from the rack, highlighted on the waveform in the track's colour and marked REGION.
  SHOW ONLY (or right-click > Show Only the Selected Region) shows just the region; right-click
  > Show the Whole Waveform (or SHOW ONLY again) brings the rest back. CLEAR REGION plays the
  whole sample again.
- **Audio tracks on the Channel rack.** Every LUNA audio track now has a row, with the waveform
  of its recorded clips where the steps would be (in the track's colour). Click it to edit the
  audio in the Piano roll: the clips lie across the grid; drag to move (snaps to SNAP, Alt for
  free), drag an edge to trim, double-click or S to split, Delete to remove, 0 to mute, and
  right-click for Split / Delete / Mute / Trim to here / Clip Gain. The edits are LUNA's own
  clip edits (LUNA's undo covers them); the Add On never writes steps over an audio track.

## 0.9.25

- **Audio tracks play from the Piano roll.** A recorded audio track keeps the normal Piano roll
  with all its tools. Opening it (click its row, or F7) turns the recording into the channel's
  sample: a note at C5 plays it as recorded (one is placed where the take sits), and moving a
  note up or down transposes it. Double-click the row or the name for the Sample editor.
- **Fixed: the audio waveform on the Channel rack** was drawn 0 pixels wide when the audio
  finished loading while another view was showing; it now always draws, scaled so quiet takes
  read clearly, at each note's place and pitch.
- **Sample editor regions stay selected** in transparent red until you select another one (a
  plain click no longer clears it; Escape or right-click > Deselect Region does).
- **Draw a region line**: hold the mouse button still on the waveform for a moment, then drag
  (or turn on DRAW / press D). The line's ends set the region; slant it up for a fade in, down
  for a fade out. Drag the white knees on the region's top edge to change the fades. PLAY REGION
  puts the region and its fades (as the clip volume envelope) on the Channel rack.
- **Channel name buttons take the track colour**, like the steps.

## 0.9.26

- **The Piano roll plays a recorded audio track.** Opening it writes its notes to LUNA at once
  (a note at C5 = the recording as it was; other notes play re-pitched copies), and the piano
  keys and drawn notes preview the recording at their pitch.
- **Several regions in the Sample editor, played from the Piano roll.** Every region you select
  or draw stays, in red, numbered with its key: region 1 plays on C1, region 2 on C#1, and so on
  (the keys are marked R1, R2... in the Piano roll; other keys still play the whole recording
  transposed). Each region gets its own audio with its fades, so it plays in LUNA too.
  Right-click > Regions to Piano Roll adds a note for each region at its place.
- **Regions never overlap:** a new region stops at its neighbour, and dragging inside a region
  selects it instead of making another.
- **Double-click a region to remove it** (or right-click > Delete This Region / Delete All
  Regions). The waveform and the audio are left as they are.

## 0.9.27

- **Drum plug-ins become a kit on the Channel rack.** Drag (or double-click) a drum instrument
  such as Addictive Drums, MODO DRUM, Superior Drummer, EZdrummer, SSD, BFD, Battery or Drum
  One onto the rack and pick the drums you want (Kick, Snare, Hi-Hats, Toms, Crash, Ride and
  more). Each drum gets its own channel: its own LUNA instrument track (together in a folder named
  after the instrument) with the instrument loaded, playing only its General MIDI note, so each
  drum has its own mixer strip, console, inserts and sends. "One channel for the whole kit" is
  still there. LUNA's Add On SDK cannot reach a plug-in's own multiple outputs, so each drum runs
  its own copy of the instrument: untick the drums you do not need.
- Region keys in the Sample editor are now named as the Piano roll names them (region 1 = C3 in
  this Add On's FL naming; MIDI note 36, Live's C1).

## 0.9.28

- **Piano icon** after a channel's name on the Channel rack, on every channel that plays a plug-in:
  click it to open the plug-in's window (a multi-out drum channel opens its kit's instrument).
- **Multi-out drum kits.** Dropping a drum plug-in (Addictive Drums, MODO DRUM, Drum One,
  MPC plug-ins, Superior Drummer, EZdrummer, SSD, BFD, Battery...) now offers "Multi-out" first:
  the instrument loads once, on its own track, and each drum gets a channel on the rack whose MIDI
  is routed to it, playing its General MIDI note. The Add On then opens the plug-in and shows how
  to make LUNA's multi-out tracks (MULTI-OUT MIXER, +, Cascade MIDI Output). As LUNA makes them,
  the Add On names them after the drums ("Kick Out", "Snare Out"...); they are Mix-view strips, so
  they stay off the rack. Send each drum to its output inside the plug-in. Right-click any kit
  channel for "Make multi-out tracks..." later. The one-copy-per-drum and whole-kit modes remain.
- **Console strips take the track colour** by default (right-click a strip to turn it off).

## 0.9.29

- **Double-click a plug-in channel's name: Sample editor.** LUNA renders the channel's pattern
  (its notes through its plug-in) to audio, which becomes a sample channel "<name> (audio)" opened
  in the Sample editor; the plug-in channel is muted so it doesn't play twice (its LED turns it back
  on). Double-click again to reopen the same render; right-click > "Render to audio again" for a new one.
- **Piano icon fixed:** it now opens the plug-in through the slot's own editor command (naming the
  session, as the Mix view's plug-in buttons do) and says so in the status line if LUNA opens nothing.
- **Multi-out drum kits add only the plug-in's routed tracks.** The Add On loads the drum plug-in
  once and opens it with the steps for LUNA's MULTI-OUT MIXER. Only the multi-out tracks you make
  there go on the Channel rack, named after the drums (Kick, Snare...) and each playing its drum's
  note. The instrument track itself leaves the rack once they exist; no extra MIDI tracks are made.

## 0.9.30

- **Multi-out drum kits add their routed tracks automatically again** (as in 0.9.28): the drum
  plug-in loads once, and every drum you tick gets its own track on the Channel rack, MIDI routed to
  the plug-in, playing its note. The plug-in's own track stays off the rack unless you tick its box.
- **MULTI-OUT TRACKS** (under the rack, only once a multi-out drum kit exists): tick or untick which
  drum tracks, and the plug-in's own track, show on the rack. A new tick makes that drum's routed
  track; an untick takes it off the rack and keeps its LUNA track and notes for later.
- **Piano icon opens and closes** the plug-in; it lights while the plug-in's window is open.
- Double-clicking a multi-out drum track renders the kit's plug-in with only that drum playing.

## 1.0.0

The first full release: Channel rack, Piano roll, Arpeggiator, Chord Pads, Sample editor with slices
and layers, Comp Audio, and the Mix window with its consoles and G BUS.

- **Faster writing.** Only notes that changed are written to LUNA. Saving a big pattern that has not
  changed is instant, and one changed step in each of 40 channels is written about seven times
  faster than before. LUNA's undo history no longer fills up with rewrites of the same notes.
- **Fixed: overlapping notes of the same pitch.** The end of the first note cut the second short; the
  first now ends where the second begins.
- **Full sweep.** Every view, menu, tool and shortcut group was driven through the interface, and a
  40-channel session was stress-tested: no errors, and no memory growth from switching views.

## 0.9.41

**Comp Audio: keys and recording**

- **R works from anywhere in the Arrangement.** It worked only with the focus on the takes themselves; after a click on a button, a track header or a drop-down it went on to LUNA, where R zooms out. The same goes for C, Q, F, +, -, the arrows, Home, Delete and Ctrl/Cmd+Z.
- R starts a recording also when record is already armed in LUNA and the transport stands still, and always starts the transport.
- R again before recording begins cancels it. R while a take is still coming in records the next one as soon as it is in.
- Cycle recording started during playback begins at the start of the cycle.
- R, I, M, S, name and input in the track headers follow changes made in LUNA.
- A take's waveform fills in when LUNA finishes analysing it late.

**Keys that clashed with LUNA's own**

- Delete, Backspace and Ctrl/Cmd+X, V, D, T, E, H, M, U, F no longer go on to LUNA's timeline from the Add On, nor do single edit letters (A, B, C, D, G, M, S, V, X, I , . /) from the Piano roll grid and the Sample editor.
- Shift+R, Shift+D, Shift+X and Alt combinations in the Sample editor are LUNA's again; plain R there still reverses the sample.

**Speed**

- The Arrangement draws only the tracks in view and works out each waveform once per zoom: about nine times faster with many takes. Track headers are rebuilt only when something in them changed.

## 0.9.40

- **Space bar fixed.** One press plays or stops, once, wherever the focus is. Before, inside LUNA, Space also pressed the button you had clicked last: after PLAY it started and stopped at once, after LOOP it switched LOOP. It also did nothing after a drop-down or slider.
- Holding Space no longer stutters the preview in the Sample editor, and quick double presses are kept apart.
- Space still types a space in text fields, and previews the sample while the Sample editor's waveform has the focus.

## 0.9.39

**Comp Audio: record take after take and comp them, the way Logic Pro does**

- The Sample editor has a second page, **ARRANGE**, and a **COMP AUDIO** menu (also in its right-click menu, and as a button under the Channel rack, so no sample is needed).
- **Add Audio Track...** makes one or more LUNA audio tracks (name, mono/stereo, input, record enable) and shows them in the Arrangement. **Use an Existing Audio Track** turns a track's clips into takes.
- **Record (R)** records every record-enabled track; each pass is a take in the track's take folder. With **CYCLE (C)**, each pass over the yellow range is a take. Recordings started from LUNA's own button are taken in too.
- **Quick Swipe Comping (Q)**: drag across a take to choose that part; drag an edge and the neighbour follows (Shift: leave silence); drag the middle to move a section; click another take to switch the section there; Shift-click removes a section; click a take's name to fill the silences with it (Alt: the whole take, Shift: take it out).
- **Quick Swipe off**: move takes and cut them with SLICE.
- **Take folder menu**: play any take or comp, new, duplicate, rename, delete, Export to New Track, Unpack to New Tracks, Flatten, Flatten and Merge, open the comp in the Sample editor.
- The comp is on the LUNA track as ordinary clips with equal-power crossfades (XFADE, 10 ms), so it plays, mixes and bounces without the Add On. UNDO / REDO on the page undo comp edits.
- **Careful:** takes a comp does not use have no clip in LUNA. Do not run LUNA's unused-media clean-up on a session whose takes you still want.

## 0.9.38

- **EQ TYPE on the 4000 G changes the knob colours again.** Off: HF red, LF orange. On: HF pink, LF black.
  - The plug-in's two settings are now always two colour sets, whatever it calls them. Pink and Orange were both read as "off" since 0.9.18.
  - The switch is also found when it shows only 0 / 1, or is named "EQ Pink", "EQ G/E", "292/242" and the like.
  - After a change to another plug-in with the same number of parameters, the strip could stay attached to the old plug-in's EQ TYPE. Strips now compare the parameters themselves.
- EQ TYPE's tooltip shows the setting in the plug-in's own words.
- **Bug sweep:** a parameter that arrived while a strip was being built could be left out of its knob and shown as an extra.

## 0.9.37

- **The fader's meter warns.** Its top turns yellow above -6 dBFS (nearly clipping) and red when the channel clips (0 dBFS). Red stays for a second, so a single peak can be seen. On every strip and the G BUS.
- **CLIP GAIN**, a purple knob at the right of GAIN and INV on every channel (on a Neve strip, under the plug-in's name), -36 to +36 dB:
  - Recorded audio: LUNA's own clip gain. Every clip on the track moves by the same amount, so clips that differ keep their differences (the value shows the loudest, with a *), and a clip-gain line drawn on a clip keeps its shape.
  - Sample channels: the same, and clips written later get it too. LUNA's Undo moves the knob back.
  - Instrument channels: LUNA has no clip gain on MIDI clips, so the velocities of the notes the Add On writes are scaled (127 at most), in every pattern. Steps and Piano roll notes keep their own values. A drum linked to its multi-out track scales the drum's notes.
  - Drag, mouse wheel or arrow keys (Shift: fine); double-click for 0 dB; right-click to type a value.
- **Bug sweep:**
  - Mono sample channels sometimes lost a note's velocity: LUNA lists a new clip a moment before its position, and the clip's gain was then skipped.
  - Opening a recorded track in the Piano roll or Sample editor dropped the take's clip gain.
  - G BUS: a control whose steps LUNA reports late is now redrawn with them.

## 0.9.36

**The Sample editor is attached to the Channel rack by default**
- It opens under the channels, which make room for it. DETACH floats it; the Add On remembers which you use. (It starts attached once for everyone, whatever an older version saved.)
- Opened from another view, it brings the Channel rack up. Maximize covers the window, and un-maximize puts the editor back where it was.
- Drag its title bar to change its height. In a short or narrow window it gives up the graph editor and the zoom buttons before the waveform.

**The G BUS adapts to its compressor, as the channel strips do**
- It shows the loaded plug-in's own controls: THRESHOLD, RATIO and the rest only when the plug-in has them, then every other parameter. On/off parameters are buttons, modes are stepping buttons, values are knobs. Past 12 extra controls the rest fold under MORE.
- Values are the plug-in's own text, live. The marks under a knob are the plug-in's steps or end values once LUNA has shown them; the SSL panel's marks are printed only for plug-ins that copy it.
- Lit buttons and knob caps change with the plug-in: SSL, townhouse, glue, 1176, LA-2A, tube, API, Neve and FabFilter styles, and a colour of its own for anything else.
- Right-click any extra control to use it as THRESHOLD, RATIO, MAKE-UP...; right-click a main knob to choose what it drives.
- The gain-reduction meter says NO READING for a compressor that reports none and has no threshold to estimate from.

**Bug sweep**
- A file dropped on the attached editor's waveform became a layer and also a new channel. Now it is only a layer.
- Ctrl+Z and Alt+Del in the attached editor acted on the Channel rack.
- Maximize used to detach the editor for good; opening two channels quickly could show one with the other's audio; changing session left the old session's editor and arpeggiator open.
- G BUS: "Auto Release" could take the RELEASE knob, an LA-2A's Peak Reduction was taken for a meter, a plug-in swapped or removed in LUNA itself was not always followed, and plug-ins only LUNA's browser lists could not be loaded.

## 0.9.35 (bug sweep)

**Lost or moved work**
- Changing the pattern or the focused session right after an edit no longer drops that edit. Undo after New or Clone pattern no longer overwrites the new pattern.
- Changing START BAR moves only the pattern's own clips. It used to drag recorded audio (a vocal take) and other patterns' sample clips along.
- One channel that cannot be written (a missing file, say) no longer stops the other channels and the save. The status line names it.
- APPLY in the Sample editor keeps the channel's Mono / Poly setting, its regions and its "recorded audio" row.
- The arpeggiator panel closes when the Piano roll moves to another channel; its CANCEL could put the notes on the wrong one.

**Drums linked to multi-out audio (0.9.33-0.9.34)**
- INSERT on all channels, SSL on every channel, SEND ALL CHANNELS, MULTI-OUT, Route to own insert and dropped effects now go to the drum's audio track, not its silent MIDI track.
- Rendering a linked drum renders its own audio and mutes that, so the rack LED turns it back on. Rendering a channel again no longer renders it muted.
- Renaming a linked drum renames its audio track; deleting the drum gives the audio track its own name back.
- Link every drum: exact names win ("Ride" no longer takes "Ride 1").

**Playing and editing**
- PASSES: when a Piano roll note makes the pattern longer, the other channels' later passes move with it.
- Mono sample channels: a pattern made shorter clears its old clips past the new end.
- Channels added to a 32/48/64-step pattern use all its steps, and rows that fill the pattern grow with it (a row's own length is kept).
- Each channel keeps its own Insert number; routing one at a time no longer makes them all "Insert 1".
- Nudging, transposing and dragging notes at the edge keeps a chord's shape. A cancelled drag no longer sticks. Swing, Root note, Swing mix, Cut itself and Alt+wheel velocity can be undone.
- Sliced channels preview the slice LUNA plays, and the Piano roll playhead hides after the last pass.
- Closing the insert picker while it loads no longer leaves a key handler behind, a recording that cannot be read no longer redraws endlessly, and RESCAN PLUG-INS also refreshes the browser's plug-in list.
- Mix view: the SSL button for every channel is button-sized again, and strips no longer show through to the right of the G BUS.

## 0.9.34 (console input from drum plug-ins, fixed)

- A linked drum's **rack row** (mute LED, pan, volume, output) now controls its multi-out audio track, not the silent MIDI track.
- **Link every drum** (drum strip IN menu, or the kit's instrument strip): multi-out tracks named after a drum go to that drum, the rest in order (MULTI 1 = first drum...).
- An audio track can stand in for only one drum (picking it for another drum moves it, no more doubled strips). Unlinking or moving gives the LUNA multi-out track its original name back.
- Links to deleted tracks are dropped (the audio no longer disappears from the rack and console), and a hidden drum gives its audio track back to the rack.
- The IN menu also finds multi-outs LUNA lists as plain instrument tracks ("MULTI 2", "Out 3-4"), and lists audio tracks under Other tracks. An audio track's IN menu can give it to a drum.
- "Make multi-out tracks..." opens the plug-in only when you click OPEN PLUG-IN.

## 0.9.33

- **Console inputs.** Every strip has an **IN:** button under COLOUR / SSL.
  - Audio tracks list LUNA's hardware inputs (Apollo, Hi-Z…) and No input.
  - Drum tracks (multi-out kits) can take their audio from a LUNA multi-out track: pick one under "Use multi-out track…". The drum's strip then shows and controls that audio, the multi-out track is renamed "<drum> Audio", and it isn't shown a second time on the rack. "MIDI to <plug-in> (main out)" undoes it. "Make multi-out tracks…" explains the plug-in's MULTI-OUT MIXER (the SDK can't make plug-in outputs itself) and opens the plug-in.
  - A multi-out track can also be linked from its own IN menu.
- **Piano roll right-click.** The desktop / browser menu no longer appears anywhere in the Add On (text fields keep theirs). Right-click a note deletes it (FL), right-click a selected note opens the selection menu, and right-click on empty space, the keyboard or the ruler opens the Piano roll menu.
- **Slide / Porta like FL.** The buttons only change the selected notes (toggle; lit when all selected notes have it, dim when nothing is selected). New notes are always drawn plain. S / O keys and the selection right-click menu (Slide / Porta) do the same.

## 0.9.32 (built on 0.9.30; 0.9.31's one-plug-in-per-drum audio tracks were taken back out)

- **Drum tracks play the sounds they are named after.** Each drum plug-in now uses its own note
  map. Addictive Drums 2 is not General MIDI (hi-hats on 48-59, toms 65-71, cymbals 77-89), so
  its tracks are now Kick 36, Snare 38, Hi-Hat Closed 49, Hi-Hat Open 54, Tom 1-4 71/69/67/65,
  Cymbal 1-4, Ride 1 60, Flexi 1 and so on, named as AD2 names them. MPC plug-ins get Pad
  A01-A16. Others keep the General MIDI map. Drum tracks made by earlier versions on Addictive
  Drums 2 move to the right notes (and tom names) when the session opens. Kit tracks are placed
  in the folder one by one, so they keep the kit's order.
- **Swing fixed:** 100% is now FL Studio's full swing, a triplet shuffle (the off 16th a third of
  a step late). It was going half a step, too far.
- **Arpeggiator: FL's Piano roll Arpeggiator options**, on the channel arpeggiator and on
  selected Piano roll notes:
  - PATTERN: score patterns (rows = the chord's notes from the lowest, columns = steps of TIME)
    in place of the direction: 12 presets, plus your own (EDIT: click cells to place notes,
    right-click to lengthen; saved with the session).
  - PAT MODE: Normal, Flip (vertical), Alternate.
  - TIME MUL: 2x / 3x / 4x slower, 2x / 4x / 8x faster.
  - RANGE MODE: Normal (low-high), Flip (high-low), Alternate (low-high-high-low).
  - SYNC: Chord (restarts when a chord note starts or ends), Block (runs until every note is
    off), Time (one clock from the pattern start, no repeats).
