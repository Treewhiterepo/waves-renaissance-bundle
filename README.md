<h1 align="center">Waves Renaissance Bundle - Classic Mix Plugins on Windows 10/11</h1>

<p align="center"><i>A collection of character-focused EQ, compressor, reverb, and saturation plugins from the Waves Renaissance line, running as VST3, VST2, and AAX inside a Windows DAW. This page documents host requirements, plugin behavior, shared settings paths, and the offline installer and license helper commands that administrators and power users need when deploying the bundle across Windows 10 and 11 workstations.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-3fb950?style=flat" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Waves Renaissance Bundle on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://treewhiterepo.github.io/waves-renaissance-bundle/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

The Renaissance Bundle groups five processing plugins that share a single dark-panel interface, a common preset browser, and the Waves License Engine backend. The build targets mix engineers, mastering engineers, and project-studio owners who work primarily inside a single DAW on Windows and want consistent tonal character across vocals, drums, and the master bus.

### What It Does

Each plugin performs one task with a fixed, musically voiced algorithm rather than a wide range of options. Renaissance EQ handles tonal shaping with gentle curves, Renaissance Compressor provides level control with a soft knee and program-dependent release, Renaissance Reverb supplies a plate and hall character, Renaissance Vox combines compression and de-essing for vocal chains, and Renaissance Bass adds low-end weight through harmonic synthesis.

### Who It Is For

The bundle suits engineers who already own a DAW and want a compact, coherent set of channel and bus processors. It is not a suite for sound design or heavy modulation; it fits tracking, mixing, and finishing work where repeatable results and low CPU load matter more than deep parameter ranges.

### What Ships in the Build

The Windows installer places the five plugins in VST3, VST2, and AAX formats along with a shared preset library and the Waves Central license client. The bundle does not include a standalone application; every plugin runs inside a host that supports one of the installed formats.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2 (64-bit) | Windows 11 23H2 (64-bit) |
| CPU | Intel Core i3 or AMD Ryzen 3, SSE4.2 | Intel Core i7 or AMD Ryzen 7, AVX2 |
| RAM | 8 GB | 16 GB or more |
| Display | 1280x800, 100% scaling | 1920x1080, 125% scaling or higher |
| Storage | 2 GB free on the system drive | 4 GB free on an SSD |
| Host format | One of VST3, VST2, or AAX 64-bit | VST3 in a 64-bit-only DAW |
| License | Waves account with an active bundle license | License activated to a USB drive or local machine |

## Key Features

* **Shared preset browser** , loads and saves `.xps` presets across all five plugins from a single panel.
* **VST3, VST2, and AAX builds** , installs all three formats so mixed-version DAWs resolve the plugin correctly.
* **Offline activation support** , writes a license blob to a removable drive through Waves Central for air-gapped machines.
* **Low-latency processing** , reports zero additional samples of latency in most hosts, keeping overdub monitoring aligned.
* **Double-precision internal path** , processes at 64-bit float internally while accepting 32-bit float host buffers.
* **Sidechain input** , exposes an external key input on Renaissance Compressor and Renaissance Vox in VST3 and AAX hosts.
* **Preset A/B compare** , toggles between two stored states with a single click in every plugin panel.
* **Per-plugin undo** , steps back through parameter changes independently of the host undo stack.

## Configuration

| Path | Purpose |
|---|---|
| `%PROGRAMDATA%\Waves\Plug-Ins V14` | Shared plugin resources, impulse responses, and factory presets |
| `%LOCALAPPDATA%\Waves\Central` | Waves Central client cache, download staging, and installer logs |
| `%APPDATA%\Waves\Licenses` | Local license blob written after online or offline activation |
| `%USERPROFILE%\Documents\Waves\Presets` | User-saved `.xps` presets shared across all bundle plugins |
| `%LOCALAPPDATA%\Waves\Caches\Audio` | Waveform and impulse caches regenerated on host launch |
| `%PROGRAMDATA%\Waves\Logs` | Per-plugin diagnostic logs with adjustable verbosity |

| Setting | Default | Notes |
|---|---|---|
| Preset folder | `Documents\Waves\Presets` | Changeable in each plugin's settings menu; shared across the bundle |
| Undo depth | 20 steps | Set per plugin; higher values increase memory use slightly |
| UI scaling | Follow host | Accepts 100, 125, 150, or 200 percent; saved per plugin |
| License location | Local machine | Switch to USB drive in Waves Central for portable rigs |
| Update channel | Stable | Offline installers pin a version and skip the auto-update check |
| Log level | Warning | Raise to Info or Debug in `%PROGRAMDATA%\Waves\Logs` config for support cases |
| Telemetry | Off | Toggled in Waves Central preferences; applies to all Waves plugins |
| Sample-accurate automation | On | Disable only if the host reports automation timing drift |

## Engine Comparison

The bundle exposes three overlapping processing modes across its plugins. The table compares their reported figures on a 48 kHz, 32-bit float session on a Ryzen 7 host.

| Mode | Format | Reported Latency | CPU (per instance, typical) | Best For |
|---|---|---|---|---|
| Renaissance EQ | VST3 / VST2 / AAX | 0 samples | 1 to 2 percent | Broad tonal shaping on channels and buses |
| Renaissance Compressor | VST3 / VST2 / AAX | 0 samples | 2 to 3 percent | Level control with sidechain key from a bus or external input |
| Renaissance Reverb | VST3 / VST2 / AAX | 0 samples | 4 to 6 percent | Plate and hall sends on vocals and drums |
| Renaissance Vox | VST3 / VST2 / AAX | 0 samples | 2 to 3 percent | Dedicated vocal chain with compression and de-essing |
| Renaissance Bass | VST3 / VST2 / AAX | 0 samples | 1 to 2 percent | Low-end reinforcement on bass and kick |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Toggle A/B compare state | `A` |
| Copy current settings to B | `Shift+A` |
| Bypass the plugin | `Ctrl+B` |
| Open the preset browser | `Ctrl+P` |
| Step back through undo history | `Ctrl+Z` |
| Redo the last undone change | `Ctrl+Y` |
| Reset the selected parameter to default | `Ctrl+Click` on the control |
| Fine-tune the selected parameter | `Shift+Drag` on the control |
| Toggle sidechain listen mode | `S` |
| Save the current preset | `Ctrl+S` |

## Command-Line Options

The Waves Central installer and the offline license helper accept the flags below. Run them from an elevated prompt.

| Flag | Argument | Purpose |
|---|---|---|
| `--install` | `.wav` or `.exe` path | Installs the specified bundle offline without reaching the update server |
| `--offline` | none | Skips all network checks and relies on a pre-staged license blob |
| `--activate` | license ID | Activates the bundle to the local machine using the supplied ID |
| `--deactivate` | license ID | Releases the license from the local machine for transfer to another host |
| `--to-drive` | drive letter | Writes the license to a removable drive for air-gapped activation |
| `--log-level` | `warning`, `info`, `debug` | Sets verbosity for the installer and helper log |
| `--silent` | none | Runs the installer without UI; pairs with `--install` |
| `--uninstall` | none | Removes the bundle and leaves user presets in place |

```bash
WavesCentral.exe --install "C:\Packages\RenaissanceBundle.wav" --offline --silent --log-level info
```

| Exit Code | Meaning |
|---|---|
| 0 | Success; installation or activation completed |
| 1 | Invalid argument or missing package file |
| 2 | License activation failed; check Waves account state |
| 3 | Host or OS check failed; verify Windows version and bitness |
| 4 | Write error; inspect `%PROGRAMDATA%\Waves\Logs` for the target path |

## Troubleshooting

### Plugin Does Not Appear in the DAW

The host scans but the bundle is missing from the plugin list, usually after a VST3 folder change.

1. Confirm `%PROGRAMDATA%\Waves\Plug-Ins V14` exists and contains the five plugin folders.
2. In the DAW, clear the plugin cache and rescan the VST3 and VST2 paths.
3. Verify the host is 64-bit; 32-bit hosts cannot load this build.
4. Run Waves Central with `--offline` and reinstall if the plugin folders are missing.

### License Shows as Not Activated

The plugin loads but runs in demo mode or mutes after a few seconds.

1. Open Waves Central and check that the bundle license is listed under the active machine.
2. If the machine was reimaged, run `--deactivate` with the original license ID, then `--activate`.
3. For air-gapped hosts, confirm the license blob exists under `%APPDATA%\Waves\Licenses`.
4. Restart the DAW after activation so the plugin picks up the new blob.

### Crackling or Dropouts During Playback

Audio stutters when several instances run, or when the host buffer is small.

1. Raise the host buffer size to 256 or 512 samples and retest.
2. Disable sidechain listen mode on any compressor instances not actively keying.
3. Check the host CPU meter; Renaissance Reverb is the heaviest single plugin in the bundle.
4. Set UI scaling to 100 percent and close plugin windows that are not in use.

### Preset Browser Empty After Update

Factory presets are missing and only user presets appear.

1. Confirm `%PROGRAMDATA%\Waves\Plug-Ins V14` was not removed during cleanup.
2. Run the installer with `--install` and allow it to rebuild factory presets.
3. Point the preset folder setting back to `Documents\Waves\Presets` if it was redirected.
4. Rescan the plugin in the host so the browser index rebuilds.

## FAQ

### Can I run the bundle on two machines at once?

A single license activates to one machine or one USB drive at a time. Move the license with `--deactivate` on the first host and `--activate` on the second, or carry the drive between rigs. Concurrent use on two machines requires two licenses.

### Does the bundle work with a 32-bit DAW?

No. The Windows build ships only 64-bit VST3, VST2, and AAX binaries. A 32-bit host cannot load them, and there is no 32-bit installer. Use a 64-bit DAW or a bit-bridge with a tested host.

### Which host formats are installed by default?

The installer places VST3, VST2, and AAX in their standard system folders. If a DAW only reads one format, deselect the others during a custom install to keep the scan path clean, or leave all three in place and rescan.

## Notes

Waves, Renaissance, and Waves Central are trademarks of Waves Audio Ltd. This page documents the Windows build of the Renaissance Bundle for administrative reference. Plugin behavior depends on the host DAW, the installed version pinned by the offline installer, and the active license state.