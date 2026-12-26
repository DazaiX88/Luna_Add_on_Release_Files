# Step Sequencer for LUNA

An Add On for LUNA with a channel rack, piano roll, sample editor, take comping and a console-style mixer, all in one window inside your session.

**Made by Delon** · Version 1.1.3 · Needs LUNA 3.1.2 or later

> Step Sequencer is an independent project and is not affiliated with, endorsed by or sponsored by Solid State Logic, AMS Neve, Universal Audio, Waves, Plugin Alliance, Image-Line, Ableton or Apple. All product names and trademarks belong to their respective owners and are used only to identify compatible plug-ins.

## Install

[Download Latest Add-on](https://github.com/DazaiX88/Luna_Add_on_Release_Files/releases/latest)

1. Download `Step Sequencer v1.1.3.lunaaddon`.
2. Open it with LUNA.
3. In LUNA, choose **Add Ons > Windows > Step Sequencer**.

It shows while a session is open. Use the switch in the Add On's header to dock it under the timeline or float it in its own window.

## Quick start

1. Click **+ ADD CHANNEL**, or drag a sample from the browser onto the rack.
2. Click steps to turn them on. Drag to paint, right-click to clear.
3. Press **Space** to play.
4. Right-click a channel for its menu: Piano roll, Arpeggiator, Fill, Color and more.
5. Press **F9** to mix.

## Features

### Channel rack

- Each row is a LUNA track, with its own mute, pan, volume and mixer routing.
- Patterns have 16, 32, 48 or 64 steps, with swing, cloning and repeat passes.
- Each row can have its own time signature, grid, length and direction (forward, reverse, ping-pong or random).
- The graph under the rack sets velocity, note pitch, probability, repeats, timing and note length for each step.

### Browser

- Add sample folders, search them, and filter by kits, one-shots and loops.
- Drag a sample onto the rack to make a channel, or onto a sample channel to replace its sound. You can also drag files from your computer.
- **LOAD KIT** makes one channel for each sound in a drum folder.
- **PLUG-INS** lists your instruments and effects, ready to drag onto the rack.
- Drum plug-ins can be split so each drum has its own row and mixer strip.

### Piano roll

- Draw, paint, delete, mute, slice, select and zoom tools.
- Chord stamps, scale highlighting, ghost notes, note colors and an event lane.
- Slide and porta, written to LUNA as MIDI pitch bend. Set **BEND** to the same range as your instrument.
- Quantize, strum, flam, flip, chop, glue, legato, randomize and limit to key.

### Arpeggiator

- Runs live on a channel without changing its notes, or rewrites selected notes in the Piano roll.
- Direction, time, gate, octave range, repeats, chords, and score patterns you can edit.

### Chord Pads

- 8 to 48 pads, played with the mouse, computer keyboard or a MIDI keyboard.
- Voicings, tensions, transpose, presets, and assistants that suggest the next chord.
- **STEP INPUT** writes each chord you play into the Piano roll.

### Sample editor

- Start, end, loop, gain, transpose, detune, crop, reverse, volume envelope and fades.
- Six warp modes to fit a sample to the session tempo.
- Slice by transients, beats, equal regions, warp markers or by hand, then send the slices to the Piano roll.
- Layer sounds with their own gain, pan, timing, pitch, slide, porta and choke group.
- Mark regions and play each one from its own key.
- Your original file is never changed. **APPLY** makes a new file, and **REVERT** goes back.

### Comp Audio

- Add audio tracks, choose their inputs, and record take after take. With **CYCLE** on, each pass is a take.
- Drag across a take to use that part. Drag an edge to adjust it, or the middle to move it.
- Hold Shift while dragging an edge to leave silence. Shift-click a section to remove it.
- Turn off **QUICK SWIPE** to move and slice the takes themselves.
- Keep several comps, export them, unpack them to tracks, or flatten them.
- The comp plays on its LUNA track as ordinary crossfaded clips.

### Mix

- A console-style strip on every channel: input, dynamics, filters, EQ, inserts, sends, pan and fader.
- The knobs and buttons control the channel-strip plug-in you have installed, and adapt to it.
- VU meters, a live EQ curve, and a purple **CLIP GAIN** knob for the level going into the strip.
- Fader meters turn yellow near clipping and red when clipping.
- **CLASSIC LOOK** gives every strip and the G BUS dark grey panels, black needle meters and lit buttons. Press it again to turn it off. It also sets the knobs out in two staggered columns with stepped lines between the sections, and frames the G BUS. It changes the look and layout, not what the controls do.
- **G BUS** adds a glue-compressor strip that channels can be sent to.
- **MULTI-OUT → INSERTS** gives every channel its own bus.

## Compatible plug-ins

**No plug-ins are included.** The Mix window controls plug-ins you already own. Names appear here, and on the matching buttons, only to show what works with what.

| Strip | Works with |
|---|---|
| Channel strips | SSL-style channel strips, such as those from UAD, Waves, Plugin Alliance (bx_console) and SSL |
| Preamp and EQ strip | Neve 1073-style plug-ins, such as those from UAD and Waves |
| Bus compressor | G-bus-style compressors, or any other compressor you pick |

Controls are matched by name. If a knob is greyed out or moves the wrong control, right-click it and choose the right one. **EDIT** opens the plug-in's own window.

## Shortcuts

Use ⌘ instead of Ctrl, and Option instead of Alt, on a computer that has those keys.

| Keys | What they do |
|---|---|
| Space | Play or stop. With the sample waveform selected, preview the sample |
| F6, F7, F9 (or Alt+1, 2, 3) | Channel rack, Piano roll, Mix |
| Ctrl+Z, Ctrl+Shift+Z | Undo, redo |
| Alt+Delete | Delete the selected channel |

**Piano roll**

| Keys | What they do |
|---|---|
| P, B, D, T, C, E, Z | Draw, paint, delete, mute, slice, select, zoom |
| Ctrl+A, C, X, V, B | Select all, copy, cut, paste, duplicate |
| Ctrl+Q, L, U, G | Quantize, legato, chop, glue |
| Alt+A, S, F, K, Y, R | Arpeggiate, strum, flam, limit to key, flip, randomize |
| Shift+↑ / ↓, Ctrl+↑ / ↓ | Move notes by a semitone, by an octave |
| S, O | Slide, porta |

**Arrange (Comp Audio)**

| Keys | What they do |
|---|---|
| R | Record or stop |
| C | Cycle on or off |
| Q | Quick Swipe on or off |
| ↑, ↓ | Previous or next take or comp |
| F, +, − | Fit, zoom in, zoom out |
| Delete | Remove the selected section |

**Sample editor**

| Keys | What they do |
|---|---|
| R | Reverse |
| D | Draw a region |
| Z, X | Zoom to the selection, previous zoom |
| Ctrl+I, Ctrl+U | Insert a warp marker, quantize |

## Good to know

- **Unused takes:** a take that isn't in a comp has no clip in LUNA. Don't run LUNA's unused-media cleanup if you still want it.
- **Undo:** the rack, Piano roll and Arrangement have their own undo. LUNA's undo covers mixer changes and deleted tracks, but it doesn't bring back a deleted channel's steps.
- **Editing in LUNA:** if you change a pattern's clip in LUNA's own editor, use **FROM LUNA** in the Piano roll to read it back.
- **Values marked \*** (release, fine pitch, pan, Mod X and Mod Y) are saved with the pattern but not sent to LUNA.
- **Gain reduction:** the G BUS meter shows an estimate when the compressor doesn't report its own reading.
- **Testing:** this version was tested on a simulated LUNA engine, which has no real audio or plug-ins. Try recording and console control in a scratch session first.

## Changes

### 1.1.3

- New release number only. Every feature works the same as in 1.1.2.

### 1.1.2

- Classic Look: the controls are laid out and divided like a classic console channel. Gain and frequency knobs stand staggered in two columns, stepped white lines separate the sections and bands, EQ TYPE sits in the middle of the equaliser, and the compressor, gate and EQ switches are tall lit IN buttons at the bottom of their sections. The G BUS is a framed panel with its knobs in pairs and one large COMP ON button. The normal look keeps its layout, and every control does the same in both.
- Fixed: switching the EQ in or out moved everything below the EQ display, so a second click could miss the button.
- A strip now also redraws when its plug-in is loaded again with the same controls.

### 1.1.1

- Classic Look: larger flat knob caps with a slim, notched metal side in place of the wide ribbed one.
- Fixed: a dark disc under the G BUS knobs.

### 1.1.0

- New console knobs with flat color caps and a dotted scale, in the same colors as before.
- Vintage pointer and double knobs on the preamp and EQ strip, whichever plug-in it uses. The high-pass filter has its own knob.
- New metal faders, with the meter still beside them.
- New **CLASSIC LOOK** button for the whole console and the G BUS.
- Fixed: the preamp and EQ strip's background stopped short on tall strips.
- Fixed: switching sessions with the Mix open could freeze the live EQ curves.

### 1.0.1

- New description and README.
- New **?** button with the version, maker and trademark notice.
- Clearer wording in tooltips and menus.

### 1.0.0

- Fixed: overlapping notes of the same pitch no longer cut the second one short.
- Only notes that changed are written to LUNA, so saving is much faster.
- Fixed: the row direction menu was cut off.

### 0.9.35 to 0.9.41

- Comp Audio: take recording and swipe comping.
- Clip Gain knobs, and fader meters that show clipping.
- The Sample editor opens attached to the Channel rack.
- The G BUS strip adapts to the compressor you load.
- Fixed: Space, R and other shortcuts work from anywhere in their window.

## For developers

The source is plain JavaScript, HTML and CSS. Point `@uaudio/luna-builder-sdk` in `package.json` at your copy of the SDK (3.1.3), then run `npm install` and `npm test`.
