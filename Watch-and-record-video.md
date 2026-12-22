# Watch and record video

***English** · [Español](Ver-y-grabar-video)*

All of this happens in the **Video** section of the sidebar.

![The Video section in demo mode](img/video-en.png)

## Find pilots

1. Press **Scan 5.8 GHz**. The full sweep has 29 steps and takes about 26 s on Windows.
2. Each pilot found gets a card with its channel, frequency, video system (NTSC, PAL or HDZero) and **SNR**.
3. When the scan ends, the app shows the analog pilot with the strongest signal. Click another card to watch that
   pilot.

**HDZero** pilots are listed too, with their name in italics, and can be watched: click the card. The picture
comes with its OSD, drawn as in the HDZero goggles. It is received at 40 MS/s, so it needs a **USB 3** port. The app
finds the VTX's mode by itself: 720p60, 960x720p60, 540p90, 540p60 (narrow) or 1080p30. In any other mode it says that
it cannot be shown. Only 720p60 has been tried with a real VTX.

SNR is how far the signal stands out from the noise. Higher is better:

| Colour | SNR | Rough guide |
|---|---|---|
| Green | 18 dB or more | Good |
| Yellow | 12 to 18 dB | Fair |
| Red | below 12 dB | Weak |

The colours are only a guide; what counts is the picture.

### Scan only some channels

The gear **⚙** opens the list of channels to scan. A single band takes about 3 s. The app remembers your selection and
the button shows how many frequencies are ticked (*Scan 8 channels*). If a pilot does not show up, first check that
its channel is ticked. **All** sweeps the full range, including non-standard frequencies.

### Go straight to a channel

Pick the channel in **Manual channel...**, below the list. You do not need to scan.

### Why it says *R4/A6/B3*

Several bands have channels on almost the same frequency, and the measurement can be 1 to 3 MHz off. The frequency
alone does not say which one it is, so every possible channel is listed. **Right-click the card** and choose yours. The
app remembers it and also uses it over the picture, in file names and in the analyzer. Picking the channel in
*Manual channel...* also sets it.

## Watch the picture

The line over the video (the **OSD**) shows the channel, frequency, SNR and video standard:

- **B/W**: the picture is arriving in black and white.
- **no sync**: a channel is tuned, but no picture can be built from it.
- **NO SIGNAL**: pictures have stopped arriving. It shows how long ago the last one came.

In the **View** menu you can change:

- **Picture shape**: *4:3* (the usual one for analog), *16:9* (for cameras in widescreen mode) or *Stretch to the
  window*. If everything looks squashed or stretched, try another one.
- **Crop the borders**: hides 3 % on each side, where an analog picture is often dirty.
- **Full screen**.

The round button at the bottom right of the picture also puts it in full screen, and stays in view to leave it.

**Stop** stops receiving the channel. **Disconnect** releases the adapter.

### VTX off the tuned frequency

If the analog picture stays locked for 5 s with the VTX **3 MHz or more** away from the tuned frequency, a notice over
the video says where it seems to be. That happens when the VTX is on a nearby channel (F4 and R5, say, are 6 MHz apart
and one can lock on the other), and also when a VTX drifts because it is overheating: the thermometer is a reminder.
**Tune** goes to that frequency; **Ignore** hides the notice until another frequency is tuned. The app never retunes
by itself.

With an [ESP32-C5 board](ESP32-C5-board-and-web-version) as the receiver, the picture has a lower resolution and the
gear next to the full-screen button chooses its quality and colour. **View → Mosaic** (**M**) shows every receiver at
once.

## Snapshots and videos

| | Snapshot (**S**) | Record video (**R**) |
|---|---|---|
| Format | PNG | MP4, about 60 MB per minute |
| Folder | `Pictures/FPV-PitScope` | `Videos/FPV-PitScope` |
| App's OSD | Not included | Not included |

File names include the date, time and channel, such as `fpv-20261128-183000-R4.mp4`. If several channels are possible,
all of them appear. Change the folders in **File → Snapshots folder** or **Videos folder → Change...**.

- **To start or stop recording**, press *Record video* or **R**. While recording, the button turns red and shows the
  time, and **● REC** blinks over the picture.
- **If the signal is lost**, recording goes on, but the time without a picture is left out of the video.
- **If the app closes unexpectedly**, only the last moment is lost.
- **Disk space:** you need at least 500 MB free to start. Recording stops by itself, with a warning, if less than
  100 MB is left.

Snapshots and recording are only available while you are watching a channel.

## Keyboard shortcuts

These only work in the **Video** section:

| Key | What it does |
|---|---|
| **F**, **F11** or double-click the picture | Full screen |
| **Esc** | Leave full screen |
| **O** | Show or hide the app's OSD |
| **S** | Snapshot |
| **R** | Start or stop recording |
| **Page Down** / **Page Up** | Watch the next / previous pilot in the list |
| **M** | Mosaic, with several receivers |

In every section, **Ctrl+1**, **Ctrl+2** and **Ctrl+3** open *5.8 GHz channels*, *ELRS* and *Video*, and **F5** starts
or stops the analysis of the analyzer on screen.

Not looking right? See [Troubleshooting](Troubleshooting).
