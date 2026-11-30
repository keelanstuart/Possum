# Possum

![Possum](../Possum/Source/res/PossumLogo.png)

**User Guide - revised draft 1.1**  
*An extensible event player that currently happens to be a digital audio workstation.*

Possum is for making things happen at particular times. At the moment, those things tend to make noise - often rather pleasant noise - but the underlying Nucleus engine has bigger ambitions.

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

Its underlying engine, **Nucleus**, schedules commands on tracks. A command belongs to a plug-in device; when the timeline reaches it, the device does its job. That might mean generating a tone, playing a sound sample, or changing an effect. Eventually it might mean controlling something that isn't audio at all. Possum doesn't particularly mind what the command does, provided it knows *when* to do it.

**Today, Possum is a digital audio workstation.** You can compose with synthesized tones, colored noise, and recorded samples; arrange their timing and pitch; draw animated effects using splines; audition your changes; and render a finished WAV file.

Unlike a traditional MIDI piano roll, a Possum composition is fundamentally **a set of timed commands**. Music happens to be a particularly satisfying application of that idea. Because commands belong to plug-in devices, the same scheduling model can accommodate other kinds of events without becoming an entirely different application.

### Three concepts worth learning first

**Track:** A lane that groups commands and provides its own properties and automation. Where the track allows it, sound commands can overlap to produce chords or layered textures.

**Command:** An event placed at a particular time on a track. A Tone command carries information such as waveform, frequency, duration, and its own amplitude envelope. Horizontal position represents time; vertical position normally represents pitch or the track's configured value.

**Envelope:** Possum has two related but different systems. Tone and Noise commands have an internal **S–A–B–C–E amplitude envelope** that shapes each sound over its own duration. Separately, **spline automation layers** change track or master properties over the composition's timeline. A note's envelope answers *how does this sound begin and end?* Track automation answers *what happens to this entire part as the composition progresses?*

### What Possum is - and isn't - yet

Possum supports multitrack composition, synthesis, samples, command editing, grouped property changes, automation, auditioning, and WAV export. Nucleus could support lighting, machinery, synchronized visuals, or even the occasional laser show, but those are architectural possibilities, **not promises about installed functionality**.

Possum uses a **seconds-based timeline**. Tempo, meter, and snapping are ways to display and edit time; they don't turn the underlying events into beats. This distinction is useful when mixing music with precisely scheduled nonmusical events.

## 2. Getting started

### Installing or building

Possum is a native Windows application built with C++ and MFC. For an installed or packaged release, follow its accompanying instructions. To build from source, use Visual Studio with the MFC C++ components and the dependencies required by the Nucleus plug-ins you enable. Optional plug-ins may have additional prerequisites; they aren't needed simply to make a Tone.

### First launch

Possum initializes Nucleus, discovers the available plug-in devices, and opens the main workspace. A splash screen gives the possum an opportunity to introduce itself.

The center of the window holds the active composition, surrounded by dockable panes and toolbars. Windows may move between sessions because the layout is remembered. If a pane has wandered off, look under **View** and bring it home.

### Create a project

1. Choose **File → New**.
2. Select a regular **Audio** track in the new timeline. Track names and the initial track arrangement may vary with the build or project configuration.
3. Keep ordinary Tone, Noise, and Sample commands on compatible regular tracks; the **master-effects** lane is for the combined output.
4. Choose **File → Save As** and save a `.possum` file.

Possum supports multiple open documents. Each composition has its own arrangement and selection, so check the active document tab before editing or using transport controls.

### Open an existing project

Use **File → Open** for `.possum` files. Additional formats may be available when Nucleus importer plug-ins are installed. An importer's presence doesn't necessarily mean every effect or property in the original format can be preserved.

### Keep your samples together

A `.possum` project refers to external audio files. It is not automatically a suitcase containing every WAV you've ever loved. Keep a project and its assets in an orderly folder and verify that those references still work before moving or sharing it.

## 3. Tour of the workspace

![Possum workspace, with timeline and dockable panes](images/Possum_Screen01.png)

### Timeline and track headers

The timeline contains horizontal rows. Time increases from left to right. A sound command appears as a horizontal shape; longer shapes generally indicate longer sounds. Moving a pitched command vertically changes its frequency according to the track's vertical scale.

The track header at the left identifies the lane and provides controls for enabling the track, choosing an automation layer, and changing its presentation. The ruler shows time; scrolling and zooming change what you see, not where the commands actually occur.

The **playhead** indicates playback progress. A separately selected timeline position can serve as the start position for playback or editing.

### Devices and commands

The **Devices** pane lists commands supplied by the installed Nucleus devices. The Audio device provides **Tone**, **Noise**, **Sample**, and effect-related commands. Drag a command onto a compatible lane to create an event.

Commands have destinations: a master effect doesn't belong on an ordinary audio lane, and a sample isn't a master effect. Rejected placement may simply mean you've offered the possum the wrong kind of snack.

![Audio device and available commands](images/Possum_Screen02.png)

### Properties pane

Select a command to inspect its parameters. Select the empty part of a track header to inspect track properties.

With multiple compatible commands selected, the Properties pane displays their common fields. Different values appear as **mixed** (or `<multiple>`). Changing one shared property changes that property across the selection **without resetting their other individual values**. For example, you can turn four different notes into Triangle tones without making them all play the same frequency.

![Properties for the selection](images/Possum_Screen03.png)

### Command List pane

The **Command List** provides a chronological view of the active document. It can show the time, track, device, command, and available tag. Selecting commands here also selects their timeline counterparts. Its filter chooses which commands are visible in the list; it does **not** remove them from the arrangement.

![Chronological command list](images/Possum_Screen08.png)
![Selecting a Command List filter](images/Possum_Screen08a.png)
![Configuring a Command List filter](images/Possum_Screen08b.png)

### Media, Products, and other panes

Other panes, including Media and Products, may be present depending on the build and available devices. For a quick WAV import, dragging the file from Windows Explorer directly onto a regular track is a useful alternative.

### Transport and layout toolbars

The playback toolbar provides transport commands, timing information, and stereo level meters. Layout controls include **Snap** and **Audition**. Toggle buttons indicate their current state.

![Playback toolbar](images/Possum_Screen11.png)
![Layout toolbar](images/Possum_Screen11a.png)

## 4. Your first composition

We're going to make four notes, add one effect curve, and export a WAV. No music theory exam. No soldering iron.

### Step A - Add a note

1. Create a new composition and choose a regular Audio track.
2. Find **Tone** in the Audio device's command list.
3. Drag Tone onto the timeline near its beginning.
4. Move vertically before releasing to choose a pitch; higher positions on a logarithmic pitch track mean higher frequencies.
5. Select the note, choose **Triangle** or **Sawtooth** as its waveform, and set its duration to approximately **0.5 seconds**.

If the command lands slightly away from where you aimed, **Snap** may be working as designed. Disable it temporarily for free placement.

### Step B - Make a four-note phrase

Select the first command and press **Ctrl+D** to duplicate it. Move the new note to a later time and a different pitch. Repeat until you have four notes. A useful starting pattern is:

| Note | Frequency | Start | Duration |
|---|---:|---:|---:|
| C4 | 261.63 Hz | 0.0 s | 0.5 s |
| E4 | 329.63 Hz | 0.5 s | 0.5 s |
| G4 | 392.00 Hz | 1.0 s | 0.5 s |
| C5 | 523.25 Hz | 1.5 s | 0.5 s |

These frequencies are illustrative equal-tempered notes (A4 = 440 Hz); you needn't hit every value by dragging. Use the Properties pane for precision. The times are in seconds, not beats. If snapping prevents a target placement, turn it off or adjust the grid.

To retune, drag vertically. To resize an eligible note, drag an end. You can select several notes and move or edit them together.

### Step C - Listen and change something

Press **Play**, then use **Pause**, **Stop**, or **Rewind** as needed. Select empty timeline space to choose another starting position.

Select all four notes and change their **Waveform Shape** to Triangle. Each note keeps its own frequency. Listen again: same melody, different character. That's batch editing earning its keep.

### Step D - Draw your first automation curve

Activate the track's **Volume** layer using the colored controls in its header. Double-click to add control points, then move them to make a fade across the phrase. Play the composition again.

If you see a curve but cannot edit it, ensure its layer is **active**, not merely visible. More on that in [Section 10](#10-spline-automation-and-effects).

### Step E - Export

Choose **File → Export**, select a WAV destination, and render. Open the exported file in another player to confirm it sounds as expected. Save the `.possum` project too: a WAV is the finished cake, not the recipe.

## 5. Working with the timeline

### Time, zoom, and scrolling

Time is measured in seconds. Zooming changes the view, not the command schedule.

| Gesture | Effect |
|---|---|
| Mouse wheel | Scroll tracks vertically |
| Shift + mouse wheel | Scroll timeline horizontally |
| Ctrl + mouse wheel | Zoom horizontal time near the pointer |
| Ctrl + Shift + mouse wheel | Zoom vertical pitch/value scale near the pointer |

Drag the lower boundary of a track header to resize the row's display height. This doesn't alter the sound.

### Snapping

The layout toolbar's **Snap** control enables or disables snapping globally. A track also has independent time and value/pitch snapping settings. With snapping enabled, eligible placements and editing gestures align to those intervals.

A logarithmic pitch scale makes equal vertical distances represent equal pitch intervals, rather than equal changes in hertz. Some tracks use linear scales instead. Inspect the selected track's **Editor** properties for its vertical limits, interval, scale, and snap settings.

### Clefs and pitch presentation

A clef or note grid is an editing aid. The actual sound command still stores its numeric parameter, such as frequency. Changing the editor's musical presentation isn't the same thing as converting your arrangement to MIDI.

### Selected time and playhead

**Selected time** is where you choose to work or begin playback. **Playhead time** is where transport currently is. The two need not coincide, which is particularly useful when revisiting a passage without rearranging the rest of the piece.

## 6. Commands, selections, and editing

Possum's editing operations work on the **current selection** - one command, a chord, or an entire passage of compatible events.

### Selecting commands

- **Click** a command to select it; **Ctrl+click** toggles it in the selection.
- **Drag from empty space** to draw a selection rectangle.
- **Shift + box-select** adds enclosed commands; **Ctrl + box-select** removes them.
- **Click empty space** to clear the selection and establish a selected time.
- In the **Command List**, Shift+click selects a chronological range and Ctrl+Shift+click adds a range.

The list and timeline represent the same commands. A list filter changes which rows are available for range selection, not which events exist.

### Moving, retuning, and resizing

Drag a selected command's body horizontally to move it in time; drag vertically to alter its configured value, usually pitch. Group movement preserves relative offsets where possible. Editing operations may be refused when a result would cross time zero, violate minimum duration, or conflict with a track that disallows overlaps.

Drag an eligible note's left or right edge to change duration. Resizing from the left changes its start time while holding the opposite edge fixed. An instantaneous automation control point has no note-like duration to resize.

### Scale a passage with Z + drag

Hold **Z** while dragging an eligible selected note edge or envelope point to scale a selection proportionally around the opposite endpoint. Drag outward to stretch the passage or inward to compress it. This changes event times and applicable durations together; it is not the same operation as zooming.

The operation still respects snapping, minimum durations, time zero, and overlap constraints.

![Before proportional time scaling](images/Possum_Screen10.png)
![After proportional time scaling](images/Possum_Screen10a.png)

**Sample note:** A Sample's source recording has its own length. How a scaled Sample command is rendered depends on its playback-rate and time-scaling implementation; see [Sample playback](#sample-recorded-audio-on-the-timeline) rather than assuming it behaves like a synthesizer with a freely editable duration.

### Clipboard, duplication, and undo

| Shortcut | Action |
|---|---|
| Ctrl+C / Ctrl+X / Ctrl+V | Copy / Cut / Paste |
| Ctrl+D | Duplicate the selected commands |
| Delete | Delete selection |
| Ctrl+Z / Ctrl+Y | Undo / Redo |
| Esc during scaling | Cancel the scaling gesture |

Pasting preserves relative timing and, where applicable, track placement. Keyboard paste uses the selected position and suitable destination; context-menu paste uses the clicked location. Incompatible destinations or overlaps may prevent a paste.

**Duplicate** copies the selection after its selected time span and selects the copies, making it a convenient way to repeat a phrase without turning an afternoon into a clicking marathon.

### Batch editing

Select several compatible commands and edit a shared property in the Properties pane. Only that property changes. If their frequencies differ, changing Waveform Shape leaves each frequency alone; deliberately editing Frequency makes them all use the new value. Undo can revert a grouped property edit.

## 7. Tracks and arrangements

### Track properties and enabling

Select a track header to inspect its properties. Its **Enabled** control determines whether it contributes during playback; disabling it does not delete its commands. Editor properties include row height, scale, limits, and snapping.

### Adding and removing tracks

Right-click in the track area for **Insert Track Above**, **Insert Track Below**, and **Remove Track**. The master-effects lane is protected from ordinary deletion. If your build exposes additional track commands, use its actual menus as the authority for availability.

### Master versus regular tracks

Regular audio tracks hold sounds and their track automation. The **master-effects** lane holds automation for the combined output. Use regular tracks to shape individual parts and the master lane for whole-composition fades, filtering, or other global changes.

### Chords, overlapping notes, and control tracks

Audio lanes that permit overlapping events can contain chords or layers. Other lanes, particularly command/control-oriented lanes, can enforce exclusivity and reject colliding commands, including two commands scheduled at the same time. This is intentional: not every device can meaningfully perform two conflicting actions at once.

When a move, paste, or resize is rejected, inspect the destination track's overlap rules. Don't mistake a constraint for a broken mouse.

### Multiple documents

Each open `.possum` document has its own track set and selection. Check the active document and transport state before editing or starting another arrangement.

## 8. Making sound: Tone, Noise, and Sample

The Audio plug-in provides three principal sound commands. Each is a timed event, but each creates sound differently.

### Tone: oscillator synthesis

A **Tone** generates a periodic waveform at a specified frequency.

| Waveform | Sound and common uses |
|---|---|
| Sine | Smooth and nearly pure; test tones, soft bass, fundamental building blocks |
| Square | Strong odd harmonics; retro leads and chiptune textures |
| Triangle | Gentler upper harmonics; mallets, plucks, rounded leads |
| Sawtooth | Rich harmonics; bright leads, brass-like sounds, filtered synth tones |

A Tone provides Frequency, Duration, Waveform Shape, and the normalized note-envelope controls described in [Section 9](#9-understanding-note-envelopes). Frequency determines oscillation rate; note placement on a pitched track offers a graphical way to edit it.

### Noise: shaped randomness

A **Noise** command generates a random signal with a chosen spectral character. **Color is about energy distribution across frequencies, not simply limiting individual random sample amplitudes.**

| Noise type | Idealized power spectral density | Typical character |
|---|---|---|
| Brown | Proportional to 1/f² | Low-heavy rumble |
| Pink | Proportional to 1/f | Warm, roughly equal energy per octave |
| White | Flat per hertz | Even, broadband hiss |
| Blue | Proportional to f | Sharper, high-heavy hiss |
| Violet | Proportional to f² | Very bright, sizzling texture |

The named colors describe an *overall slope* of the spectrum, not hard frequency bounds. Filters can further narrow or reshape their spectrum. Two noise colors restricted to a sufficiently narrow band may sound similar, and boosting the middle of pink noise can make it sound brighter without making its overall spectrum truly white.

Use short bursts for percussion, longer envelopes for wind or atmospheric textures, or layer noise with a low Tone for synthetic drums. Tone and Noise share the same general note-envelope model.

A Noise command may expose Frequency through a shared parameter interface; do not assume it behaves like the frequency of a sine oscillator. Noise color, its envelope, and the available filters are the more direct tools for shaping its character.

### Sample: recorded audio on the timeline

A **Sample** command plays a source audio file, usually a WAV:

1. Find a `.wav` file in Windows Explorer.
2. Drag it onto a compatible regular track.
3. Position it in time and at the desired pitch/value height.
4. Select the command and inspect its source path and playback properties.

The recording itself has a decoded source length. A sample command can also carry pitch and playback-rate information. Those must be distinguished:

- **Source length** is how much audio exists in the file.
- **Pitch multiplier** is the intended transposition or playback-pitch relationship, including adjustment by vertical placement where supported.
- **Speed multiplier** describes how rapidly the sample is traversed.
- **Duration** is the resulting command/playback length; depending on the implementation, this may be a derived, read-only property rather than an independently editable value.

For an untrimmed sample whose duration is determined *solely* by playback speed, the relationship is `duration = source length / speed multiplier`. If pitch is implemented by ordinary resampling, pitch and speed are coupled and the resulting duration changes too. Independent pitch shifting with constant duration requires additional DSP. **Do not assume independent pitch and time stretching unless the build you're using explicitly supports them.**

Likewise, shortening or scaling a Sample rectangle in the timeline need not be equivalent to trimming a file; check the resulting sample properties and listen to the output. Large transpositions or time changes can introduce audible artifacts. Audition mode is a useful place to experiment before committing.

### Combining the three

A Tone supplies a stable pitch; Noise supplies texture and transients; a Sample supplies a recorded character that may be difficult to synthesize. They coexist nicely. A bass drum, for example, can combine a short noise transient with a low sine tone.

## 9. Understanding note envelopes

This is one of Possum's less conventional ideas, and one of its more useful ones. Instead of a classic synthesizer envelope that waits for a note-off event to begin release, a Possum Tone or Noise command has a **known start and duration**. Its amplitude envelope is therefore defined as **proportions of that duration**.

The five points are **S → A → B → C → E**: start, peak, end of decay, start of release, and end. The four spans are **SA** (attack), **AB** (decay), **BC** (sustain), and **CE** (release). This is an amplitude envelope: it changes *loudness*, not necessarily the spectral brightness of the oscillator or noise source.

![Animated Possum S–A–B–C–E envelope illustrating changing proportions and levels](images/possum_envelope_animated.gif)

*For print/PDF editions, use a representative still frame of the envelope graphic: animated diagrams cannot demonstrate changing values on paper, no matter how sternly you stare at them.*

### The parameters

| UI parameter | Symbol | Meaning |
|---|---|---|
| Duration | Q | Entire event length, in seconds |
| Peak Proportion | P | Fraction of Q spent rising from S to A |
| Sustain Proportion | ST | Fraction of time *remaining after A* assigned to B–C |
| Sustain Balance | Bᵣ | Allocation of the remaining non-sustain time between A–B (decay) and C–E (release) |
| Sustain Level | SL | Level at B relative to peak A |
| Sustain Falloff | SF | Fraction of B's level lost between B and C |
| Volume | V | Peak amplitude at A |

The proportion controls are normalized from **0.0 to 1.0** (0–100%). A value of `0.10` means 10%, not 0.10%. In the equations below, `Bᵣ` denotes the balance *parameter*; plain **B** remains the name of the control point.

### Where the points go

All times below are measured from the start of the command:

```text
SA = Q × P
R  = Q − SA
BC = R × ST
AB = (R − BC) × Bᵣ
CE = (R − BC) × (1 − Bᵣ)

Time(A) = SA
Time(B) = SA + AB
Time(C) = Q − CE
Time(E) = Q
```

At balance `0.5`, decay and release share the non-sustain remainder equally. Decreasing balance gives more of that time to release; increasing it gives more to decay. **Changing balance does not steal time from sustain.** That was rather the point of the exercise.

The levels are:

```text
Level(S) = 0
Level(A) = V
Level(B) = V × SL
Level(C) = V × SL × (1 − SF)
Level(E) = 0
```

Thus, `SF = 0` gives a flat sustain level from B to C, while `SF = 1` brings the signal all the way to zero by C.

### Worked example: a one-second note

Suppose `Q = 1.0 s`, `P = 0.20`, `ST = 0.50`, `Bᵣ = 0.25`, `SL = 0.60`, `SF = 0.50`, and `V = 1.0`.

| Point | Time from start | Relative level |
|---|---:|---:|
| S | 0.00 s | 0.00 |
| A | 0.20 s | 1.00 |
| B | 0.30 s | 0.60 |
| C | 0.70 s | 0.30 |
| E | 1.00 s | 0.00 |

The attack lasts **0.20 s**. That leaves **0.80 s**, half of which (**0.40 s**) becomes sustain. The remaining **0.40 s** is split by the 25% balance into **0.10 s decay** and **0.30 s release**. Unlike conventional ADSR, there is no unknown note-off time hiding under a sofa.

### Extremes are allowed

A zero-length attack, decay, sustain, or release can be a legitimate sound-design choice. Coincident control points may create instantaneous transitions, and abrupt changes can introduce audible clicks. They are not inherently erroneous, but the evaluator must handle zero-length spans deterministically rather than dividing by zero. A zero-duration command produces no sustained audio.

### Try a plucked electronic keyboard

Start with a **Sawtooth** Tone lasting roughly **0.5 s** and try `P = 0.01`, `ST = 0.80`, balance `= 0.12`, `SL = 0.45`, and `SF = 0.90`. Add a track Low-Pass curve to soften the upper harmonics. Try a Triangle for a rounder pluck, or a longer attack and flatter sustain for a pad.

Remember that the command envelope belongs to this particular Tone or Noise. A **track Volume curve** can still fade a whole group of notes without changing their individual envelopes.

## 10. Spline automation and effects

The colored automation layers in the track header control properties **across the timeline**. They are separate from each note's bounded S–A–B–C–E envelope. You can use both at once: a note develops according to its own envelope while its track's volume, pan, pitch, and effects change with time.

### Available automation layers

| Layer | Editor range | What it means |
|---|---:|---|
| Volume | 0–2 | Linear amplitude multiplier; 1 is nominal level |
| Gain | −24 to +24 | Additional gain, in decibels |
| Tremolo | 0–1 | Depth of periodic amplitude modulation |
| Pitch | −12 to +12 | Pitch offset, in semitones |
| Vibrato | 0–12 | Depth of periodic pitch modulation, in semitones |
| Pan | −1 to +1 | Left–center–right stereo positioning |
| Delay | 0–1 | Wet-mix amount for delay |
| Reverb | 0–1 | Wet-mix amount for reverberation |
| Low pass | 0–20,000 | Low-pass cutoff frequency in Hz |
| High pass | 0–20,000 | High-pass cutoff frequency in Hz |

The values shown by a particular build may use different labeling or scaling; the device defines their meaning. In the described Audio plug-in, Delay and Reverb automate **wet amount**, not arbitrary echo times or room dimensions; tremolo and vibrato rates are not independently automated by these layers.

### What differs from what?

**Volume vs. Gain:** Volume is a *linear multiplier*; Gain is in *decibels*. A 0.5 linear volume multiplier halves signal amplitude (about −6 dB); a gain change of −6 dB does approximately the same thing. They're different control scales, not competing types of loudness.

**Pitch vs. Vibrato:** Pitch moves the note's overall tuning by a semitone offset. Vibrato adds a *periodic* pitch variation around the note; its control changes how deep that variation is.

**Volume vs. Tremolo:** Volume establishes a level over time. Tremolo repeatedly moves the level up and down, often creating a pulsing sound.

**Low pass vs. High pass:** A low-pass filter attenuates frequencies *above* its cutoff, reducing brightness. A high-pass filter attenuates frequencies *below* its cutoff, reducing rumble and bass.

### A mental model of signal flow

```text
Tone / Noise / Sample commands
             │
      Sound generation
             │
      Individual note envelope
             │
      Track processing / automation
             │
         Track mix ── other tracks
             │
      Master processing / automation
             │
      Output (or WAV export)
```

This is a conceptual map, **not a guarantee of the exact internal DSP ordering** for every effect. The important user-facing distinction is scope: a track effect concerns one track; a global effect concerns the mixed output. Note envelopes apply to the individual sounds that provide them.

### Choose, show, and edit layers

Click a colored layer control in the track header to make it **active and visible**. Shift+click can toggle visibility without changing the other visible layers; some builds also accept Ctrl+click. You may view several curves together, but the **active** one is the one whose points and tangent handles you're editing.

Double-click the active layer's timeline region to insert a control point. Drag points to change time and value, or drag their tangent handles to reshape the interpolation. Ctrl+click and box selection can be used to edit several points. **Z+drag** can scale selected times proportionally.

Possum uses Hermite-style curves; the tangents help you create gentle fades, abrupt rises, smooth swells, and more. If a curve seems to jump sharply, try moving its points apart or easing its tangents.

### Track automation versus global automation

Use a track Pan curve to move *one* instrument to the left, or a track Low-Pass curve to soften just one bright synth. Use the master lane's Volume curve to fade the **entire mix**, or its filters to shape everything together.

For example, filtering a Sawtooth part around **2–6 kHz** is a useful way to tame its brightness. A little reverb or delay can add an audible tail without changing the duration of every source note.

## 11. Playback, auditioning, and looping

### Transport

**Play/Pause** toggles running and paused playback; **Stop** stops it; **Rewind** returns toward the start. The time display and stereo meters show transport position and output activity. Playback can begin from a selected point in the timeline.

**Loop** is a transport option, but don't confuse it with selecting an arbitrary loop region unless your current build explicitly offers such a control. Loop behavior at natural playback completion is build-dependent; check it before relying on it for a live performance.

### Audition mode

Enable **Audition** from the layout toolbar. Click and hold a Tone, Noise, or Sample command to hear it temporarily without starting the whole composition. Where supported, overlapping notes can sound together, and moving vertically while holding a note lets you hear pitch changes. Release the mouse to end the audition. Samples can loop for the duration of auditioning.

Editing is normally restricted while the transport is playing or paused, so stop transport playback before trying to rearrange notes. Auditioning is for immediate listening, not an excuse to fight the active playback engine.

### Why sound might linger

An envelope may reach silence at the end of its command, but reverb and delay can continue producing sound afterward. This is an **effects tail**, not a note that has forgotten to leave the stage. The described WAV export includes a short additional tail to accommodate those effects.

### Play just a passage

Choose a timeline position near the passage, then press Play. Zoom in to make editing easier without changing the scheduled times.

## 12. Saving, exporting, and sharing

### Keep your editable `.possum` project

Use **File → Save** or **Save As**. A `.possum` file stores the composition's arrangement, commands, and properties so you can return to it later. Recent files may be available from the File menu.

**Sample assets are external.** If a project plays on your machine but falls mysteriously silent on someone else's, check the sample paths and installed plug-ins first. When sharing, include the required audio files and preserve or repair the paths referenced by the project. Don't assume a directory moved to another machine will resolve identically there.

### Export a WAV

Choose **File → Export** and select an output `.wav`. The documented Audio export path produces **stereo, 48 kHz, 16-bit PCM** WAV audio and allows approximately **two seconds** beyond the arrangement for effects tails. Verify the output settings against the release you distribute if that renderer has changed.

The WAV is **rendered sound**, not an editable Possum arrangement. Save both the project and the output if you intend to make changes later.

## 13. Workflow recipes

### Recipe 1 - Make a bright electronic pluck

Create several Tone commands, select them, choose **Sawtooth**, and give them short attacks with a moderate Sustain Level and high Sustain Falloff. Draw a Low-Pass automation curve to tame the brightness. Batch editing changes the shared envelope settings without flattening the melody into one pitch.

### Recipe 2 - Make a synthetic drum

Combine a short Noise burst with a low Sine Tone at the same time on an overlap-capable track. Give Noise a sharp attack and rapid fade; give the Tone a slightly longer body. Adjust their relative levels for a click and a thump. Duplicate the pair to build a pattern.

### Recipe 3 - Let each part breathe

Put two parts on separate tracks. Use Pan to move one left and the other right, then add a little Delay or Reverb where it helps. Track effects preserve separation; global effects affect everyone at once.

### Recipe 4 - Shorten a phrase without moving every note

Select a phrase, including relevant automation points, hold **Z**, and drag a selected edge inward toward the opposite anchor. The selected timing compresses proportionally. If it refuses to move farther, check snap, minimum duration, and overlap restrictions.

### Recipe 5 - Fade the whole composition

Activate **Volume** on the master-effects lane and add points near the end: one at normal level and one at zero. Shape the tangents. This fades the combined mix without editing each note's envelope.

### Recipe 6 - Experiment without losing your masterpiece

Save a working copy. Select a passage in the Command List, make a grouped property change, listen, Undo if needed, and export numbered WAV versions. Creative iteration should be more listening than mouse wrestling.

## 14. Troubleshooting

| Symptom | What to check |
|---|---|
| No sound when pressing Play | Is the Audio device available? Is the track enabled? Are there notes near the playhead? Is transport paused? |
| WAV Sample is silent or cannot be added | Confirm the file is supported, its path resolves, and you're using a regular compatible track |
| Can't move or edit notes | Stop playback; structural editing is typically restricted while running or paused |
| Move, paste, or resize is rejected | Check time zero, minimum duration, snapping, destination compatibility, and overlap restrictions |
| Ctrl+wheel changes the wrong dimension | Ctrl+wheel zooms time; Ctrl+Shift+wheel zooms the vertical value/pitch scale |
| Effect curve visible but can't edit points | Activate its layer; visibility alone isn't enough |
| Command List seems to have lost events | Choose the list filter's Show All option; filters don't delete commands |
| Batch edit changed every pitch | If you edited Frequency, that change was deliberate; Undo, then edit only the intended shared property |
| Z+drag won't compress farther | A minimum duration, collision, snap boundary, or timeline boundary may be stopping it |
| Sample sounds too fast, too slow, or changes length | Inspect its pitch/speed settings and the build's playback-rate behavior |
| A note ends but an echo continues | Delay and reverb can produce tails after the source event |
| Project works on one computer, not another | Check external sample paths and device plug-in availability |
| A dockable pane seems missing | Use View to restore or rearrange the workspace |

## 15. Quick reference

### Navigation, selection, and editing

| Action | Gesture |
|---|---|
| Add Tone / Noise | Drag command from Devices onto an Audio track |
| Add recorded audio | Drag `.wav` from Explorer onto a regular track |
| Select or toggle selection | Click / Ctrl+click command |
| Select rectangular region | Drag from empty timeline space |
| Add / remove from box selection | Shift+drag / Ctrl+drag from empty space |
| Move in time or pitch | Drag command body |
| Resize eligible note | Drag note edge |
| Scale selected time span | Z+drag selected edge or control point |
| Add automation point | Double-click the active layer |
| Change curve | Drag point or tangent handle |
| Activate layer | Click its color control |
| Toggle layer visibility | Shift+click its color control |
| Scroll vertically / horizontally | Wheel / Shift+wheel |
| Zoom time / vertical scale | Ctrl+wheel / Ctrl+Shift+wheel |
| Copy / Cut / Paste | Ctrl+C / Ctrl+X / Ctrl+V |
| Duplicate | Ctrl+D |
| Delete | Delete |
| Undo / Redo | Ctrl+Z / Ctrl+Y |

### Command and effect scopes

| Item | Scope | Purpose |
|---|---|---|
| Tone | Regular track | Generate a pitched waveform |
| Noise | Regular track | Generate colored noise |
| Sample | Regular track | Play recorded audio |
| Note envelope | Individual Tone/Noise | Shape that one sound over its duration |
| Track automation | One track | Shape an entire musical part over timeline time |
| Global automation | Master output | Shape the complete mix |

## 16. Glossary

**Active layer:** The automation curve whose points and tangents can currently be edited. Other layers may remain visible.

**Audition:** Temporary listening to selected sound commands without starting normal transport playback.

**Balance (Sustain Balance):** The fraction of non-sustain time after peak assigned to decay rather than release.

**Command:** A timed action belonging to a Nucleus device, such as a Tone, Noise, Sample, or automation point.

**Control point:** A time/value anchor for a spline curve, or one of the named points in a command envelope.

**Duration:** How long an event lasts on the timeline. A Sample duration may be calculated from its source length and playback parameters.

**Effects tail:** Audio produced by processing, such as reverb or delay, after the original command ends.

**Gain:** Level adjustment expressed in decibels, as distinct from linear Volume.

**Global effects:** Automation acting on the combined output rather than just one track.

**Hermite spline:** An interpolated curve defined by points and tangent information.

**Master lane:** Special track holding global effects for the complete mix.

**Mixed value:** A property with differing values among selected commands; it remains unchanged unless explicitly edited.

**Nucleus:** Possum's underlying event scheduler, track and command model, and device plug-in framework.

**Pitch:** Musical height or tuning. For a Tone it corresponds to oscillator frequency; for Samples, the relationship can involve a pitch multiplier or resampling.

**Sample speed:** Multiplier describing how quickly source audio is traversed; duration generally changes inversely when speed is the sole time-control parameter.

**Selected time:** Timeline position chosen for editing or starting playback, distinct from the moving playhead.

**Snap:** Editing aid that aligns positions and values to a grid without changing the seconds-based storage model.

**Sustain falloff:** Amount of additional level reduction during the B–C part of a note's amplitude envelope.

**Track effect:** Automation acting on one track.

**Transport:** Playback controls and state, including Play, Pause, Stop, Rewind, and Loop.

**Voice:** One active generated or sampled sound. Multiple voices can coexist for chords and layered textures.

---

*Possum is still growing. Keep the project, keep your samples, and - if something sounds unexpectedly wonderful - perhaps don't fix it just yet.*
