# Possum

![Possum](../Possum/Source/res/PossumLogo.png)

**User Guide - draft 1.0**  
*An extensible event player that currently happens to be a digital audio workstation.*


## Contents

1. [Welcome to Possum](#1-welcome-to-possum)
2. [Getting started](#2-getting-started)
3. [Tour of the workspace](#3-tour-of-the-workspace)
4. [Your first composition](#4-your-first-composition)
5. [Working with the timeline](#5-working-with-the-timeline)
6. [Commands, selections, and editing](#6-commands-selections-and-editing)
7. [Tracks and arrangements](#7-tracks-and-arrangements)
8. [Making sound: Tone, Noise, and Sample](#8-making-sound-tone-noise-and-sample)
9. [Understanding note envelopes](#9-understanding-note-envelopes)
10. [Spline automation and effects](#10-spline-automation-and-effects)
11. [Playback, auditioning, and looping](#11-playback-auditioning-and-looping)
12. [Saving, exporting, and sharing](#12-saving-exporting-and-sharing)
13. [Workflow recipes](#13-workflow-recipes)
14. [Troubleshooting](#14-troubleshooting)
15. [Quick reference](#15-quick-reference)
16. [Glossary](#16-glossary)

---

## 1. Welcome to Possum

Possum is a... well, it could be a lot of things.

Its underlying engine, **Nucleus**, schedules commands on tracks. A command belongs to a plug-in device; when the timeline reaches that command, the device does its job. That could be to generate a musical tone, play a sound sample, change an effect, or-one day-control something that isn't audio at all.

**Today, Possum is a digital audio workstation.** You can compose with synthesized tones, colored noise, and recorded samples; arrange their timing and pitch; draw animated effects using splines; audition your changes; and render a finished WAV file.

Unlike a traditional MIDI piano roll, a Possum composition is fundamentally **a set of timed commands**. Music is one particularly satisfying application of that idea.

### The three concepts worth learning first

**Track:** A lane that groups commands and has its own properties. Tracks can hold overlapping sounds when allowed, plus automation commands that shape their sound.

**Command:** An event placed at a time on a track. A Tone command, for instance, carries a waveform shape, pitch, duration, and envelope properties. Its left-to-right position gives its start time; its vertical position generally represents pitch or another configured value.

**Envelope:** There are *two* kinds to understand. A Tone or Noise command has an internal **five-point amplitude envelope**. Separately, Possum has **spline-based automation layers**-volume, pan, pitch bend, filters, delay, reverb, and others-that act on entire tracks or the master output.


### What Possum is-and isn't-yet

Possum is an evolving creative application. It already handles multitrack composition, custom synthesis, WAV samples, transport controls, editing, grouped property changes, automation, and WAV export. The Nucleus architecture also supports other kinds of timed actions, but synchronized laser shows, lighting rigs, and similar ideas are **possibilities, not currently documented Possum features**.

The editor is organized around a **seconds-based timeline**. Tempo and musical meter can be useful ways to *snap and display* positions, but they do not redefine the underlying command times. Don't assume imported MIDI arrangements or conventional DAW beat maps exist simply because the interface looks familiar.

## 2. Getting started

### Installing or building

Possum is a native **Windows** application written in C++ using MFC. If you have an installer or release build, use the instructions packaged with that release. If you're building from source, use Visual Studio with the MFC C++ workload and the dependencies required by the included Nucleus plug-ins.

Some optional plug-ins can require additional components. For example, the **Speech** plug-in has used a Microsoft Cognitive Services Speech SDK NuGet package. Restore the project's NuGet dependencies if Visual Studio reports a missing `.targets` file. You don't need to understand that dependency to write music with the Audio plug-in.

### First launch

On startup, Possum initializes Nucleus, discovers available plug-ins/devices, and opens the main MFC workspace. The splash screen introduces the Playing Possum logo while this happens.

The main window contains the active composition in the center, with dockable panes and toolbars around it. Pane arrangements can vary because MFC restores saved user layouts. If your workspace doesn't match a screenshot in this manual, look for the relevant pane under the **View** menu and arrange the dockable windows as you prefer.

### Create a new project

1. Choose **File → New** (or its New toolbar action).
2. A new Possum document opens in the timeline. In the reviewed source, a new document starts with several ordinary lanes, including **Audio 1**, **Audio 2**, **Control**, and **Markup 1**, plus a master-effects lane maintained by the editor. A newer build may use different names or ordering.
3. Choose an **Audio** lane for your first sound. Avoid using the master-effects lane for ordinary Tone and Sample commands.
4. Save the document using **File → Save As**. Native project files use the **`.possum`** extension.

Possum uses a multiple-document interface: you can have more than one composition open in separate document tabs. Remember which document is active before editing properties or pressing Play.

### Open an existing project

Choose **File → Open** and select a `.possum` file. The Open dialog also includes importable formats advertised by any registered Nucleus importers; the actual choices depend on the plug-ins available in your build. Opening an unfamiliar format is not the same as guaranteeing full-fidelity import of every effect or automation command.

### A good first habit

Create a working folder for each composition and keep any WAV files it references nearby. The project stores paths to sample files; moving a `.possum` file without those assets can leave the composition unable to find its sounds.

## 3. Tour of the workspace

![S01 - complete workspace](images/Possum_Screen01.png)

### Timeline and track headers

The **timeline** is the large editor containing horizontal rows. Time increases from left to right; the cursor positions within a row determine where and, for pitched commands, at what frequency the command is placed. Notes appear as horizontal rectangles, with longer rectangles representing longer durations.

The **track header** at the left identifies the lane and provides controls such as enabling/disabling that track, selecting its properties, resizing its row, and choosing an automation layer. The line above the rows shows time; the lower horizontal scrollbar moves through the composition.

A **playhead** advances as Nucleus runs. A separately selected start time can also be displayed, giving you an easy way to begin playback from a particular location.

### Devices and available commands

The **Devices** pane lists the devices discovered from Nucleus plug-ins. The Audio device supplies commands including **Tone**, **Noise**, and **Sample**, plus track/global effect commands. Drag an available command from the browser onto a compatible timeline lane to create it.

Commands are not all interchangeable. A global effect belongs on the master lane; a track effect belongs on a regular track. An unavailable or incompatible command cannot necessarily be inserted everywhere.

![S02 - device / command list](images/Possum_Screen02.png)

### Properties pane

Click a command to inspect or change its parameters. Click the empty portion of a track header to inspect **track properties** instead. The Properties pane organizes fields into named groups where appropriate.

If multiple commands are selected, the pane becomes a **multi-edit inspector**: it shows properties shared by all selected commands. A field with differing values is marked as mixed or `<multiple>`. Editing that field changes it in the selected commands **without overwriting their other individual values**.

![S03 - properties](images/Possum_Screen03.png)


### Command List pane

The **Command List** is a chronological view of commands in the active document. It includes information such as time, track, device, command type and any available tag. It reflects the selection made in the timeline-and is another useful place to select commands.

It uses a virtual list, so even large projects with thousands of commands can remain responsive. Its **Filter** context-menu submenu can show all commands or a previously saved named filter. A filter affects what appears in the list; it does **not** delete commands from the document.

![S08 - command list](images/Possum_Screen08.png)
![S08a - filter selection](images/Possum_Screen08a.png)
![S08b - filter configuration](images/Possum_Screen08b.png)


### Media, Products, and other panes

Possum also exposes **Media** and **Products** panes, along with application toolbars. Their exact contents depend on the current build and installed devices. For importing a simple WAV sample, you can use **Windows Explorer drag-and-drop directly onto the timeline**, even if you haven't configured the Media pane yet.

### Transport and layout toolbars

The playback toolbar has **Play/Pause**, **Stop**, **Rewind**, **Loop**, a time display, and stereo level meters in the developed UI. The layout toolbar includes **Snap** and **Audition**, along with commands related to track presentation. Toggle buttons indicate enabled modes.

![S11 - Playback panel](images/Possum_Screen11.png)
![S11a - Layout panel](images/Possum_Screen11a.png)


## 4. Your first composition

Here is a quick walkthrough that starts with nothing and ends with a WAV file. It intentionally uses the simplest Audio device command, **Tone**.

### Step A - Add your first note

1. Create a new composition and choose a regular Audio track.
2. In the Devices browser, locate the Audio device's **Tone** command.
3. Drag the Tone onto the timeline near the start of the track.
4. Move the mouse vertically before dropping to choose a pitch; higher placement means a higher frequency on a logarithmic pitch track.
5. Click the resulting note. In Properties, choose **Waveform Shape: Sawtooth** or **Triangle**.
6. Set **Duration (s)** to approximately **0.5**.

The default time snap may move the insertion point to a nearby grid position. You can temporarily turn off Snap if you're trying to place something between grid steps.

### Step B - Build a phrase

Select the first note and use **Ctrl+D** to duplicate it. Drag the duplicate to a new time and pitch. Repeat a few times, or insert additional Tone commands from the Devices browser. Try a simple four-note motif. There is no need to record through a microphone; the Audio plug-in synthesizes these notes when you play the composition.

To edit the pitch, drag a note vertically. On a logarithmic track, vertical movement represents musical intervals rather than a linear change in hertz. To change duration, drag its left or right edge. Select several notes to move or resize them as a group.

### Step C - Listen and adjust

Press **Play**. Listen to the notes as they occur on the timeline. Press **Pause** to suspend playback, **Stop** to stop, or **Rewind** to return to the beginning. Select a position on empty timeline space to establish a start location, then Play from that position.

Try selecting all four notes and changing **Waveform Shape** to Triangle. Their pitches should stay distinct even though you changed every waveform at once.

### Step D - Make a curve

Choose the **Volume** automation layer for the track using the small colored buttons in its header. Double-click in the timeline to add control points. Drag those points to form a curve-perhaps beginning around full volume and tapering toward the end. Play again and listen to the entire track fade.

If double-clicking seems to add nothing, check that you are on an active, visible automation layer and not clicking an existing point or a tangent handle.

### Step E - Export

Choose **File → Export**, supply an output WAV filename, and allow Possum to render the composition. The reviewed Audio renderer produces **48 kHz, stereo, 16-bit PCM WAV** output, with a short extra tail to accommodate delay and reverb.

Listen to the WAV outside Possum to confirm the complete render, and save the `.possum` source separately so you can return to the arrangement later.

## 5. Working with the timeline

### Time, zoom, and scrolling

Time is measured in seconds. Zooming changes only how much time is visible-it does not change command timing. To move through a long arrangement, use the horizontal scrollbar or **Shift + mouse wheel**.

| Gesture | Effect |
|---|---|
| Mouse wheel | Scroll tracks vertically |
| Shift + mouse wheel | Scroll timeline horizontally |
| Ctrl + mouse wheel | Zoom time horizontally, near the cursor |
| Ctrl + Shift + mouse wheel | Zoom the track's vertical value or pitch range, near the cursor |

The track-header boundary can also be dragged vertically to resize the height of a lane. This changes how much room you have for pitch or envelope editing, not the sound itself.

### Snapping

Use **Snap** on the layout toolbar to enable or disable snapping globally. A track also carries settings for its own **time snap** and **value/pitch snap**, with separate enable flags. With global Snap enabled, new commands and several editing gestures align to the configured intervals.

Pitch tracks often use a logarithmic vertical scale: a given number of vertical steps corresponds to the same musical interval regardless of whether the note is high or low. Other tracks can be configured for linear values. Look in the selected track's Properties under its **Editor** settings for row height, minimum/maximum values, time interval, snap options, and scale behavior.

### Track clefs and pitch presentation

Some track presets display a clef or named scale/reference arrangement. These are editor presentation and snapping aids; the underlying command still stores a numeric value such as frequency. If a musical staff or labeled clef is visible, do not confuse it with a MIDI file or a hidden transposition system. For precise sound design, you can always inspect the command's frequency in Properties.

### Selected time and playhead

The **selected time** is the location you choose for beginning or placing work. The **playhead** reflects transport progress. They are not necessarily the same line. Starting playback from a selected location is useful when working on a particular passage; the active timeline display does not have to start at zero.

## 6. Commands, selections, and editing

Possum's core editing idea is that you operate on **the currently selected commands**. That can mean one tone, a chord, a set of drum samples, several envelope points, or a mixture of compatible items.

### Selecting in the timeline

- **Click a command:** Select it.
- **Ctrl+click:** Add or remove an individual command from the selection.
- **Drag from empty timeline space:** Draw a rectangular selection box. Enclosed/intersecting notes and eligible active-layer points become selected when you release.
- **Shift + box selection:** Add enclosed commands without first clearing the selection.
- **Ctrl + box selection:** Remove enclosed commands from the current selection.
- **Click empty space:** Clear the selection and set the selected timeline time.

The editor checks envelope points before conventional note rectangles during hit-testing, since tiny automation handles would otherwise be difficult to grab.

### Selecting in the Command List

Because the Command List is strictly chronological, it is particularly convenient for selecting a passage without drawing a large rectangle.

- Click a row to select a command.
- **Ctrl+click** toggles an individual entry.
- **Shift+click** selects the contiguous range between the anchor row and the clicked row.
- **Ctrl+Shift+click** adds that chronological range to the existing selection.

Selections made in the list and the timeline refer to the same underlying commands. If a filter hides some commands, the list's range reflects its currently *visible* chronological rows.

### Moving and retuning

Drag the body of a selected command horizontally to move it in time. Drag vertically to change a pitched command's frequency. If several commands are selected, the edit operates on the group; their relative timing and intervals are preserved as the editor applies the movement. The editor refuses operations that violate a track's permitted overlap or timeline bounds.

The time and pitch grid can influence the final placement when Snap is enabled.

### Resizing

Move the pointer near the left or right end of a sufficiently wide note until the horizontal-resize cursor appears. Drag the edge to change duration. For a **left-edge** resize, the starting time also moves, preserving the far end of the command. Resizing is constrained by the minimum duration and track overlap rules. Envelope control points are instantaneous commands and do **not** have a note-like duration to resize.

### Scaling an entire selection: Z + drag

For a more musical time edit, hold **Z** and drag the left or right edge of a selected note, or the position of a selected envelope point. Rather than resize just one event, Possum proportionally scales the **entire selection** in time. The far endpoint of the selected time span acts as the stationary anchor.

- Move the grabbed side **away** from its anchor to stretch the passage (factor above 1.0).
- Move it **toward** the anchor to compress or speed up the passage (factor between 0 and 1.0).
- Note durations scale together with their start times. Envelope control-point *times* scale; their tangent vectors need not be rescaled.
- Snapping, minimum note duration, overlap restrictions, and the zero-time boundary still apply.

For example, a 12-second phrase scaled to half its previous width becomes approximately 6 seconds long. The spacing and note durations change proportionally. Samples use their configured duration for playback, with time-stretching in the Audio renderer.

![S10 - pre-scale](images/Possum_Screen10.png)
![S08 - post-scale](images/Possum_Screen10a.png)

### Copy, cut, paste, duplicate, and delete

| Shortcut | Action |
|---|---|
| Ctrl+C | Copy selected commands |
| Ctrl+X | Cut selected commands |
| Ctrl+V | Paste copied commands |
| Ctrl+D | Duplicate selection |
| Delete | Delete selected commands |
| Ctrl+Z | Undo |
| Ctrl+Y | Redo |
| Esc during time scaling | Cancel the scaling gesture |

**Copy and paste** preserve relative timing and relative track positions for multi-track selections. Keyboard paste uses the selected timeline time and an appropriate destination lane; right-clicking at a location and choosing **Paste** uses the clicked lane and time. Because master effects and ordinary track commands belong on different kinds of lanes, incompatible destinations are rejected. Overlap restrictions can also prevent a paste.

**Duplicate** creates a copy of the current selection offset past its selected time span, then selects the duplicates for further editing. This is useful for repeating melodic phrases or drum patterns.

**Undo/redo** records group operations as transactions where supported: a multi-command property change, group resize, and proportional scale each become manageable edits rather than hundreds of unrelated steps.

### Editing properties on many commands at once

The Properties pane is especially powerful with a selection. Select several Tone commands, then edit **Waveform Shape**, **Peak Proportion**, **Sustain Level**, or any other property shared by every selected command. Only the changed field propagates.

When selected commands have different frequency values, the frequency field reads **mixed** or `<multiple>`. If you change a different property, each note keeps its own frequency. If you deliberately edit Frequency, all selected commands receive your new value. Mixed selections of unrelated command types show only compatible shared properties.

A single edit is recorded as a single Undo operation. A proposed batch duration change can be refused if even one selected command would become too short or violate an overlap rule.

## 7. Tracks and arrangements

### Track headers, enabling, and properties

Click a track header to show its properties. The **Enabled** checkbox at the header controls whether that track contributes audio during playback. Disabling a track is a handy way to isolate an arrangement, compare sections, or focus on a part. It does not delete the track or its commands.

A track's properties also define its editor row height, vertical scale, minimum/maximum values and snap configuration. Higher rows are useful when drawing detailed curves; compact rows help display large arrangements.

### Inserting and removing tracks

Right-click in the track area to find **Insert Track Above**, **Insert Track Below**, and **Remove Track** actions. The master lane is protected from ordinary deletion. Tracks are arranged vertically; commands stay with their owning tracks as the arrangement grows.

**Important:** Some source snapshots show a **Duplicate Track** menu entry whose handler is unfinished or misrouted. This guide deliberately does not treat track duplication as a verified feature. Use command duplication for reliable repetition until the current build is checked.

### The master-effects lane

Possum maintains a special **master-effects track** in addition to regular tracks. Its automation affects the combined output rather than an individual musical part. This makes it useful for whole-song fades, final filtering, or a change in the overall stereo picture.

Think of regular tracks as instruments or buses and the master lane as a final processing stage. Both expose similar named automation layers, but they operate at different scopes.

### Chords and overlapping commands

Where a track allows overlapping commands, several notes can sound together. This is how you create chords or layered timbres. A track configured to disallow overlap will prevent conflicting placement or edits; if a paste, move, or resize is rejected, check the destination lane's overlap setting rather than assuming the tool has failed.

### Working with several compositions

You can keep multiple `.possum` documents open in the main window. Each document has its own track set and editing selection. Playback targets an active track set; before changing another composition, check the active document tab and transport state.

## 8. Making sound: Tone, Noise, and Sample

The **Audio** plug-in is Possum's current music-making engine. Its three primary musical command types are Tone, Noise, and Sample. They share the idea of an event with a start time, duration, and editable parameters, but they generate sound in different ways.

### Tone: oscillator synthesis

A **Tone** produces a periodic waveform at a frequency. The available shapes in the reviewed source are:

| Shape | Character and common uses |
|---|---|
| **Sine** | Pure, smooth; sub-bass, test tones, soft flutes, building blocks |
| **Square** | Hollow and strong; retro leads, chiptune sounds, prominent bass |
| **Triangle** | Softer with fewer upper harmonics; plucks, mallets, rounded leads |
| **Sawtooth** | Rich in harmonics; bright leads, brass-like tones, plucky keyboards when filtered |

The main editable properties include **Duration (s)**, **Waveform Shape**, **Frequency (Hz)**, **Peak Proportion**, **Sustain Proportion**, **Sustain Balance**, **Sustain Level**, and **Sustain Falloff**. Select a note and edit these directly in the Properties pane.

### Noise: shaped randomness

A **Noise** command uses a chosen noise color rather than a repeating oscillator, with the same family of amplitude-envelope controls. The five available types are:

| Type | General character |
|---|---|
| **Brown** | Low-heavy, rumbling |
| **Pink** | Warmer and less sharp than white; broadly balanced by octave |
| **White** | Wideband hiss |
| **Blue** | Emphasizes higher frequencies; brighter, sharper |
| **Violet** | Very high-frequency emphasis; thin, sizzling |

Noise is useful for percussion, breath, wind, impacts, and textures. You can shorten its envelope for a click or stretch it into a sustained atmospheric sound. Combine Noise with a Tone on the same beat for synthetic drum sounds.

The Noise command also has a Frequency property in the shared schema; do not assume changing that field functions identically to changing a pitched Tone oscillator. Use the noise type, envelope, and track filters to shape its spectrum.

### Sample: recorded audio on the timeline

A **Sample** command plays audio from a file, most commonly a WAV. To insert one without relying on the Media pane:

1. Locate a `.wav` file in Windows Explorer.
2. Drag it onto a **regular, non-master** timeline track.
3. Drop it at the desired time and pitch/value height.
4. Select the resulting Sample command and inspect its **Sample Path** and **Duration (s)** in Properties.

When a valid sample path is assigned, the Audio plug-in can derive the sample's initial duration from the decoded file. The timeline editor also maps vertical placement to the Sample's pitch multiplier. Audition mode can loop a sample while you hold a note for inspection.

A sample's **displayed/played duration** need not equal the source recording's original duration: the renderer supports stretching or compressing playback time. Pitch transposition and playback duration are separate concepts. Extremely short durations, large stretch ratios, or poor-quality source files can still create undesirable artifacts; listen critically.

### Comparing synthesis and samples

Oscillators are ideal when you want precise, easily repeatable electronic sound. Samples preserve the texture of recordings. Combining them often works well: a Noise command can add a transient, a Tone can carry pitch, and a Sample can provide percussion or a distinctive attack.

## 9. Understanding note envelopes

The per-command Tone and Noise envelope is an **amplitude shape inside a sound**, not a drawn spline on the track. It consists of five conceptual points: **S → A → B → C → E**. The five editable values distribute the note's duration and amplitude among four sections.

![Five-point envelope diagram](images/possum_envelope_animated.gif)

| Parameter | Meaning |
|---|---|
| **Peak Proportion** | Fraction of total duration used to rise from silence to peak A |
| **Sustain Proportion** | Fraction of the *remaining* duration assigned to the long B-to-C section |
| **Sustain Balance** | Splits the non-sustain remainder between the initial A-to-B decay and the final C-to-E release |
| **Sustain Level** | Amplitude at B relative to peak A |
| **Sustain Falloff** | How far amplitude falls during B-to-C; higher values yield a more sloping sustain |

The internal numeric values are **normalized from 0.0 to 1.0**, even if a property label includes `%`. For example, **0.10** means ten percent of the corresponding normalized range. In these controls, a larger duration does not automatically change the normalized proportions; it stretches the entire envelope in time.

### A useful way to think about S–A–B–C–E

1. **S–A:** Attack-how quickly the note reaches its loudest point.
2. **A–B:** Initial decay-how much brightness or energy seems to fall away after the attack.
3. **B–C:** Sustained portion, which can be flat or continue fading.
4. **C–E:** Release-the final fall to silence by the end of the command.

If Sustain Level is near 1.0 and Sustain Falloff is low, the note stays loud. If Sustain Level is lower and Sustain Falloff is high, it behaves more like a plucked string. If Peak Proportion is nearly zero, the attack is almost instantaneous.

### Example: a bright plucked keyboard

Try a **Sawtooth** Tone with **Duration 0.5 s**, **Peak Proportion 0.01**, **Sustain Proportion 0.80**, **Sustain Balance 0.12**, **Sustain Level 0.45**, and **Sustain Falloff 0.90**. Add a track Low-Pass envelope to soften the upper harmonics. This won't perfectly reproduce a harpsichord, but it makes an expressive electronic pluck and is a good starting point for experimentation.

For softer mallet-like sounds, try **Triangle** with a rapid attack and falling sustain. For long pads, use a gentler attack, a higher sustain level, and a low falloff.

## 10. Spline automation and effects

The editor's colored automation layers are separate from the internal note envelopes. They are **curves across timeline time**. They can change the behavior of sounds that have already been scheduled and can operate on a single track or the whole mix.

### The available layers

The developed Audio plug-in provides ten named effects in both **Track** and **Global** forms:

| Layer | Range in the editor | What it controls |
|---|---:|---|
| Volume | 0–2 | Linear amplitude multiplier |
| Gain | −24 to +24 | Additional gain, in dB |
| Tremolo | 0–1 | Strength of periodic volume modulation |
| Pitch | −12 to +12 | Pitch-bend offset, in semitones |
| Vibrato | 0–12 | Strength of periodic pitch modulation, in semitones |
| Pan | −1 to +1 | Stereo position: left through center to right |
| Delay | 0–1 | Delay wet-mix amount |
| Reverb | 0–1 | Reverb wet-mix amount |
| Low pass | 0–20,000 | Low-pass cutoff frequency, Hz |
| High pass | 0–20,000 | High-pass cutoff frequency, Hz |

The exact numerical presentation of a layer is editor-dependent; its meaning is defined by the Audio plug-in. The current delay and reverb implementations automate **wet level**, not arbitrary delay time or reverb-room parameters. Current vibrato/tremolo rate is fixed internally rather than a separate rate envelope.

### Choosing and showing a layer

Near the bottom of each track header is a set of small colored layer buttons. **Click** one to make it the active layer for editing; this also makes that layer visible. **Shift+click** (or **Ctrl+click** in the reviewed editor) toggles a layer's visibility while leaving other visible layers alone.

You can show several curves at once. The **active** curve is the one whose control points and tangent handles you can interact with; other visible curves remain for context. The selected layer is outlined in the header, and hovering can show the layer's name and visibility state.

### Creating control points

Activate a layer and **double-click** in its timeline area to insert a point. The insertion time follows Snap if enabled. If the point falls between existing points, Possum evaluates the curve there and assigns the new point a value and slope that closely match the existing segment, so inserting it needn't introduce a sudden jump.

Double-clicking an existing point selects it rather than creating a duplicate at the same location.

### Editing points and tangents

- Drag a **control point** to move it in time and value. Selected points on the same active layer can move together.
- Drag the point's **tangent handle** to change the curvature between points. The handle represents a time/value direction for Hermite interpolation.
- Use **Ctrl+click** on a point to toggle its selection. Draw a box around active-layer points to select several.
- Use **Z+drag** on a selected point to time-scale a larger selection, rather than adjusting that point's value alone.

Automation curves are evaluated between points. They can produce gentle fades, sharp dips, swells, stereo movement, filter sweeps, pitch bends, or deliberate effects transitions. Extreme values or tightly clustered points can create abrupt sonic changes; try easing the tangent handles to soften them.

### Track versus global automation

**Track automation** shapes sounds owned by that track. For example, panning one instrument left doesn't move all other tracks. **Global automation**, placed on the master lane, shapes the combined output: useful for a final fade, a master filter sweep, or an overall gain adjustment.

For clean arrangements, use track-level effects to separate individual parts, then global effects sparingly for whole-composition changes.

### Filters in practice

The current Low-Pass and High-Pass effects are simple one-pole filters. A Low-Pass cutoff near the upper end is effectively bypassed; lowering the cutoff removes increasingly more brightness. High-Pass starts from its neutral low cutoff and removes low frequencies as raised. The cutoff's perceived effect isn't linear in Hertz, so expect most audible changes toward the low end of the frequency scale.

For a bright Sawtooth melody, try Low-Pass values in the **2,000–6,000 Hz** area. For a bass part, a lower cutoff often sounds warmer. Pair delay or reverb with a short pluck to give the arrangement a longer audible tail without lengthening every note.

## 11. Playback, auditioning, and looping

### Transport controls

**Play/Pause** toggles between running and paused playback. **Stop** ends playback. **Rewind** returns to the beginning and resets the selected start time in the reviewed implementation. The time display shows current position and other timing information; the stereo meters indicate current output activity.

Possum can start playback from a selected timeline position. A newer transport revision also signals a **natural end-of-playback event**, allowing Possum to stop automatically or restart if looping is enabled. The developer has described the loop behavior; the exact timing and current UI wording should be confirmed against the latest build.

### Audition mode

Turn on the **Audition** toggle in the layout toolbar. When you click and hold an audible command (Tone, Noise, or Sample) while editing is permitted, Possum plays it temporarily. Overlapping selected notes can be auditioned together, allowing you to inspect chords. Move vertically while holding the note to hear changes in pitch; release to end the audition.

Audition is not the same as starting the whole composition. It is a short, immediate way to hear a sound without pressing Play, and it can loop samples. It normally operates while regular transport playback is stopped because structural timeline edits are intentionally restricted during playback.

### Why sound may continue briefly

The Audio device is a continuous output callback and its DSP buses can contain echoes and reverberation after the last scheduled note. The transport reaching the end of commands is therefore not necessarily the same instant as the last audible sample. Export explicitly allows approximately **two seconds beyond the track set's reported length** for effect tails; recent live-transport revisions also provide a natural completion path.

### Playing a small section

Click empty timeline space near the passage, place the selected-time marker, then Play. You can zoom in for detailed editing without changing the actual playback schedule. If you're using Loop, test its behavior at natural end of playback rather than assuming it creates an arbitrary user-defined loop region.

## 12. Saving, exporting, and sharing

### Native projects: `.possum`

Save your work with **File → Save** or **Save As**. A `.possum` file stores the arrangement and its commands and properties; it is the format to use when you intend to keep editing later. Recent files can appear in the application's file menu.

**Samples remain external dependencies.** A Sample command refers to its source path. If you share a composition, include any required WAV assets and keep their paths resolvable, especially if you've moved the project to another computer.

### Audio export: WAV

Choose **File → Export** and select a `.wav` destination. Possum serializes a temporary copy of the active track set and passes it to the Audio plug-in's offline renderer. The reviewed implementation produces **stereo 48,000 Hz, 16-bit PCM**. It includes an extra **two-second effects tail** after the track set's length.

An exported WAV is the final rendered sound. It does **not** preserve editable notes, envelopes, or other Possum command structure. Keep both the `.possum` project and the WAV if you want to revise the composition later.

**[S13 - Export dialog]** Show the WAV Save dialog with a descriptive destination filename. A second image of the resulting WAV in Explorer is optional.

## 13. Workflow recipes

### Recipe 1 - Turn a simple melody into an electronic pluck

Create several Tone commands and select all of them. Set the waveform to **Sawtooth** and the note duration near **0.5 seconds**. Use a short Peak Proportion, medium Sustain Level, and relatively high Sustain Falloff. Then draw a Low-Pass curve around a few kilohertz on that track. You can use batch property editing to refine hundreds of notes with one change while preserving their individual frequencies.

### Recipe 2 - Make a synthetic drum

Layer a short **Noise** command with a low **Sine** Tone at the same timestamp on a track that permits overlaps. Give the Noise an abrupt attack and very short falloff; give the Tone a slightly longer but still rapid decay. Lower the tone's pitch or adjust the two levels until you get a useful thump and click. Duplicate the pair to form a pattern. A second track can carry a brighter noise hit for the backbeat.

### Recipe 3 - Give each part its own space

Put two melodic parts on different tracks. Use the **Pan** automation layer to place one left of center and the other right of center. Add a little track **Reverb** or **Delay** where it helps. Keeping stereo placement per track is often clearer than moving the entire mix through the global Pan effect.

### Recipe 4 - Shorten a whole arrangement without rewriting notes

Box-select a phrase, including any automation control points you want to move with it. Hold **Z**, grab a selected note edge on the side you want to move, and drag toward the opposite stationary anchor. The notes compress proportionally, and durations follow. Release to commit one Undo-able operation. If the scale refuses to go farther, check minimum durations, overlapping commands, or snapping.

### Recipe 5 - Fade the entire composition

Switch to the master-effects lane and activate **Volume**. Place two control points near the end, one at normal level and one at zero. Adjust their tangents for a gentle fade. This changes the entire mix without editing the amplitude envelope of every note.

### Recipe 6 - Iterate quickly without losing your original

Save a `.possum` working copy. Use the Command List to Shift-select a chronological passage. Make broad waveform or envelope changes through the multi-property inspector. Listen, Undo if needed, adjust again, then export a fresh WAV with an incremental filename. The goal is to make experimentation quick enough that listening, rather than repetitive UI work, drives the decisions.

## 14. Troubleshooting

| Symptom | Things to check |
|---|---|
| **No sound when pressing Play** | Check that an Audio device is loaded, the track is enabled, the playhead is near a note, the note has positive duration, and the device isn't paused. |
| **A WAV sample is silent or won't insert** | Confirm that it is a readable `.wav`, that Sample Path resolves, and that you're dropping onto a regular track rather than the master lane. |
| **Can't drag or edit notes** | Stop playback. Structural editing is generally disabled while Playing or Paused. |
| **Move, paste, or resize does nothing** | Check the track's overlap restriction, the minimum duration, a target time before zero, or an incompatible destination lane. |
| **Ctrl+wheel changes the wrong scale** | Ctrl+wheel changes horizontal time zoom; Ctrl+Shift+wheel changes the vertical scale of the track under the pointer. |
| **I can see an effect curve but cannot grab its points** | Make that layer **active**, not merely visible. Look for the active outline in the track header. |
| **A filter made commands disappear from the Command List** | Choose **Filter → Show All** from the Command List context menu. The underlying commands are not deleted. |
| **Batch editing changed every pitch** | Editing Frequency intentionally assigns the same value to all compatible selected commands. Undo the edit and change a different shared field instead. |
| **Z-drag won't compress further** | A selected note may be at minimum duration, a constrained track may have a collision, or snapping may be holding the edge. |
| **Playback seems to end with echo** | Delay/reverb produce audio after the last note. The transport and the Audio callback have separate lifetimes. |
| **A project works on one PC but not another** | Include external sample files and verify their stored paths; plug-in availability can also differ. |
| **Speech plug-in won't build** | Restore NuGet packages and check its SDK dependency path; this is a source-build issue, not a requirement for basic Tone playback. |
| **My pane arrangement looks different** | MFC restores saved layouts. Use View commands to reopen or rearrange dockable panes. |

## 15. Quick reference

### Mouse and keyboard

| Input | Result |
|---|---|
| Drag Tone/Noise command into an Audio track | Create a note or sound event |
| Drag `.wav` from Explorer onto regular track | Create Sample command |
| Click command | Select it and show its properties |
| Ctrl+click command | Toggle its selection |
| Drag from empty timeline area | Box-select notes/active points |
| Shift+box-select | Add selected items |
| Ctrl+box-select | Remove selected items |
| Drag note body | Move in time / change pitch |
| Drag note edge | Resize duration |
| **Z+drag** selected note edge or control point | Stretch/compress selected times and durations |
| Double-click active envelope layer | Insert automation point |
| Drag envelope point | Change its time/value |
| Drag tangent handle | Change spline curvature |
| Click layer color | Make that layer active and visible |
| Shift+click layer color | Toggle that layer's visibility |
| Mouse wheel | Scroll vertically |
| Shift+wheel | Scroll horizontally |
| Ctrl+wheel | Zoom horizontal time |
| Ctrl+Shift+wheel | Zoom vertical track scale |
| Ctrl+C / Ctrl+X / Ctrl+V | Copy / Cut / Paste |
| Ctrl+D | Duplicate selected commands |
| Delete | Delete selected commands |
| Ctrl+Z / Ctrl+Y | Undo / Redo |

### Commands and scopes

| Item | Scope | Purpose |
|---|---|---|
| Tone | Regular track | Synthesize a pitched waveform |
| Noise | Regular track | Generate colored noise |
| Sample | Regular track | Play a recorded audio file |
| Track effect control point | One track | Shape that track's audio over time |
| Global effect control point | Master output | Shape the combined output |
| Note amplitude envelope | Individual Tone/Noise command | Shape that one sound from start to end |

## 16. Glossary

**Active layer:** The automation layer whose points and handles can currently be edited in a track. Multiple layers can be visible, but only one is active for point editing.

**Audition:** A temporary playback mode used while manipulating notes, distinct from starting the composition's transport.

**Command:** A scheduled event belonging to a Nucleus plug-in device. Tone, Noise, Sample, and automation control points are all commands.

**Control point:** A time/value point that helps define a spline automation curve.

**Duration:** The playback length of a sound command, measured in seconds.

**Global effects:** Automation applied to the master output, after the individual tracks have been combined.

**Hermite spline:** A smooth curve described by points and tangent information. Possum uses it to interpolate effect values over time.

**Master lane:** A special timeline lane for global effects.

**Mixed value:** A property that differs among selected commands. It remains unchanged unless you explicitly edit it.

**Nucleus:** The underlying event scheduler, track/command model, playback engine, and device plug-in framework used by Possum.

**Selected time:** A timeline location chosen in the editor, which can be used to start playback or paste commands.

**Snap:** An editing aid that aligns positions or values to a configured interval without altering the seconds-based storage model.

**Track effect:** An automation curve applied to one track rather than to the full mix.

**Transport:** The playback controls and state (Play, Pause, Stop, Rewind, Loop).

**Voice:** One active synthesized or sampled sound in the Audio renderer. Multiple voices can overlap to form chords or layered sounds.

