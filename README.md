# Meatbeat

A local desktop pacer for Windows and Linux — a metronome that runs a *routine*
instead of a fixed tempo. 18+.

Meatbeat plays a sample-accurate click (20–300 BPM) and walks it through tempo
segments — hold, ramp, pulse, pause, or a seeded random drift — while surfacing
timed prompts and drawing a weighted outcome at the end. Build your own routines
in the editor, save them as `.mbr` files, and share a run exactly by its seed.

## What it does

- **Sample-accurate beat.** One audio stream; every click is written at its
  exact sample position in the callback, so the tempo never drifts against the
  wall clock. The on-screen meter reads the same sample clock.
- **Routines.** A routine is a list of tempo segments plus a pool of commands
  (fired on a cadence, with weights and cooldowns) and a pool of outcomes drawn
  at the end. Everything is seeded, so the same seed replays the same run.
- **At the edge.** Hit the edge key (<kbd>Space</kbd>) when you're close and the
  pace adapts: a brief silent hold, then the tempo resumes backed off and climbs
  back to the programmed speed. How far it eases, how long it holds and how fast
  it recovers are set per routine. It layers on top of the seed, so a run with no
  presses still replays exactly; a steered run is logged as such.
- **Spoken prompts.** Commands and the outcome can be read aloud by a Windows
  voice — pick the voice, or turn speech off.
- **Panic key.** <kbd>Esc</kbd> while focused, or <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>P</kbd>
  from anywhere, instantly cuts the sound and the speech.
- **Hard time cap.** A safety ceiling that force-ends any run, however long the
  routine is.
- **Session history.** Every finished run is logged — when, which routine, how
  long, the seed, the drawn outcome and any edge presses — in a History tab you
  can replay from: pick a past run and it re-runs that routine on exactly its
  seed. A run you steered at the edge replays close, not beat-for-beat, and is
  flagged so you know why.
- **Routine packs.** Bundle several `.mbr` routines into one `.mbp` pack to share
  a themed set as a unit; importing a pack extracts the routines back out.
- **From a music file.** Point Meatbeat at a track and it reads the tempo and
  beat grid offline and folds them into an editable routine — a steady beat
  becomes one segment, a build becomes a ramp — that you then refine and save
  like any other. Choose how closely it follows the track. The analysis engine
  is an optional extra; without it the rest of the app is unaffected.
- **Device output.** Drive a vibrator or stroking toy off the beat through
  [Intiface Central](https://intiface.com/central/): a kick on every beat, a
  level that follows the tempo, or a full stroke every two beats. It reads the
  same sample clock the meter does, with a lead control to offset Bluetooth lag,
  and cuts out the instant you pause, stop or hit panic. Also an optional extra;
  nothing leaves your machine — the connection is to a local Intiface you run.

Nothing you make leaves your machine — routines, settings and your run history
all stay in local, encrypted app data. Opt-in usage stats (off by default) count
only which features get used — never your routines, commands or outcomes.

## Running from source

Windows:

```
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
.venv\Scripts\python main.py
```

Linux:

```
python -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python main.py
```

Needs Python 3.11+ and a working audio output. On Linux, `sounddevice` needs
PortAudio present (`libportaudio.so.2` — e.g. `portaudio` on Fedora/RHEL,
`libportaudio2` on Debian/Ubuntu); spoken prompts use the system voices through
speech-dispatcher when it's installed, and without it the app simply runs with
speech unavailable. The system panic hotkey (<kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>P</kbd>)
is global on Windows and on X11; under a pure Wayland session there is no
portable global hotkey, so there the in-window <kbd>Esc</kbd> covers it.

Speech on Windows uses the installed Windows voices. The optional "From music"
beat detection is left out of the pinned deps to keep the build small; to
enable it, additionally `pip install librosa` (or `aubio`). Device output
likewise needs `pip install buttplug` and a running
[Intiface Central](https://intiface.com/central/); without it the "Device" row
simply doesn't appear.

The Linux build ships as `Meatbeat-x86_64.AppImage` (self-updating like the
Windows exe). Build both locally the way CI does with `vkit build`, or run the
**Build check** workflow to produce them without releasing.

## Web version

A separate **web PWA** version lives in [`web/`](web/) — a TypeScript rewrite on
Web Audio, sharing this app's design and routine format but not its code. It is
local-first and installable, intended as the mobile alternative. See
[`web/README.md`](web/README.md); it is at the foundation stage (Phase 12).

## Part of the Vulturif family

Meatbeat shares the [vulturif-kit](https://github.com/Vulturif/vulturif-kit)
machinery (signed self-update, opt-in stats, feedback, supporter keys) with the
other Vulturif apps and is distributed through
[vulturif.com](https://vulturif.com/). A supporter key unlocks early access to
new versions and works across all of them; nothing is ever switched off when a
key lapses — you simply get the public releases again.
