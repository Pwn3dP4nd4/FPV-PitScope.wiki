# Track a race

***English** · [Español](Seguir-una-carrera)*

**Race tracking** watches your pilots' channels while they fly. It tells you whether a problem comes from the channel
and whether a move is worthwhile. While it runs **there is no video in the app**, because the adapter is measuring.

![The Race tab in demo mode, suggesting a move for two pilots](img/race-en.png)

*Simulated data. The demo adds two other VTXs (video transmitters on drones) transmitting near R3 and R6.*

## Before the race

1. [Choose the channels](Choose-channels) and hand them out.
2. **Pin each pilot's channel**, with the right system (analog or HDZero). Only pinned channels are tracked.
3. Leave the adapter still, somewhere it receives every signal well.

## Start and stop

Open the **Race** tab and choose one of these:

- **Automatic:** press **Start when the pilots are up**. If the analysis is stopped, this starts it. Tracking begins
  once the chosen number of **Pilots** are transmitting on their pinned channels. *all* means one per pinned channel.
  To cancel, press the button again.
- **By hand:** press **Start analysis** and tick **Race tracking** at the start of the race.

With **Stop when all have landed**, tracking ends when no pinned pilot has been seen for about a minute and a half. A
VTX that stays on keeps it running. You can also untick **Race tracking**; the analysis goes on until you press
**Stop**.

## What to do with each recommendation

The first 10 sweeps are used to learn what each channel is like. After that, look at the **Recommendation** column:

| Recommendation | What to do |
|---|---|
| **OK** | Nothing |
| **→ F3 (5780 MHz, +19 dB)** | Its channel has a problem and another free one is clearly better. The dB value is the estimated gain. See [how to move it](#move-a-pilot-to-another-channel) |
| **No better free channel** | Moving does not help right now. After the race, unpin a channel or add bands |
| **Weak video: not the channel** | Check the antennas, the drone's VTX power and the distance |

Hover over the recommendation to see the cause. The other columns show the data behind it:

| Column | What it measures |
|---|---|
| **SNR (median / low)** | The usual signal, and the signal in the worst moments |
| **Dropouts** | Sweeps in which the pilot was not seen, not counting take-off and landing |
| **Intruders** | Share of the sweeps with someone else's signal on top |
| **Interference** | Level on its channel, not counting the pilot's own signal |
| **Quality** | Estimate of the video: higher is better. The worst one is highlighted |

## Move a pilot to another channel

**Apply does not change the channel of the drone's VTX.** It only updates the channel pinned in the app.

1. Tell the pilot. They should change channel **on the ground**, when it is safe and the organiser allows it, after
   checking that nobody is using the new channel.
2. Press **Apply** or **Apply all**. To apply only one move, right-click its row. If the app says the others must be
   applied first, follow that order.
3. Tracking for that pilot starts again on the new channel. The others keep their data.

Do not pin or unpin channels by hand during the race, because that restarts tracking.

## Review the history

![The History tab in demo mode, by pilot](img/history-en.png)

*Simulated data from demo mode.*

The **History** tab keeps the warnings and changes from every race, with a summary of each one when it stops:

- **By pilot** puts whoever had the most trouble first. Their events are grouped into serious, warnings, channel
  changes and information.
- **Timeline** shows them in order.

**Copy** puts them on the clipboard and **Save...** creates a CSV or text file. **The history is lost when you close
the app**: save it first if you need it.

## What it cannot see

- Interference right under the signal of a pilot who is transmitting.
- Whose signal it is: if someone takes a pinned channel before your pilot goes up, it is taken for your pilot.
- What goggles somewhere else are receiving. The app only measures what reaches the adapter.

The details are in [Pinned channels and race tracking](Channel-analyzer#pinned-channels-and-race-tracking).
