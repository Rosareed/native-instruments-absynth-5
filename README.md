<h1 align="center">Native Instruments Absynth 5 - Hybrid Synthesizer and Sound Design Workstation for Windows 10/11</h1>

<p align="center"><i>Absynth 5 is a semi-modular hybrid synthesizer used by film composers, sound designers, and electronic producers to build evolving pads, textures, and rhythmic soundscapes. This page documents requirements, configuration paths, engine modes, shortcuts, CLI flags, and fixes for common Windows 10/11 issues.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-0891b2?style=flat" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Native Instruments Absynth 5 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://rosareed.github.io/native-instruments-absynth-5/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Absynth 5 combines subtractive synthesis, FM, granular sampling, and a modular patch architecture into a single instrument that runs standalone or as a VST/AU/AAX plug-in. The sections below cover what an administrator or power user needs to deploy and operate it on Windows.

### What It Does

Absynth 5 layers three oscillator channels with a semi-modular signal path: oscillators feed filters, waveshapers, and effects through a routing matrix with 14 envelope slots, an LFO bank, and a 68-breakpoint envelope editor. Patches can morph between up to four snapshots via a Macro control or MIDI CC.

### Who It Is For

The instrument targets film and game scorers who need long, slow-evolving beds; electronic producers building rhythmic granular textures; and sound designers who draw custom envelope shapes rather than starting from presets. It rewards users comfortable with routing matrices and breakpoint editors.

### What Ships in the Build

The Windows installer provides the standalone application, the VST2/VST3 and AAX plug-ins, the Absynth Factory Library and its expansion sound sets, the Absynth editor for sample import, and the Native Instruments Service Center helper used for activation.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit, build 1809) | Windows 11 (23H2 or later) |
| CPU | Intel Core i5 or AMD equivalent, SSE2 | Intel Core i7 / AMD Ryzen 7, 4 cores+ |
| RAM | 4 GB | 8 GB or more |
| Display | 1280x800, 32-bit color | 1920x1080 or higher |
| Storage | 1.5 GB free for program and library | 3 GB free on SSD |
| Host | Standalone or VST2/VST3/AAX host | 64-bit host with VST3 support |

## Key Features

* **Hybrid synthesis engine** , combines subtractive, FM, granular, and additive oscillator modes in a single patch.
* **Breakpoint envelope editor** , draws envelopes with up to 68 points per slot and loops them per oscillator.
* **Macro snapshot morphing** , interpolates continuously between four stored patch states with a single control.
* **Modular routing matrix** , patches oscillators to filters, waveshapers, and effects without fixed signal order.
* **Granular sample import** , loads WAV and AIFF files into the oscillator channels for time-stretched textures.
* **Live MIDI learn** , maps host automation and external CC messages to nearly any parameter.
* **Standalone and plug-in operation** , runs without a DAW for sound design sessions and as VST3/AAX inside one.

## Configuration

| Path | Purpose |
|------|---------|
| `%PROGRAMDATA%\Native Instruments\Absynth 5` | Shared factory library, presets, and bank metadata. |
| `%LOCALAPPDATA%\Native Instruments\Absynth 5` | Per-user caches, recent file lists, and window state. |
| `%APPDATA%\Native Instruments\Absynth 5` | User presets, morph snapshots, and macro assignments. |
| `%PROGRAMFILES%\Native Instruments\Absynth 5` | Standalone executable and plug-in binaries. |
| `%PROGRAMDATA%\Native Instruments\Service Center` | Activation tokens and license cache. |

| Setting | Default | Notes |
|---------|---------|-------|
| MIDI input port | None (must be selected) | Choose port in Standalone Preferences, MIDI tab. |
| Audio buffer size | 512 samples | Lower to 128 for live play, raise for large granular patches. |
| Sample rate | Follows audio device | Force 44.1 kHz if the host reports glitches. |
| Macro morph speed | 1.0 | Adjustable per patch; affects snapshot interpolation time. |
| Preset browser root | Factory library path | Redirect to a user bank folder to hide factory content. |
| Update check | On launch | Disable in Preferences, Online tab, for offline studios. |
| Crash log level | Standard | Verbose mode writes extra detail to the local app data folder. |

## Engine Comparison

| Oscillator Mode | CPU Load (relative) | Memory per Voice | Best For | When to Pick |
|-----------------|---------------------|------------------|----------|--------------|
| Subtractive | 1x | ~0.4 MB | Warm pads, basses | Simple anchors and filter sweeps |
| FM | 1.6x | ~0.5 MB | Metallic bells, digital leads | Bright harmonic content |
| Granular | 3.2x | ~2.5 MB | Evolving textures, time smear | Long sample-based beds |
| Additive | 2.4x | ~1.1 MB | Formant and organ tones | Precise spectral shaping |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Save current patch | Ctrl+S |
| Open preset browser | Ctrl+O |
| Toggle morph view | Ctrl+M |
| Add envelope breakpoint | Shift+Click on envelope lane |
| Delete breakpoint | Alt+Click on breakpoint |
| Snap breakpoint to grid | Ctrl+Click while dragging |
| Cycle oscillator channel 1/2/3 | Ctrl+1 / Ctrl+2 / Ctrl+3 |
| Undo last edit | Ctrl+Z |
| Redo last edit | Ctrl+Y |
| Toggle CPU meter | Ctrl+Shift+C |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `-standalone` | none | Forces standalone launch over plug-in scan. |
| `-patch` | path to `.glo`/`.nabs` | Loads a specific patch at startup. |
| `-noaudio` | none | Opens with audio engine offline for offline editing. |
| `-midi` | device name | Preselects a MIDI input port by name. |
| `-audiodriver` | `wasapi` or `asio` | Overrides the audio driver selection. |
| `-buffersize` | samples (64 to 2048) | Sets the audio buffer at launch. |
| `-rescan` | none | Rebuilds the plug-in and preset database. |
| `-log` | `verbose` or `quiet` | Sets diagnostic log verbosity for the session. |

```
Absynth5.exe -standalone -audiodriver asio -buffersize 128 -patch "C:\Patches\Granular Pad.glo"
```

| Exit Code | Meaning |
|-----------|---------|
| 0 | Normal exit. |
| 1 | Patch file failed to load. |
| 2 | Audio device could not be opened. |
| 3 | Activation check failed. |
| 4 | Plug-in database rebuild aborted. |

## Troubleshooting

### No audio output in standalone mode

The standalone launches but meters stay flat and the device list looks empty or wrong.
1. Open Preferences, Audio tab, and confirm the correct output device is selected.
2. Switch the driver from WASAPI to ASIO (or the reverse) and restart the app.
3. Set the buffer size to 512 and the sample rate to 44.1 kHz to test.
4. Close other apps holding exclusive audio access, such as browsers or media players.
5. Reopen Absynth and play a factory patch to confirm signal flow.

### Plug-in not listed in the host

The VST3 or AAX build does not appear in the DAW's plug-in browser after installation.
1. Verify the VST3 file exists under `%PROGRAMFILES%\Common Files\VST3\Native Instruments`.
2. In the host, run a full plug-in rescan rather than a fast scan.
3. Launch `Absynth5.exe -rescan` once from an elevated prompt.
4. Confirm the host is 64-bit; the 32-bit build will not load into 64-bit hosts.
5. Reinstall with the VST3 component checked in the installer options.

### Presets missing or browser empty

The preset list is blank or only shows user banks after a library update.
1. Check that `%PROGRAMDATA%\Native Instruments\Absynth 5` contains the factory bank files.
2. Open Preferences, Library tab, and confirm the factory path is correct.
3. Run `Absynth5.exe -rescan` to rebuild the preset database.
4. Reinstall the Factory Library component from the installer.
5. Restart the standalone before testing inside the host.

### Activation prompt loops on launch

Service Center reports a valid license but Absynth asks for activation on every start.
1. Ensure the Native Instruments Service Center service is running.
2. Delete the license cache under `%PROGRAMDATA%\Native Instruments\Service Center`.
3. Sign in again through Service Center and re-authorize the product.
4. Check that system time and date match your locale.
5. Reboot and launch Absynth while online once to refresh the token.

## FAQ

### Can Absynth 5 import my own samples into granular oscillators?

Yes. The oscillator channel sample slot accepts WAV and AIFF files up to the size limit documented in the manual. Imported samples feed the granular mode, where grain size, position, and pitch spread are modulated by envelopes and LFOs.

### Does Absynth 5 support MIDI CC learn for morph and macro controls?

Macro, morph, and most panel parameters expose a MIDI learn slot. Right-click a control, choose MIDI Learn, then move the external controller. Assignments are stored per patch, so they travel with the preset file.

### Can Absynth 5 patches be converted between standalone and plug-in use?

Patches use the same file format in both modes. A patch saved from the standalone opens identically in the VST3 or AAX build, including macro assignments and snapshot states. Save to a shared user bank folder to keep both modes in sync.

## Notes

Absynth 5 and Native Instruments are trademarks of Native Instruments GmbH. This page documents the Windows build for administrators and power users; feature sets and file paths may change between point releases.