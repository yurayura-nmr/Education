# MicroCal iTC200: Water-into-Water Test Titration

Before a real sample goes into the instrument, we inject **water into water**. Nothing binds and nothing is diluted, so there should be almost no heat. If you see large or irregular signals, the problem is in the instrument or in the handling (dirt, bubbles, leftover methanol), and it must be fixed first.

**Time:** plan about 2 hours. The titration itself takes about 50 minutes after equilibration.

## Safety and handling rules

Read these before you touch the instrument.

- **Never move the plunger with the controls while the syringe is in the cell.**
- **The syringe needle bends easily.** Always lift and lower the pipette straight up and down, and never force it.
- **Only use the glass Hamilton loading syringe for the cells.** Insert it gently, without scraping.
- **Do not over-tighten the Fill Port Adaptor (FPA).** It can damage the titration syringe.
- Methanol (used for washing) is flammable and toxic. No open flames.
- If something looks wrong or you are unsure, **stop and ask**.

## What you need

- Fresh Milli-Q water, about 5 mL, **degassed** and at room temperature
- Glass Hamilton loading syringe
- 2 microcentrifuge or PCR tubes that fit the tube holder
- Pipette and tips
- Lint-free wipes (Kimwipes)
- A waste beaker

## Overview

1. Start the instrument
2. Check the reference cell and the washing module
3. Clean the sample cell and syringe
4. Enter the method
5. Fill the titration syringe
6. Fill the sample cell
7. Insert the pipette and start
8. Watch the run
9. Clean up
10. Judge the result

---

## 1. Start the instrument

1. Start the computer (our instrument PC runs **Windows XP**).
2. Turn on the iTC200 with the **power switch at the back**.
3. Start the software by double-clicking the **MicroCal iTC200** icon on the desktop.
4. On the **Instrument Controls** tab, in the ITC control pane, set **Set Point** to **25 °C** and click **Set Jacket Temp**.

## 2. Check the reference cell and the washing module

**Washing module**

- The water and methanol bottles have enough liquid.
- The waste bottle is not full.
- Tubing is connected and not loose.

**Reference cell** (the right-hand cell). It holds water and is usually refilled about once a week. If you do not know when it was last filled, refill it now:

1. Put the Hamilton syringe gently into the reference cell until it touches the bottom, and remove all the liquid.
2. Fill the Hamilton syringe with about **300 µL** of degassed Milli-Q. Tap it so that bubbles rise to the top, and push them out.
3. Insert the needle to the bottom, then raise it about **1 mm**. Keep it there.
4. Inject slowly until water spills out of the top of the cell stem.
5. Give a few short, quick spurts to dislodge bubbles.
6. Lift the tip to the cell port (just below the visible part of the port) and remove the excess.
7. Put the reference cell plug back on.

## 3. Clean the sample cell and syringe

The **sample cell** is the one that receives the titration syringe.

- **If the automatic wash works:** insert the cell cleaning module into the sample cell, place the pipette in the wash/dry station, click **Cell and Syringe Wash** on the *Instrument Controls* tab, and follow the prompts (about 10 minutes). It washes the cell, then rinses and dries the syringe.
- **If the syringe wash does not work** (for example, nothing arrives in the waste): rinse the cell with **Cell Water Rinse (Long)** and wash the syringe by hand, following [Manual syringe wash](02_manual_syringe_wash.md).

The syringe must be **completely dry** at the end. Leftover methanol gives large heats in this test.

## 4. Enter the method

Open the **Advanced Experimental Design** tab. These values are the example method from the manufacturer's manual.

**Experiment parameters**

| Parameter | Value |
|---|---|
| Total # Injections | 19 |
| Cell Temperature | 25 °C |
| Reference Power | 10 µcal/s |
| Initial Delay | 60 s |
| Syringe Concentration | 0 mM |
| Cell Concentration | 0 mM |
| Stirring Speed | 1000 rpm |
| Feedback Mode / Gain | High |

**Injections** (select all, *Edit Mode: All Same*)

| Parameter | Value |
|---|---|
| Volume | 2 µL |
| Duration | 4 s |
| Spacing | 150 s |
| Filter Period | 5 s |

**First injection only:** select injection 1, set *Edit Mode* to **Unique**, then set **Volume 0.4 µL** and **Duration 0.8 s**. The first injection is usually unreliable (liquid diffuses at the needle tip during equilibration), so we make it small and ignore it.

Click **Save As** and save the method as `water_water`.

## 5. Fill the titration syringe

1. Pipette about **100 µL** of degassed Milli-Q into a tube.
2. Put the tube in the **tube holder**. It must sit at the bottom, with the lid in its slot.
3. On the *Instrument Controls* tab, click **Syringe Fill** and **follow the on-screen prompts**. They tell you when to move the pipette and when to connect the FPA.
4. Check for air bubbles. If you suspect one, and while the needle is still in the water, click **Purge->Refill**.

## 6. Fill the sample cell

This is the step where most mistakes happen. Go slowly.

1. Use the Hamilton syringe to remove all liquid left in the **sample cell**.
2. Fill the Hamilton syringe with about **300 µL** of degassed Milli-Q.
3. Tap the glass gently and push out all bubbles through the needle.
4. Insert the needle until it gently touches the bottom, then raise it about **1 mm**.
5. Inject **slowly** until water spills out of the top of the cell stem.
6. Finish with a few short, abrupt spurts to dislodge bubbles.
7. Lift the tip to where the cell stem meets the cell port and remove the excess water.

## 7. Insert the pipette and start

1. Check that the **FPA is disconnected** from the pipette and secured on the wash station.
2. Check the needle: straight, with no drop hanging that contains a bubble.
3. Move the pipette into the sample cell. **Seat it firmly.**
4. Check the parameters on the *Advanced Experimental Design* tab once more.
5. Enter the file name, for example `ww1214a`. Do not use spaces, hyphens or periods in the name.
6. Click **Start**.

## 8. Watch the run

Open the **Real Time Plot** tab. The software first equilibrates the temperature and the baseline, then starts injecting. **Do not bump the instrument or open anything while it runs.**

What you want to see:

- The baseline (DP) settles **close to the reference power** (10 µcal/s, within about 1 µcal/s).
- The baseline is flat, with no steady drift and no spikes.
- One small peak every 150 s. After the first one, all peaks look alike.

Use **Zoom ±0.5** or **Zoom ±0.05** to look closely. If the baseline is far off or DP approaches zero, call your supervisor before continuing.

## 9. Clean up

1. Take the pipette out of the cell, move it to the park position and attach the FPA.
2. Seat the pipette firmly in the **wash/dry station**.
3. Insert the cell cleaning module into the sample cell and push down until firmly seated.
4. Click **Cell and Syringe Wash** and follow the prompts. (If the syringe wash is broken, do as in step 3 of this tutorial.)
5. Remove the cleaning module and disconnect the FPA.
6. Fill the sample cell with clean distilled water.
7. If no more experiments are planned, close the software and switch off the instrument at the back.

## 10. Judge the result

Open the data: double-click **MicroCal Analysis Launcher** on the desktop, choose **ITC200**, click **Read Data**, select your `.itc` file, click **Add File(s)**, then **OK**. Look at the **RawITC** window (in the *Window* menu). Because we entered concentrations of 0, the values "per mole" are meaningless here: judge the raw trace only.

| Check | Pass |
|---|---|
| Baseline position | Within about 1 µcal/s of the reference power |
| Baseline shape | Flat, no steady drift |
| Peaks (ignore the first) | Very small, all about the same size |
| Noise between peaks | Quiet, no sudden spikes |

The manual gives no exact limit for the peak size. Show the trace to your supervisor and **keep it**: it is the reference to compare with next time.

### If it does not pass

| What you see | Likely cause | What to do |
|---|---|---|
| Sharp spikes | Air bubbles in the cell | Degas the water, reload the cell carefully |
| Baseline more than 1 µcal/s **below** the reference power | Sample cell underfilled, dirty, or has a bubble | Clean and reload the cell (at least 280 µL in the Hamilton syringe) |
| Baseline **above** the reference power | Reference cell underfilled | Refill the reference cell (step 2) |
| Large peaks | Methanol left in the syringe, or water in cell and syringe not the same | Dry the syringe again, use the same Milli-Q for both, check the FPA for damage |
| Uneven peaks, or baseline drifting strongly | Dirty cell | Run **Detergent Soak and Rinse (Long)** (about 40 min, ask first), then repeat the test |

After a fix, **repeat the whole titration**. Only start a real sample after a water run passes.

## Record of your run

Copy this into your lab notebook.

- Date and operator:
- File name:
- Reference cell refilled today (yes / no):
- Wash used (automatic / manual):
- Final baseline (µcal/s):
- Peak size, injections 2 to 19:
- Spikes or drift:
- Pass / fail:
- Comments:

## Reference

MicroCal iTC200 System User Manual (MAN0560): sections 4.2 (software), 5.2 (creating a method), 5.3 (cleaning), 5.4 (loading and running), 6.1 (analysis in Origin), 7.2 (reference cell), 8 (troubleshooting).
