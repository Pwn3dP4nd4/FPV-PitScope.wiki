# Troubleshooting

***English** · [Español](Solucion-de-problemas)*

## Could not open the adapter

First read the message in the **Video** section. Then check that:

1. The adapter is one of the [supported ones](Getting-started#1-what-you-need).
2. It is plugged straight into a USB 3 port.
3. No other program, or other window of the app, is using it.

**On Windows:**

1. Choose **File → Install adapter driver (WinUSB)...**. Read the result in the PowerShell window.
2. Close the app, unplug the adapter and plug it back in, then open the app.
3. To see which driver it has, open PowerShell in the app's folder and run:

   ```powershell
   powershell -ExecutionPolicy Bypass -File driver\windows-driver.ps1 -Status
   ```

   It should say `OK (WinUSB)`. The script's messages are in Spanish.
4. If you have UsbDk, uninstall it and **restart the PC**.

If the app says that the driver installer is not the one of this version or has been modified, download the zip again
and extract all of it into a new folder.

**On Linux:** install the [udev rule](Getting-started#3-install-on-linux) and plug the adapter in again. The rule gives
access to whoever is logged in at the computer itself, so it may not work over SSH.

## The picture drops out every few seconds

The adapter gets stuck on some USB 3 controllers. The app recovers by itself, but the picture drops out. **Try another
port**:

1. Use a USB 3 port on the back of the motherboard, with no hub, extension cable or front-panel port.
2. Ideally, the port should use the **CPU's** USB controller and not share it with the mouse, keyboard or audio. The
   motherboard manual usually says which ports these are.
3. If you turned on **Developer mode**, choose **20 MS/s**.

On one PC with an AMD motherboard, in about 5 minutes the adapter got stuck around 26 times on a chipset port and never
on a CPU port. The tests are in
[Windows and USB](https://github.com/Pwn3dP4nd4/FPV-PitScope/blob/main/docs/windows-usb.md#5-cortes-del-flujo-según-el-puerto-usb-3)
(in Spanish).

## USB 2 warning

The app tries to switch the adapter to USB 3 when it connects. If it is still on USB 2, try another USB 3 port with no
hub or extension cable. On Windows, also check that UsbDk is not installed. On USB 2, the sample rate is limited to
20 MS/s or less.

## The adapter was disconnected

Plug it back in: the app reconnects by itself. If it does not, press **Connect adapter**. If it connects but no data
arrives, **unplug it for a few seconds**. The chip can lock up, and restarting the app alone does not fix it.

## The scan does not find my drone

1. Check that the VTX (the video transmitter **on the drone**) is **analog or HDZero** and 5.8 GHz, and that it is on
   and transmitting. Some do not transmit, or lower their power, until the drone is armed (*pit mode*). **Do not arm
   it to test this with the propellers on.**
2. Open **⚙** and press **All**. Your VTX's channel may not be ticked.
3. Pick the channel in **Manual channel...**.
4. Change the distance between the drone and the adapter. Too far away, the signal is weak; if the drone is very
   close, its VTX can overload the adapter.

An HDZero pilot needs a USB 3 port to be watched (it is received at 40 MS/s). Other digital
systems, such as DJI, only show up in [experimental mode](Settings-and-files#experimental-mode), and their video is
never shown.

## RotorHazard does not connect

In the *Pilots and heats* window, press **Test connection** and read the line under it:

- **It does not answer:** check the address and that the computer is on the timer's network. Without a port, the app
  uses 5000.
- **The plugin is missing:** install it in RotorHazard and restart it ([how to](Track-a-race#with-rotorhazard)).
- **The versions do not match:** update the app or the plugin.

The web version cannot connect to RotorHazard.

## The picture looks bad

| What happens | What to try |
|---|---|
| Snow or **no sync** | Check the channel, bring the drone closer and check its VTX antenna. If the drone is very close to the adapter, move it away |
| **NO SIGNAL** | Check that the drone's VTX is still on and on the same channel |
| Black and white (**B/W**) | Try with a stronger signal and check the camera |
| Squashed or stretched picture | Change **View → Picture shape** |
| The edges are missing | Turn off **View → Crop the borders** |
| You see another pilot | Check your VTX's channel and choose yours from the list |
| Only one channel is bad | Look for interference with the [analyzer](Choose-channels) |

## There is no video and the panel is greyed out

An analyzer is running. In the **Video** section, press **Stop the analysis**. Then click a pilot or pick a channel.

## The shortcuts do not work

**F**, **S**, **R**, **O**, **M** and **Page Up / Page Down** only work in the **Video** section. **S** and **R** also
need you to be watching a channel. **Ctrl+1/2/3** and **F5** work in every section.

## I cannot record video

- **The button is greyed out:** you have to be watching a channel. If you already are, hover over the button to see
  whether this version is unable to record.
- **There is not enough space:** you need 500 MB free to start. Free up some space or change the folder in
  **File → Videos folder**.
- **Windows "N":** install Microsoft's *Media Feature Pack*.
- **Linux, if you built the app yourself:** install the FFmpeg development libraries and build it again.

## The analyzer results do not add up

- **The channels change at first:** this is normal. On 5.8 GHz, wait at least a minute.
- **Your VTX counts as taken:** [pin it or tick it](Choose-channels#pilots-on-the-air), depending on the case.
- **The goggles receive something different:** the app measures where the adapter is. Move it closer to where you
  receive the video.
- **A nearby radio transmits at high power:** it can overload the adapter. The 5.8 GHz analyzer warns when the noise
  floor of the whole band rises during the analysis, but not if the radio was already on when it started. Move it
  away.
- **ELRS sees lots of hopping signals:** turn off your radio and your receiver, then measure again.

## It says the app is already open

Only one copy of the app can be open, because only one can use the adapter. The window that is already open comes to
the front: use that one. If you cannot find it, look for it in the taskbar.

## The ESP32-C5 board does not connect

- **"Does not have a compatible firmware":** install pitscope-c5 with the
  [firmware installer](ESP32-C5-board-and-web-version#install-the-firmware).
- Use the board's **native USB** port, not the one of the serial bridge.
- **On Linux,** add your user to the `dialout` group (`uucp` on Arch), then log out and back in.
- **In the browser,** use Chrome or Edge on a computer, or Chrome on Android. Other browsers cannot open the board.

## I cannot see the menu on Linux

In current versions it is inside the window, even with KDE's global menu. If it does not appear, check that the
`KP_GLOBAL_MENU=1` variable is not set and update the app.

## Uninstall the Windows driver

This removes the app's driver and its certificate. Close the app, open **PowerShell as administrator**, go to the app's
folder and run:

```powershell
powershell -ExecutionPolicy Bypass -File driver\windows-driver.ps1 -Uninstall
```

Unplug the adapter and plug it back in. Windows will go back to its Realtek driver, and the app will not be able to use
the adapter until you install its driver again.

## Ask for help

Open an [issue on GitHub](https://github.com/Pwn3dP4nd4/FPV-PitScope/issues) and include:

- the app version (**Help → About**) and operating system version;
- the adapter's model, version and USB ID;
- the USB port you use, and whether there is a hub or extension cable;
- what you did, what you expected and what happened, with the exact message;
- the log (**File → Open log folder**).

To save more detail in the log, close the app, open it with `--verbose` and reproduce the problem.

> Issues are **public**. Before you attach the log, open it and remove any personal data, such as your user name in
> folder paths. Do not attach other people's videos or IQ recordings.
