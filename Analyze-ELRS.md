# Analyze 2.4 GHz ELRS

***English** · [Español](Analizar-ELRS)*

The **ELRS 2.4 GHz** section measures how busy the band is and suggests how to set up ExpressLRS. It does not look for
a free channel, because ELRS hops over its 80 channels and none can be left out. It is not for 900 MHz ELRS.

![The ELRS analyzer in demo mode, with heavy interference and the suggested settings](img/elrs-en.png)

*Simulated data from demo mode.*

## Step by step

1. **Put the adapter where you fly.** It measures what reaches that spot, not what the drone receives in the air.
2. **Turn off your radio and your receiver.** Your own link is not interference, but it can hide other signals.
3. Fill in the settings:
   - **I fly**: *Racing*, *Freestyle* or *Long range*.
   - **ELRS regulatory domain**: the one in your firmware. Choose *ISM 2.4 GHz* if it says `ISM2G4`, or *EU LBT* if it
     says `CE_LBT`. Changing it here does not change your firmware.
   - **Other ELRS pilots**: those who will fly 2.4 GHz ELRS at the same time, **not counting you**.
4. Press **Start analysis**.
5. Leave **Stop when the result is steady** ticked. The analysis will run for at least 30 s and stop once the result
   has been steady for 15 s and the average is full. It will run for 2 minutes at most. You can also press **Stop**.
6. Look at the **verdict** first, then at the settings for your radio.

## The verdict

**Clean band**, **Some interference** or **Heavy interference**. Below it you can see how many channels are clean or
busy, and what share of the hops lands on a busy moment. The verdict also takes into account the **Other ELRS pilots**
you entered. **Still measuring** means there is not enough data yet.

A hop that lands on a busy moment is not always a lost packet. It is an estimate for comparing places and modes, not a
guarantee of how the link will do.

## Copy the settings to your radio

The **In your radio's ExpressLRS Lua script** card uses the names from the ELRS menu:

| Setting | Keep in mind |
|---|---|
| **Packet Rate** | If your radio does not show the suggested mode, pick another one from the table in **Why, and more advice** |
| **Telem Ratio** | *Race* turns telemetry off while the drone is armed. Otherwise *Std* is suggested |
| **Antenna Mode** | Only shown if *Gemini* can help. It needs a Gemini TX module and a true-diversity receiver; with any other receiver, use *Switch* |
| **TX Power > Max Power** | This is the app's starting point, not an ELRS recommendation. **Never go above your legal limit** |
| **TX Power > Dynamic** | *Dyn* adapts the power to the link. It needs telemetry |

The names are for SX1280 modules with ELRS 3.5.3 and 4.1.0, and were checked against the ELRS source code, not on a
radio. Other modules and versions may use different ones. On LR1121 modules, for example, D250 and D500 are called
DK250 and DK500.

> ⚠️ **Change the settings on the ground with the drone disarmed, never in flight.** Changing *Packet Rate* drops the
> link. If you come from a *Full* rate, turn the receiver off first, because *Switch Mode* changes too. Before you fly,
> check the sticks, modes, failsafe and range.

## What is on the air

| Signal | What it could be | What to do |
|---|---|---|
| **WiFi channel** with traffic | A router, phone, goggles or DVR in use | If it is yours, turn its 2.4 GHz WiFi off or move it to 5 GHz. If not, move away from it |
| **WiFi channel**, beacons only | A network that is on but not in use right now | Keep it in mind: someone may start using it |
| **Hopping signals** | Bluetooth, other radios or other pilots' ELRS | Turn off any that are not needed. Every pilot needs their own binding phrase |
| **Continuous signal** | 2.4 GHz video, a wireless camera or a baby monitor | Find the source and turn it off, or move away |
| **Very strong signal nearby** | Something is transmitting very close to the adapter | Move the adapter or the source away, then measure again |

Remember **ELRS's own WiFi** too, in the TX module, the backpack and the receiver. The receiver turns its WiFi on by
itself if it gets no link for a while (60 s with the default options). To avoid this, turn your radio on first. Do not
leave any of them in WiFi mode while flying.

## Read the graph

The blue area is the **average level**, the orange line marks the **peaks** and the brown background shows the
**bursts**. Below are the 80 ELRS channels: **green** (clean), **yellow** (busy at times), **red** (busy often) or
**grey** (not measured). Move the mouse over the graph to see the frequency, channel and levels.

The first two channels are always grey: the adapter does not reach below 2402 MHz. Near the edges of the band, signals
read a few dB low.

**Average** sets how many sweeps are averaged. With fewer, changes show sooner. With more, it is easier to catch WiFi
networks that only transmit now and then.

## Why, and more advice

This section explains the suggestions and compares the modes with an **estimate of lost packets**. If you entered
other pilots, the estimate assumes everyone uses the same mode. It is an upper bound: when two packets meet, the
stronger one usually still gets through.

For more about the settings, see the [ExpressLRS documentation](https://www.expresslrs.org/).
