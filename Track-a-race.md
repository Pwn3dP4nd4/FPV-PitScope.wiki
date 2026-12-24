# Track a race

***English** · [Español](Seguir-una-carrera)*

**Race tracking** watches your pilots' channels while they fly. It tells you whether a problem comes from the channel
and, when the race ends, which channel to give each pilot **for the next race**: nobody is moved mid-race. While it
runs **there is no video in the app**, because the adapter is measuring.

![The Race tab in demo mode, after the race: it suggests changing two pilots for the next one](img/race-en.png)

*Simulated data. The demo adds two other VTXs (video transmitters on drones) transmitting near R3 and R6.*

## Before the race

1. [Choose the channels](Choose-channels) and hand them out.
2. **Choose the heat** at the top, or **pin each pilot's channel** by hand with the right system (analog or HDZero).
   Only pinned channels are tracked.
3. Leave the adapter still, somewhere it receives every signal well.

### Pilots and heats

![The Pilots and heats window, with four pilots in one heat](img/heats-en.png)

The **pencil** next to **Heat** opens the *Pilots and heats* window. Add your pilots on the left, a heat on the right,
and choose which channel each pilot flies in it. They are saved for the next time.

When you choose a heat, its channels are pinned, and the race table, the advice, the history and the report call each
pilot by name. With no heat the selector says **Analysis mode**. Pinning or unpinning a channel by hand leaves the heat.

**History...**, under the pilots, shows how the chosen pilot did from one race to the next, with their channels from
best to worst. Unlike the [race history](#review-the-history), it is kept when you close the app.

### With RotorHazard

If you time with [RotorHazard](https://github.com/RotorHazard/RotorHazard), the app can follow it: it takes the pilots
and channels of the current heat, its race starts and stops with the timer's, and the report shows
[how the video was in each lap](#the-video-in-each-lap). Desktop app only.

1. Install the [FPV-PitScope plugin](https://github.com/Pwn3dP4nd4/fpvpitscope-rotorhazard#install) in RotorHazard and
   restart it. It only reads: it changes nothing in RotorHazard. If you installed it before v0.23, replace it with
   version 0.2.0: the older one does not give the laps.
2. In *Pilots and heats*, type the timer's address (such as `192.168.1.50`) and press **Test connection**. If it fails,
   it says why: no answer, no plugin, or a version that does not match.
3. Choose **RotorHazard** in the heat selector and press **Start analysis**. The analysis has to be running when the
   timer's race starts; otherwise that race is not followed.

In practice mode, with no heat, it pins the frequencies of the timer's nodes. If you change a pilot's channel, change
it in RotorHazard too: after the race the app takes the timer's channels again.

It has been tried with a simulated RotorHazard, not yet with a real timer.

### Who is missing

![Before the race: five pilots on the air, and Dani, who may be on R8](img/before-race-en.png)

*Simulated data.*

With the analysis running, the race table says live, before the race, how each pilot is:

| Status | What it means |
|---|---|
| **On the air** | Seen on their channel, with their SNR |
| **Not seen yet** | Nothing on their channel |
| **Not seen yet. On R8?** | Nothing on their channel, but there is a signal of the same system on R8 that is nobody's. They may be on the wrong channel |

If a pilot's channel is bad, the box above the graph suggests a better one that suits the others (*Better on another
channel*). It is only a hint: neither the heat nor RotorHazard changes.

## Start and stop

Open the **Race** tab. The button at the top starts and stops the race; its arrow chooses how it starts:

- **Start race now:** the button says **Start race**. Press it at the start of the race (the analysis must be
  running).
- **Start when the pilots are up:** the button says so, and **Pilots** next to it chooses how many must be
  transmitting on their pinned channels (*all* means one per pinned channel). Press it before the start: if the
  analysis is stopped, this starts it, and the race begins by itself. While it waits, the button says **Stop waiting**.
- **Stop when all have landed** (ticked in the same menu): the race ends by itself when no pinned pilot has been seen
  for about a minute and a half. A VTX that stays on keeps it running.

During the race the button says **Stop race**. Stopping it does not stop the analysis: that goes on until you press
**Stop** at the top.

## The race table

Once the race starts, the table changes. The first 10 sweeps are used to learn what each channel is like. Then each
row shows, from left to right:

| Column | What it measures |
|---|---|
| **Channel**, **MHz** | The pinned channel, with its pilot's name if it has one |
| **SNR (median / low)** | The usual signal, and the signal in the worst moments |
| **Dropouts** | Sweeps in which the pilot was not seen, not counting take-off and landing |
| **Intruders** | Share of the sweeps with someone else's signal on top |
| **Interference** | Level on its channel, not counting the pilot's own signal |
| **Quality** | Estimate of the video: higher is better. The worst one is highlighted |
| **Recommendation** | What to do (below) |

During the race, the **Recommendation** column says how each channel is doing:

| Recommendation | What it means |
|---|---|
| **OK** | Nothing to do |
| **Channel problem** | Its channel has interference, WiFi or someone else transmitting on top. Which channel to change it to comes when the race ends |
| **Weak video: not the channel** | Check the antennas, the drone's VTX power and the distance |

When the race stops, with everything it measured, it says what to do **for the next race**:

| Recommendation | What to do |
|---|---|
| **→ F3 (5780 MHz, +19 dB)** | Another free channel is clearly better. The dB value is the estimated gain. See [how to change it](#change-a-pilots-channel-for-the-next-race) |
| **No better free channel** | Changing would not help: unpin a channel or add bands |

Hover over the recommendation to see the cause. When someone else is on the channel, it says what kind of signal it is
(analog, HDZero, DJI or WiFi) and at what frequency.

## Change a pilot's channel for the next race

Below the table, when the race ends, the changes are summed up (*For the next race: R3 → F3, R6 → B6*), with **Apply**
next to them. They are also kept in the History and the report. **Apply does not change the channel of the drone's
VTX.** It only updates the channels pinned in the app.

1. Tell the pilot. They should change channel **on the ground**, before the next race, after checking that nobody is
   using the new channel.
2. Press **Apply** or **Apply all**. To apply only one change, right-click its row. If the app says the others must
   be applied first, follow that order.
3. The next race already follows the new channels. If you had chosen a saved heat, it is updated too.

Do not pin or unpin channels by hand during the race, because that restarts tracking.

## Review the history

![The history, by pilot](img/history-en.png)

*Simulated data.*

In the **Race** tab, the **Live** and **History** buttons on the right switch between the race and its history: the
warnings and changes from every race, with a summary of each one when it stops. Its top row, from left to right:

- **Which race** to see: each one with its number, start time and pilots, or **All races**.
- **By pilot** or **Timeline**:
  - **By pilot** puts first the pilots who had trouble, from the worst video to the best; pilots never seen go after
    them. Their events are grouped into serious, warnings, channel changes and information. Next to it, who had the
    most trouble and who had none.
  - **Timeline** shows every event in order.
- **Report...**, the folder, the gear and the arrow, explained [below](#the-race-report).

Besides the recommendations, it records:

- **Weak video, with a picture.** When an analog pilot's video gets weak, the app keeps a picture of its worst
  moment. It is what the adapter received in the pits, not what the pilot saw in the goggles. Click it to see it
  large.
- **Dropouts.** When a pilot disappears mid-race and comes back, the History notes since when it was not seen and for
  how long. Under 30 s without it is not counted, and neither is before take-off or after landing.

### The race report

![A race report: the cards at the top, the chart with all the pilots and the table that compares them](img/report-en.png)

*Simulated data: Ana's video gets weak in her second lap.*

**Report...** asks for the format: **Web page (HTML)...**, which opens in your browser, or **PDF...**, to print or send.
The content is the same. (In the v0.23 desktop app, **PDF** is a separate button next to it.) For each race, it has:

- Cards at the top: the worst video, how many weak-video episodes, the channel changes for the next race, and the
  pilots with no trouble.
- **All pilots** together: one SNR chart with a colour per pilot, and a table with each one's good video, SNR, quality,
  weak video, time not seen and intruders. *Good video* is how many of its sweeps were at 25 dB or more with nobody else
  on its channel. In the web page, click a name to see only that pilot, and move the mouse over a chart to read the
  SNR at that moment.
- For each pilot: its figures (SNR, quality, sweeps without it out of how many, intruders, interference), when it was
  last seen, which channel to change it to for the next race and whether it was applied, and an **SNR chart** over
  the race, with the weak-video episodes (red), the dropouts (grey) and sweeps with someone else on its channel
  (orange dots). A pilot that flew more than 3 MHz off its channel gets a thermometer (an overheating VTX drifts), and
  the foreign signal on its channel is named, with its kind and frequency.
- Each weak-video episode with its picture (click to enlarge) and each dropout, from when to when.
- The timeline at the end, with dropouts and weak video placed when they started.

A pilot who was never seen gets a possible reason instead: its VTX was off, on another channel or out of the adapter's
reach.

With **All races** it starts with a **summary by channel**: one row per channel and one column per race, with the
video quality, *never seen* or *→ R2* if its pilot was moved, in how many races it had trouble and its median
quality. It shows at a glance which channels to avoid next time.

If a race went on for more than 2 minutes with nobody seen, its subtitle says so: nobody stopped it.

### The video in each lap

![Ana's section in the report: her SNR chart, the lap table, with the best lap and the one with the worst video marked, and the picture of her weak video](img/laps-en.png)

If the app follows [RotorHazard](#with-rotorhazard), each pilot also gets a table with its laps: the time, the usual and
the lowest SNR, how much of the lap had good video, and its dropouts and intruders. The **best lap** and the one with the
**worst video** are marked.

- The app measures each pilot about once every 3 seconds. A lap with fewer than 4 measurements says **few data**
  instead of a rating, which is normal in laps shorter than about 12 seconds.
- If you correct a lap in RotorHazard after the race, before saving or clearing it there, generate the report again: the
  one saved by itself when the race ended does not change.
- It is the video the adapter received in the pits, not what the pilot saw in the goggles.

### Save automatically

The **gear** next to **Report...** saves **its report**, **its report as PDF** and/or **its data (CSV and pictures)** by themselves when each
race ends, in *Documents/FPV-PitScope/carreras* (you can change the folder). The report is saved by default. If the
report and the data are saved, the report links the pictures in the data folder instead of carrying them again: keep the folder next to
the report.

The **folder** button, to the left of the gear, lists the reports saved before and opens the one you choose (*Other
report...* looks for one elsewhere). If the race already has its web page, choosing that
format in **Report...** asks whether to open it or to generate a new one.

The **arrow** next to it opens the history in its own window, with more room for the pictures; the same button takes
it back.

### Copy, export and clear

The buttons at the bottom:

- **Copy as text** puts the race shown on the clipboard.
- **Export...** creates a CSV or text file. For weak video and dropouts, the CSV has *From* and *Duration (s)* columns,
  and the text ends each line with its time span.
- **Clear history** removes the finished races and their pictures. It asks first, because it cannot be undone.

**The history is lost when you close the app**, but each race's report has been saved already, unless you turned it
off. In the [web version](ESP32-C5-board-and-web-version#the-web-version) the history is still there after reloading
the page.

## What it cannot see

- Interference right under the signal of a pilot who is transmitting.
- Whose signal it is: if someone takes a pinned channel before your pilot goes up, it is taken for your pilot.
- What goggles somewhere else are receiving. The app only measures what reaches the adapter.

The details are in [Pinned channels and race tracking](Channel-analyzer#pinned-channels-and-race-tracking).
