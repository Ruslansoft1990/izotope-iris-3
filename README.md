<h1 align="center">Izotope Iris 3 - Spectral Sampling Synthesizer for Windows 10/11</h1>

<p align="center"><i>Izotope Iris 3 is a spectral sampling synthesizer that lets you layer, filter and reshape recorded sounds inside a visual spectrogram. It is built for sound designers, composers and film scorers who need to turn ordinary audio into textures that cannot be produced with a conventional sampler.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-23a5d5?style=flat" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Izotope Iris 3 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://ruslansoft1990.github.io/izotope-iris-3/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Izotope Iris 3

Izotope Iris 3 is a software synthesizer plugin made by iZotope. Unlike a sample player that simply pitches and triggers a recording, it analyses audio in the frequency domain and lets you paint selections directly onto a picture of the sound, so a single note can keep some frequencies and discard the rest. The same engine that draws those selections also drives sample layering, filtering and modulation, which puts it closer to a spectral instrument than to a traditional sampler.

The plugin was designed for people working with recorded material on Windows, whether that is a field recording, a vocal take, a film stem or a synth pad. It runs inside a digital audio workstation as a VST, VST3 or AAX plugin and sits in the same channel strip as your other instruments and effects, so it can be played with a MIDI keyboard, automated from the host and rendered straight into a mix or a score cue.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Intel or AMD dual-core | Quad-core or faster |
| RAM | 4 GB | 8 GB or more |
| GPU or network | No GPU requirement, one-time online authorization | Dedicated GPU not needed, stable connection for product activation |
| Storage | 500 MB for plugin and content | 2 GB free on an SSD for sample libraries |
| Product specific | 64-bit VST, VST3 or AAX host (DAW) | Host with full MIDI and automation support |

## What It Does

* Loads WAV, AIFF and other common audio files as source layers inside a patch.
* Displays each layer as a spectrogram so you can see frequency content over time.
* Draws selection shapes over that spectrogram to keep or remove specific frequencies.
* Applies spectral filtering that follows the drawn shape rather than a fixed cutoff curve.
* Combines up to four layers into a single playable instrument with independent tuning and level.
* Routes envelopes, LFOs and MIDI controllers to filter position, layer mix and other destinations.
* Maps modulation sources across the keyboard so different notes respond differently.

## Why It's Useful

Most samplers treat a recording as a fixed object: you can change its pitch, its speed and its volume, but the internal character of the sound stays the same. Iris 3 lets you reach inside that recording and pull out a narrow band of frequencies, which is how you turn a drum loop into a metallic pad or strip the room out of a vocal take without a stem separation tool. That kind of edit is slow or impossible in a conventional audio editor, and here it is a drag of the mouse.

For film and game work, the plugin helps when a director asks for a sound that sits between two existing recordings. You can load both, isolate the part of each that carries the character you want, and layer them into one instrument that follows a single MIDI part, which keeps the cue editable instead of bouncing everything to audio early. It also makes it practical to build a reusable palette of textures from your own library rather than relying on factory presets that everyone else already has.

The visual feedback matters too. Because you see the sound before you hear the result of a selection, it is easier to predict what a change will do, and easier to explain a decision to a collaborator. That shortens the loop between an idea and a playable patch, which is the difference between trying an experiment and skipping it.

## Getting Started

1. Run the installer and complete the iZotope authorization when prompted, then rescan plugins in your DAW.
2. Insert Iris 3 on a MIDI or instrument track and open its interface from the plugin slot.
3. Load a sample by dragging an audio file onto one of the four layer slots or using the browser inside the plugin.
4. Switch to the spectral view, choose a selection tool and draw a shape over the region you want to keep.
5. Play a few notes on your MIDI keyboard and adjust the layer level or filter amount until the result matches what you heard in your head.
6. Save the patch from the plugin menu so the selection and modulation setup can be recalled in the next session.

## Common Tasks

**Turn a field recording into a playable pad.** Load the recording into layer one, open the spectral display and draw a soft band around the tonal part of the sound. Set the layer to loop and play sustained notes to hear the result.

**Build a layered instrument from two sources.** Assign one sample to layer one and another to layer two, then use the layer mixer to balance them. Draw separate selections on each layer so the two textures occupy different frequency ranges.

**Add movement with an LFO.** Open the modulation section, assign an LFO to the spectral filter position and set a slow rate. The tonal center of the patch will drift as the LFO runs.

**Isolate a single note from a chord.** Load the chord recording, zoom into the spectrogram and draw a narrow selection around the fundamental and harmonics of the note you want. Mute the other layers and play the patch to check the isolation.

## FAQ

### Can Iris 3 load my own samples or only the included content?
It loads your own audio files as well as the bundled library, so you can drag in recordings from your projects and use them as layers in a new patch.

### Does Iris 3 work as a standalone application or only as a plugin?
It runs as a plugin inside a DAW that supports VST, VST3 or AAX on Windows, and patches are saved with the host project or exported from the plugin itself.

### How many layers can a single Iris 3 patch contain?
A patch holds up to four independent sample layers, each with its own spectral selection, tuning and level controls.

### Can I automate spectral selections from my DAW?
Yes, the main filter and mix parameters are exposed to the host, so you can record automation for them alongside your other instrument tracks.

## Notes

Izotope Iris 3 is a commercial product of iZotope, Inc. Windows, VST, VST3 and AAX are trademarks of their respective owners. Feature availability and system requirements may change between releases, so check the vendor documentation for the version you install.