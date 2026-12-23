# Settings and files

***English** · [Español](Ajustes-y-archivos)*

Settings are saved automatically and remembered the next time you open the app.

## Menus

| Menu | Option | What it is for |
|---|---|---|
| **File** | *Take a snapshot* and *Start recording the video* | Same as the buttons and the **S** and **R** keys |
| | *Snapshots folder* and *Videos folder* | Open or change the folders |
| | *Open recordings folder* | The IQ recordings (developer mode only) |
| | *Open log folder* | Find the log when you [ask for help](Troubleshooting#ask-for-help) |
| | *Create desktop shortcut* and *Install adapter driver* | Windows only |
| **View** | *Picture shape*, *Crop the borders* and *Full screen* | Change [how the video looks](Watch-and-record-video#watch-the-picture) |
| | *Mosaic* (**M**) | Every receiver's picture at once, with an [ESP32-C5 board](ESP32-C5-board-and-web-version#in-the-desktop-app) |
| | *Theme* | *System*, *Light* or *Dark* |
| | *Colour-blind friendly colours* | Blue, yellow and red, and channel marks with different shapes |
| **Options** | *Connect the adapter on startup* | On by default |
| | *When Video is first opened* | *Go back to the last channel* or *Scan the bands* |
| | *Developer mode* and *Experimental mode* | See the sections below |
| | *Check for new versions* | On by default: the [update notice](Getting-started#6-updates) |
| **Language** | *System default*, *English* or *Español* | Changes straight away |
| **Help** | *Manual and source code (GitHub)* and *About FPV-PitScope* | These manuals, and the version |
| | *Install the ESP32-C5 firmware (pitscope-c5)* | Opens the [firmware installer](ESP32-C5-board-and-web-version#install-the-firmware) |

## Where everything is

| What | Windows | Linux |
|---|---|---|
| Settings | `%APPDATA%\FPV-PitScope\FPV-PitScope.ini` | `~/.config/FPV-PitScope/FPV-PitScope.ini` |
| Log | `%LOCALAPPDATA%\FPV-PitScope\FPV-PitScope.log` | `~/.local/share/FPV-PitScope/FPV-PitScope.log` |
| Snapshots | `Pictures/FPV-PitScope` | The same, in your pictures folder |
| Videos | `Videos/FPV-PitScope` | The same, in your videos folder |
| IQ recordings | `Documents/FPV-PitScope` | The same, in your documents folder |
| Race reports and data | `Documents/FPV-PitScope/carreras` | The same, in your documents folder |
| [Shared measurements](Choose-channels#share-a-measurement) | `Documents/FPV-PitScope/mediciones`, or the last folder you chose | The same, in your documents folder |

You can change the snapshots and videos folders from the **File** menu, and the race reports one from the gear in
the [History](Track-a-race#save-automatically). To go back to the initial settings, **close the
app** and rename the `.ini` file. That way you can get the old settings back if you need them. This also forgets pinned
channels and the ones chosen with a right-click.

## Developer mode

This is for diagnosing problems and analysing the signal. You do not need it to watch video. It adds:

- **Sample rate**: 20 MS/s by default on Windows and 40 on Linux. The picture is the same. Watching at 40 MS/s needs
  USB 3 and a fast computer.
- **Gain**: automatic (*AGC*) or fixed.
- **Receiver data**: chip, USB, pictures per second, lost data and more.
- **Record IQ 5 s**: saves the raw radio signal, **not a video**. It takes about 400 MB at 20 MS/s or 800 MB at
  40 MS/s. The signal goes in a `.cs16` file, with the recording's details in a `.json` file. The `.sigmf-meta` file
  lets you open it in inspectrum, GNU Radio or Universal Radio Hacker.

When you turn it off, the sample rate and gain go back to their defaults.

## Experimental mode

HDZero pilots are always listed and can be watched (see [Watch and record video](Watch-and-record-video#find-pilots)).
This mode adds **other digital signals** to the scan list, such as DJI. They appear in italics from
the next scan. It helps you see which channels are taken, **but their video cannot be shown**.

Their detection has only been tested with synthetic signals, **not with real drones**. It can miss a signal or mistake
one for another, so do not rely on it alone to decide that a channel is free. The details are in the
[README](https://github.com/Pwn3dP4nd4/FPV-PitScope/blob/main/README.md#hdzero).

## Command-line options

You do not need these for normal use.

| Option | What it does |
|---|---|
| `--demo` | Uses simulated video and pilots, with no adapter |
| `--auto` | Connects and scans on startup |
| `--watch 5800` | Connects and shows that frequency, in MHz |
| `--no-connect` | Does not connect on startup |
| `--rate 20` or `--rate 40` | Sample rate for watching video, in MS/s |
| `--fullscreen` | Opens in full screen |
| `--lang es`, `en` or `system` | Changes the language and saves it |
| `--verbose` | Saves more detail in the log |

For example, in PowerShell from the app's folder:

```powershell
.\FPV-PitScope.exe --watch 5800 --fullscreen
```
