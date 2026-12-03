# SyncClips

Tempo-synced MIDI clip launcher and phrase player for REAPER (JSFX), with its companion audio sampler **SyncSampler**.

| Plugin | What it does |
|---|---|
| `SyncClips.jsfx` | Load .mid files into 16 slots; launch them from MIDI keys or transpose one clip from the keyboard, in sync with the host. MIDI out: put it before a synth. |
| `SyncSampler.jsfx` | Ableton Simpler-style sampler: tempo-synced audio, slicing, loops, trigger modes. |

Install either one by copying the .jsfx file into REAPER's `Effects` folder (Options → Show REAPER resource path), then add **JS: SyncClips** or **JS: SyncSampler** to a track.

## SyncClips (0.1 beta)

- **Clips:** drop .mid files onto the slots (several files fill consecutive slots). Click a slot to select it and start/stop it; right-click to clear it. Clips are saved with the project.
- **Modes:** Launch (one key per slot from First note, or round-robin / random) or Transpose (the selected clip follows the held key; hold several for chords).
- **Sync:** host tempo, loop, quantized launch (1/16 to 1 bar), Free or Locked transport, speed 1/4x to 4x, length override.
- **Activation:** Trigger / Gate / Toggle, Exclusive, choke groups across instances.
- **Notes:** transpose, velocity scale, clip/key velocity blend, gate length, swing (1/8 or 1/16), output channel.

Known limits: the tempo map inside a .mid file is ignored (clips play in beats); up to 4096 notes and about 64 KB per file.

---

# SyncSampler

A tempo-synced sampler and slicer for REAPER, written as a JSFX. It follows the sampling workflow of Ableton Live's Simpler: load a sample, sync it to the project tempo, then play it from MIDI as a chromatic instrument, a one-shot, or a set of slices.

Current version: **0.2 beta**

## Install

1. Copy `SyncSampler.jsfx` into REAPER's `Effects` folder (Options → Show REAPER resource path).
2. In the FX browser, rescan if needed and add **JS: SyncSampler** to a track.
3. Drop a WAV file onto the waveform area and play MIDI notes.

To use it in other DAWs, load it through a JSFX host plugin such as [ysfx](https://github.com/JoepVanlier/ysfx).

## Features

**Modes**
- **Classic**: plays chromatically around the Root note and can loop.
- **One-Shot**: plays the region at a fixed pitch.
- **Slice**: cuts the region into slices, and notes or rules choose which slice plays.

**Tempo sync** (based on Sample BPM, which is guessed on load)
- **Re-Pitch**: speed and pitch follow the project tempo, like varispeed tape.
- **Beats**: restarts the sample at each transient (or 1/16, 1/8 or 1/4 grid step), so the note's pitch stays independent of tempo.

**Transport**
- **Free**: every note starts from the start point.
- **Locked**: a note starts where the sample would be if it had been looping in time since the project start. It re-aligns after seeks and loop jumps.

**Activation**
- Trigger / Gate / Toggle trigger modes
- Quantized start (1/16 to 1 bar), which also quantizes Toggle stops
- Poly, Mono, or Legato with glide
- Choke groups shared between all SyncSampler instances
- Slice selection by note, velocity, round-robin or random

**Slicing**: by transients (with a sensitivity control), beat grid, equal divisions, or manual.

**Region and loop**: start and end points, forward or ping-pong loops with a crossfade, and reverse.

**Amp and pitch**: ADSR, velocity sensitivity, volume, pan, transpose, detune, glide.

## Interface

- **Waveform**: drag the **S** / **E** flags to set the region and the **L** flags to set the loop points. In Slice mode, drag a slice line to move it, Shift+click to add one, and right-click to remove one.
- **Knobs**: drag up or down (Shift = fine), double-click to reset, or use the mouse wheel.
- **Menus**: click to open.

Every control is also a hidden JSFX slider, so all of them can be automated.

## Known limits

- WAV is the reliable format; other formats depend on what REAPER's JSFX file reader accepts.
- Sample length is capped at about 5.8 minutes of stereo at 48 kHz.
- Beats mode works like Ableton's Beats mode, not Complex, so pads and other tonal material sound choppy when slowed down.
- The loop crossfade needs some audio before the loop start.
- Position lock lines the sample's start up with bar 1. Bar quantize assumes the time signature never changes.
- Legato has no note memory: releasing the newest key releases the voice, even if an earlier key is still held.

## License

GPL-3.0. See `LICENSE`.
