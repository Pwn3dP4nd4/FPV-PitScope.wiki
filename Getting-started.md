# Getting started

***English** · [Español](Primeros-pasos)*

From the download to your first picture.

## 1. What you need

- A PC with **64-bit Windows 10/11** or **x64 Linux**.
- A USB WiFi adapter with the **RTL8812BU** chip:

  | Adapter | USB ID |
  |---|---|
  | BrosTrend AC1200 (AC1L / AC3L / AC5L) and others with the generic ID | `0bda:b812` |
  | TP-Link Archer T4U **v3** | `2357:0115` |
  | TP-Link Archer T3U | `2357:012d` |
  | TP-Link Archer T3U Plus | `2357:0138` |
  | Linksys WUSB6300 **V2** | `13b1:0045` |

  Check the version: the same product name can hide a different chip. For example, the Linksys WUSB6300 **V1**
  (`13b1:003f`) has an RTL8812AU and **does not work**. This project has been tested with a BrosTrend AC1200.
- A **USB 3 port**. Plug the adapter straight into a USB 3 port on the back of the motherboard, with no hub or
  extension cable. It also works on USB 2, with limitations. If the picture drops out, see
  [Troubleshooting](Troubleshooting#the-picture-drops-out-every-few-seconds).
- A **drone with a 5.8 GHz analog VTX**. The VTX is the video transmitter **on the drone**; the USB adapter, on the
  PC, only receives. Digital video (HDZero, DJI, Walksnail) cannot be shown.

> While this app is using the adapter, it cannot connect you to the Internet. On Windows, it also cannot do so while
> the WinUSB driver is installed for it.

## 2. Install on Windows

1. Download the Windows `.zip` from the
   [latest release](https://github.com/Pwn3dP4nd4/FPVDesktopWiFiReceiver/releases/latest) and **extract all of it**.
   Do not open the app from inside the zip.
2. Plug in the adapter and open `FPVDesktopWiFiReceiver.exe`. The first time, it is normal for the app to say it
   cannot open the adapter: the driver is missing.
3. Choose **File → Install adapter driver (WinUSB)...** and accept the administrator prompt. Wait for the PowerShell
   window to finish. It stays open so you can read the result.
4. Close the app, **unplug the adapter and plug it back in**, then open the app again.

You only install the driver once: it stays in place when you unplug the adapter. If you switch to a different adapter
model, install it again from the latest version of the app.

- **You do not need Zadig.** The installer deletes any driver copies Zadig left behind.
- **Do not install UsbDk.** It stops the adapter from switching to USB 3, even if the app does not use it.
- **What changes on your PC:** the installer creates a local certificate to sign the driver, deletes its private key
  and adds the certificate to the computer's trusted stores. To remove it, see
  [Uninstall the driver](Troubleshooting#uninstall-the-windows-driver).

**File → Create desktop shortcut** adds an icon that opens the app.

## 3. Install on Linux

1. Download the Linux `.tar.gz` from the
   [latest release](https://github.com/Pwn3dP4nd4/FPVDesktopWiFiReceiver/releases/latest) and extract it. It uses the
   system's Qt 6, libusb and FFmpeg. It is built on Ubuntu 24.04; if it does not start on your distribution,
   [build it yourself](https://github.com/Pwn3dP4nd4/FPVDesktopWiFiReceiver/blob/main/README.md#building).
2. Give your user permission to use the adapter. You only need to do this once, from the extracted folder:

   ```bash
   sudo cp 60-kepyur.rules /etc/udev/rules.d/
   sudo udevadm control --reload && sudo udevadm trigger
   ```

3. Unplug the adapter, plug it back in and run `./FPVDesktopWiFiReceiver`.

You do not have to remove the system's WiFi driver: it lets go by itself when the app opens the adapter.

## 4. Your first picture

1. Power up the **drone** somewhere with airflow, **with the propellers off** and **its VTX antenna fitted**. Without
   that antenna, the VTX can burn out.
2. Open the app. It connects to the adapter by itself: the chip takes a few seconds to start (a bit longer if it has
   to switch from USB 2 to USB 3 first). When it is ready, the bottom left corner says **Connected**.
3. The first time, it scans the whole band and then shows the analog pilot with the strongest signal. After that, it
   goes back to the last channel you watched.

![The Video section: the pilots found on the left and the picture on the right](img/video-en.png)

*Picture from demo mode: colour bars stand in for the video.*

If there is no adapter, a **red banner** appears in every section. Plug it in and press **Connect adapter**:

![Red banner saying that no adapter is connected](img/no-adapter-en.png)

## 5. The three sections

| Section | What it is for | Manual |
|---|---|---|
| **Video** | Finding pilots, watching and recording | [Watch and record video](Watch-and-record-video) |
| **5.8 GHz channels** | Choosing video channels and tracking a race | [Choose channels](Choose-channels) · [Track a race](Track-a-race) |
| **ELRS 2.4 GHz** | Measuring the 2.4 GHz band and setting up ExpressLRS | [Analyze ELRS](Analyze-ELRS) |

The arrow at the top collapses the sidebar. You can change section without stopping an analysis; a green dot marks the
one that is measuring. The adapter does **one thing at a time**: there is no video while an analyzer is measuring, and
starting one analyzer stops the other.

Change the language in the **Language** menu, and the light or dark theme in **View → Theme**. The other options are in
[Settings and files](Settings-and-files).

## Try it without an adapter

Demo mode shows **simulated** video, pilots and analyses. On Windows, open PowerShell in the app's folder:

```powershell
.\FPVDesktopWiFiReceiver.exe --demo
```

On Linux: `./FPVDesktopWiFiReceiver --demo`.

## Responsible use

Only receive your own equipment, or other pilots' equipment with their permission. Recording or sharing someone else's
video without permission may breach their privacy or the secrecy of communications. Also check which frequencies and
power levels are allowed where you fly.
