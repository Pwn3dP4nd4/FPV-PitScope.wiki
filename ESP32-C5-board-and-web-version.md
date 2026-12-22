# ESP32-C5 board and web version

***English** · [Español](Placa-ESP32-C5-y-version-web)*

An **ESP32-C5** board can be the receiver instead of the RTL8812BU adapter, or next to it. It is the only receiver of
the [web version](#the-web-version), which runs in the browser of a computer or an Android phone.

> This is new and **experimental**: it has been tried with ESP32-C5-DevKitC-1 type boards and with the Seeed Studio
> XIAO ESP32-C5, but not yet at a race.

## What the board does

| Feature | With the board | With the adapter |
|---|---|---|
| [Choose 5.8 GHz channels](Choose-channels) and [track a race](Track-a-race) | Yes | Yes |
| Scan the band and watch **analog** video | Yes, at low resolution | Yes |
| Recognise **digital** video (HDZero, DJI...) when scanning | No | Yes |
| Watch **HDZero** video | No | Yes |
| [Analyze 2.4 GHz ELRS](Analyze-ELRS) | No | Yes |

The board does **one thing at a time**: starting the analyzer stops the video.

## Which board

Any ESP32-C5 with a **native USB** port and at least **2 MB of flash**. It needs the
[pitscope-c5 firmware](https://github.com/Pwn3dP4nd4/pitscope-c5-firmware), a version of ESPsoup made for this app.
ESPsoup works too, with a lower video resolution. The stock ESP-SDR firmware does not: the app says that the board
*does not have a compatible firmware*.

## Install the firmware

Only once, from a computer:

1. In Chrome or Edge, open the [firmware installer](https://pwn3dp4nd4.com/FPV-PitScope/c5-firmware/). In the
   desktop app it is also under **Help → Install the ESP32-C5 firmware (pitscope-c5)**.
2. Connect the board by its **native USB** port, not the one of the serial bridge.
3. Press **Connect and install** and choose the board. Before writing, you can download a backup of its whole memory.
4. Unplug the board and plug it back in.

The installer does not work in Chrome for Android. If you prefer esptool, follow the steps in the
[README](https://github.com/Pwn3dP4nd4/FPV-PitScope/blob/main/README.md#esp32-c5-board-pitscope-c5-firmware).

## In the desktop app

The app looks for the board when connecting, as it does for the adapter. Up to **four boards** can be used at once,
and each task takes a different one: for example, the video with one and the analyzer with another.

- **Receiver:** with the adapter and a board connected, the 5.8 GHz analyzer and *Video* have a **Receiver**
  selector. On *Auto*, the analyzer uses the adapter if it is free, because it listens longer and recognises digital
  video. An analysis keeps its receiver until it stops.
- **Mosaic:** **View → Mosaic** (key **M**) shows the video of every free receiver at once. The panel on the left
  controls the highlighted picture. Click another one to control it.
- **On Linux,** your user must be able to open the serial port: group `dialout`, or `uucp` on Arch.

## The board's picture

The board demodulates the analog video and sends it over USB at a low resolution and with a coarse colour. It is
enough to recognise a channel and a quad, **not to fly with**. The gear at the bottom right of the picture chooses:

- **Sharp** (the default): more pixels per line, but not every line arrives in each picture.
- **Smooth**: almost every line, with fewer pixels.
- **Colour** or **Black and white**.

With pitscope-c5, Sharp has 128 pixels per line and Smooth 96.

## The web version

[pwn3dp4nd4.com/FPV-PitScope](https://pwn3dp4nd4.com/FPV-PitScope/) has the 5.8 GHz analyzer, race tracking and
analog video, always with the board:

- **On a computer:** Chrome or Edge.
- **On Android:** Chrome, with the board on a **USB-C OTG** adapter.

The first time, the browser asks which board to use. Then:

- It can be **installed as an app** with the browser's *Install* button. Once loaded, it works **without a network**.
- The screen **stays on** while a board is open.
- If you unplug the board and plug it back in, it **reconnects by itself**.
- The settings, your **pilots and heats** and the **race history** are kept in the browser and are still there after
  reloading the page. It cannot follow a [RotorHazard](Track-a-race#with-rotorhazard) timer.
- The race report and the exported files are **downloaded**. On Android they are **shared**, to send them or save
  them wherever you like.
- When a new version is out, a notice offers to load it. If a race is on, it waits until the race ends.

On a phone, the sections go in a bar at the bottom:

- **Upright**, the analyzer's settings fold above the chart, and in *Video* the picture goes on top.
- **Sideways**, the analyzer keeps the spectrum in view and *Video* puts the picture next to its controls.
- The button at the bottom right of the picture puts it in **full screen** and, on Android, turns it sideways. To
  leave, tap the button again or use the back gesture.
