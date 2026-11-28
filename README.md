# Javi plugin installers

Public downloads for **SubFreak**, **Skyarp** and **Lumarix**. This repository holds installer binaries only. Source code is not included.

All rights reserved.

## Downloads

### SubFreak v0.4.1

A wavetable synth. Both editions are instruments: put them on a MIDI track.

- macOS: [SubFreak-Installer.pkg](https://github.com/nicholaswhite23/javi-plugins-downloads/releases/download/subfreak-v0.4.1/SubFreak-Installer.pkg) — installs SubFreak and SubFreak Lite as VST3 and Audio Unit (Apple Silicon and Intel).
- Windows: [SubFreak-win64-vst3.zip](https://github.com/nicholaswhite23/javi-plugins-downloads/releases/download/subfreak-v0.4.1/SubFreak-win64-vst3.zip) and [SubFreak-Lite-win64-vst3.zip](https://github.com/nicholaswhite23/javi-plugins-downloads/releases/download/subfreak-v0.4.1/SubFreak-Lite-win64-vst3.zip) — unzip into `C:\Program Files\Common Files\VST3`.

### Skyarp v0.1.0

A tempo-synced arpeggiator made to drive SubFreak or any other instrument.

- macOS: [Skyarp-Installer.pkg](https://github.com/nicholaswhite23/javi-plugins-downloads/releases/download/skyarp-v0.1.0/Skyarp-Installer.pkg) — installs Skyarp as VST3 and Audio Unit (Apple Silicon and Intel).
- Windows: [Skyarp-win64-vst3.zip](https://github.com/nicholaswhite23/javi-plugins-downloads/releases/download/skyarp-v0.1.0/Skyarp-win64-vst3.zip) — unzip into `C:\Program Files\Common Files\VST3`.

### Lumarix v0.1.1

A reverb with four modes: Room, Plate, Spring and Hall. It is an audio effect: put it on a Return track (switch it to **Send**) or straight on a track (**Insert**).

- macOS: [Lumarix-Installer.pkg](https://github.com/nicholaswhite23/javi-plugins-downloads/releases/download/lumarix-v0.1.1/Lumarix-Installer.pkg) — installs Lumarix as VST3 and Audio Unit (Apple Silicon and Intel).
- Windows: [Lumarix-win64-vst3.zip](https://github.com/nicholaswhite23/javi-plugins-downloads/releases/download/lumarix-v0.1.1/Lumarix-win64-vst3.zip) — unzip into `C:\Program Files\Common Files\VST3`.

## macOS: first open (all plugins)

The installers are not notarized by Apple yet. The first time you double-click a `.pkg`, macOS may say it was not opened.

1. Click **Done**.
2. Open **System Settings → Privacy & Security**, scroll to **Security**, and click **Open Anyway** next to the blocked installer. Enter your password, then click **Open Anyway** again.
3. On macOS 14 Sonoma or older, you can instead Control-click the `.pkg` → **Open** → **Open**.
4. Click through the installer. It places the plug-ins in `/Library/Audio/Plug-Ins/VST3` and `/Library/Audio/Plug-Ins/Components`.

## Ableton Live: SubFreak

1. Live → Settings (Live 12) or Preferences (Live 11) → Plug-Ins.
2. Turn on **Use VST3 Plug-In System Folders** (and **Use Audio Units v2** if you want the AU). Click **Rescan**.
3. From the browser, drag **Plug-Ins → VST3 → Javi → SubFreak** (or SubFreak Lite) onto a MIDI track. No special MIDI routing is needed.

## Ableton Live: Skyarp into SubFreak

Live does not load MIDI-effect plug-ins, so Skyarp's VST3 is a silent instrument that sends notes out. Use the **VST3**, not the Audio Unit (Live cannot take MIDI out of an AU).

1. Turn on **Use VST3 Plug-In System Folders** and rescan, as above.
2. Make a MIDI track, drop **Plug-Ins → VST3 → Javi → Skyarp** on it, and arm that track.
3. Make a second MIDI track and drop **SubFreak** on it.
4. On the SubFreak track's In/Out section, set **MIDI From** to the Skyarp track, then in the box under it pick **Skyarp**.
5. Set the SubFreak track's **Monitor** to **In**.
6. Play chords into the Skyarp track; SubFreak plays the arpeggio.

**Logic Pro:** load Skyarp from a track's **MIDI FX** slot (Audio Units → Javi → Skyarp). Load SubFreak as an instrument.

## Ableton Live: Lumarix

1. Turn on **Use VST3 Plug-In System Folders** and rescan, as above.
2. Drag **Plug-Ins → VST3 → Javi → Lumarix** (it is listed with audio effects) onto a Return track and click **Send** in the plug-in, or onto any audio or instrument track and leave it on **Insert**.
