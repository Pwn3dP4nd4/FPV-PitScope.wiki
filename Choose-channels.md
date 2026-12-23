# Choose 5.8 GHz channels

***English** · [Español](Elegir-canales)*

How to share out channels between several pilots with the **5.8 GHz channels** section. For how the recommendation is
worked out, see [5.8 GHz analyzer](Channel-analyzer).

![The 5.8 GHz analyzer in demo mode, with four recommended channels](img/channels-en.png)

*Simulated data from demo mode.*

## Step by step

1. **Put the adapter where you will receive the video.** The analyzer only measures what reaches that spot.
2. **Turn off your group's VTXs** (the video transmitters on the drones). If one has to stay on, see
   [Pilots on the air](#pilots-on-the-air).
3. **Tick the bands** that every VTX supports. The **▾** next to each band lets you leave out single channels.
   Leaving out the channels at the ends shortens the sweep. The L band is unticked by default.
4. **Set how many pilots fly together**, with analog and HDZero counted separately. Only tick **HDZero narrow mode**
   if every HDZero pilot uses it.
5. **Choose the WiFi rules** for where you fly: *Europe* or *USA and others*. They only tell the app which channels a
   WiFi network can use. They do not check which video channels are legal.
6. Press **Start analysis** and wait **at least a minute**. A WiFi network with no traffic may not show up in the first
   sweeps.
7. Hand out the **Recommended** channels and press **Stop**.

> **Legal limits:** the app chooses from the bands you tick, but it does not know which ones are allowed where you fly.
> Check first; there is more in [Regulations](Channel-analyzer#regulations).

## Pilots on the air

The **On the air** list shows the VTXs that were detected. Unless it is pinned or ticked, each one counts as taken by
someone else.

| Situation | What to do |
|---|---|
| It is yours and **stays** on that channel | **Pin** the channel. It will be shown with a pin |
| It is yours and **can move** | **Tick** it in the list. Its signal will not count as interference |
| It is not yours | Leave it unticked |

Ticks only last for the current analysis. If someone else is on a channel you have pinned, the app takes them for your
pilot: unpin it.

Your pilots and your pinned channels stay in the list even when they are not seen: a **green dot** when they are on
the air, a **grey circle** when not (the tooltip says for how long). The **+** button adds one of your pilots before it
is seen, by band and channel; untick it to take it out of the list. With your channel pinned, losing your picture for
a while, or a weak reading, does not make your channel look busy or invent WiFi networks next to it.

A pilot more than 3 MHz from its channel gets a **thermometer**: it may be on a nearby channel, or its VTX may be
drifting because it is overheating.

Below the list, **Remember** sets how many sweeps are averaged. With fewer, changes show sooner. With more, the result
is steadier.

## Read the graph

| What you see | What it means |
|---|---|
| Blue area above the axis | Average level over the noise: what is there almost all the time |
| Orange line | Strongest recent burst: what comes and goes |
| Brown background | Bursty interference, typical of WiFi |
| Blue or purple vertical band | Recommended channel, analog or HDZero |
| Red dashed vertical line | A pilot on the air that is not taken as yours |
| **WiFi 165** | A WiFi network that was seen. The dashed part is what it could grow to use |
| **Sweep** bar | The bright part has just been measured |
| Dashed line | **Max hold**: the highest level seen at each frequency |
| Hatched area and thermometer | A VTX off its channel, from the channel to where it is |

Below it there is a mark for each analog and HDZero channel: **green** (clean), **yellow** (some interference) or
**red** (busy or noisy). Move the mouse over the graph to see the frequency, channel and measured levels. With
**View → Colour-blind friendly colours** they are blue, yellow and red, and the marks also differ in shape.

The buttons on the line above the graph:

- **Legend** explains each colour and mark on top of the graph. The waterfall has its own.
- **Max hold** keeps the highest level seen at each frequency, to catch signals that come and go. It starts afresh
  when you turn it on or start the analysis.
- **Export...** saves the spectrum as CSV (one row per frequency, in dB over the noise floor) or as a PNG picture. It
  can also [share the measurement](#share-a-measurement).

**Clear**, next to the analysis button, wipes the graphs and the average and sweeps again from scratch without
stopping, to see the band as it is now. It is off during a race.

Under the graph, the **waterfall** (it can be folded away) keeps one row per sweep, newest on top: about the last
3 minutes with the whole band. A continuous band is a VTX; scattered dots are WiFi. It shows when a VTX was switched on
and whether it drifts as it warms up.

### Share a measurement

Measurements with other VTXs and receivers help us improve the analyzer. Correct detections are as useful as mistakes.

1. Turn on the VTX and pin its channel.
2. Start the analysis and let it run for at least 5 sweeps.
3. Choose **Export... → Share measurement...** and one of the two buttons:
   - **Publish on GitHub...** saves the file, opens its folder and opens a
     [form](https://github.com/Pwn3dP4nd4/FPV-PitScope/issues/new?template=measurement.yml) with the receiver and the
     pinned channels already filled in. Drag the file there and complete the rest: only you know which VTX it was, its
     power and whether the app got it right.
   - **Save report...** only saves the file, wherever you choose. The app remembers the folder.

The file has the spectrum, the receiver, the app version, your operating system, and what the app detected and
recommended. It has **no pilot or WiFi names**. You need a GitHub account to publish it, what you send is public, and
nothing is published until you submit the form.

## The Channels tab

Below the graph, the **Channels** tab lists the recommended channels. Each row has, from left to right:

- **Pin**: tick it for a channel already handed out (see below).
- **System**, **Channel** and **MHz**.
- **Interference**: the average level across the channel. Lower is better.
- **Bursts**: the share of the time that intermittent signals hit the channel. The closer to 0 %, the better.
- **Notes**: other problems, such as a nearby WiFi network or a pilot that is too close.

### Pin channels already handed out

If someone cannot change channel, **pin** it and the app will look for compatible channels for everyone else:

- tick **Pin** on its row in the table, or
- **right-click the channel's mark** on the graph. This lets you pin any channel, even one that is not recommended.

Pinned channels count towards the total: with 4 pilots and 2 pinned, the app looks for 2 more. They are saved when you
close the app. Before another session, check them or press **Unpin all**.

If you fly with the same people again and again, save them as a [heat](Track-a-race#pilots-and-heats): choosing it at
the top pins everyone's channel, with their names. The tab then lists its pilots first and, apart, channels for more
pilots.

## Common messages

- **Not enough room for that many pilots...**: add bands, unpin a channel or fly fewer at once.
- **Even the best channels have noticeable interference here**: try another spot or turn off any WiFi networks that
  are yours.
- **on WiFi network... (quiet now, not when it is used)**: the channel looks free, but it will not be once someone uses
  that network.
- **The noise floor has risen... dB since the start**: a radio transmitting at high power close to the adapter (ELRS,
  Crossfire) overloads it, even outside 5.8 GHz. Move it away or lower its power: meanwhile every channel reads
  noisier.
- **Very strong signal near... MHz: the adapter lowered its gain there**: probably a VTX right next to the adapter.
  Weak signals around it may not show.

Once the channels are handed out, you can [track the race](Track-a-race).
