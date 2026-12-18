# MicroCal iTC200: Water-into-Water Test Titration

Before a real sample goes into the instrument, we inject **water into water**. Nothing binds and nothing is diluted, so there should be almost no heat. If you see large or irregular signals, the problem is in the instrument or in the handling (dirt, bubbles, leftover methanol), and it must be fixed first.

> **Our instrument:** the automatic washing functions **do not work**. Do **not** use *Cell and Syringe Wash*, *Cell Water Rinse*, *Cell Buffer Rinse*, *Detergent Soak and Rinse* or *Syringe Wash*. We wash the **cell by hand** with the Hamilton syringe and the **titration syringe** with a workaround (both in step 3). **Syringe Fill** and **Dry Syringe** still work.

**Time:** plan 2 to 2.5 hours. The titration itself takes about 50 minutes after equilibration.

## Safety and handling rules

Read these before you touch the instrument.

- **Never move the plunger with the controls while the syringe is in the cell.**
- **The syringe needle bends easily.** Always lift and lower the pipette straight up and down, and never force it.
- **Only use the glass Hamilton loading syringe for the cells.** Insert it gently, without scraping.
- **Do not over-tighten the Fill Port Adaptor (FPA).** It can damage the titration syringe.
- Methanol (used for washing) is flammable and toxic. No open flames.
- If something looks wrong or you are unsure, **stop and ask**.

## What you need

- Fresh Milli-Q water, about 15 mL, **degassed** and at room temperature
- Methanol, a small volume (50 µL per syringe wash)
- For a dirty cell only: **14% Decon 90** in deionized water, and gloves and eye protection
- Glass Hamilton loading syringe
- About 8 PCR tubes that fit the tube holder
- Pipette and tips
- Lint-free wipes (Kimwipes)
- A waste beaker

## Overview

1. Start the instrument
2. Check the reference cell
3. Wash the sample cell and syringe by hand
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
2. Turn on the iTC200. The **power switch is at the back of the instrument, on the left side**. It must be on **before** you open the software.
3. Then start the software by double-clicking the **MicroCal iTC200** icon on the Windows XP desktop. If you opened it before switching the instrument on, close it and open it again.
4. On the **Instrument Controls** tab, in the ITC control pane, set **Set Point** to **25 °C** and click **Set Jacket Temp**.

## 2. Check the reference cell

First look at the washing module: **Syringe Fill** and **Dry Syringe** need it, so its tubing should be connected and not loose, and the waste bottle not full.

**Reference cell** (the right-hand cell). It holds water and is usually refilled about once a week. If you do not know when it was last filled, refill it now:

1. Put the Hamilton syringe gently into the reference cell until it touches the bottom, and remove all the liquid.
2. Fill the Hamilton syringe with about **300 µL** of degassed Milli-Q. Tap it so that bubbles rise to the top, and push them out.
3. Insert the needle to the bottom, then raise it about **1 mm**. Keep it there.
4. Inject slowly until water spills out of the top of the cell stem.
5. Give a few short, quick spurts to dislodge bubbles.
6. Lift the tip to the cell port (just below the visible part of the port) and remove the excess.
7. Put the reference cell plug back on.

## 3. Wash the sample cell and syringe by hand

### 3A. Sample cell (with the Hamilton syringe)

The **sample cell** is the one that receives the titration syringe.

1. Use the Hamilton syringe to remove all liquid from the sample cell. Discard it into the waste beaker.
2. Fill the Hamilton syringe with about **300 µL** of fresh Milli-Q.
3. Insert the needle gently until it touches the bottom, then raise it about **1 mm**.
4. Inject until water reaches the top of the cell stem, then draw it up and push it back a few times to rinse.
5. Remove all the water, including any left at the cell port, and discard it.
6. Repeat steps 2 to 5 **10 times**.

Do not scrape the cell, and never put methanol in it for this test.

### Detergent wash (if the cell may be dirty)

Use this if the baseline does not behave or a water run fails. The titration syringe must be **out of the cell**, and no run may be in progress. Wear gloves and eye protection.

1. Remove all liquid from the sample cell with the Hamilton syringe.
2. Load the cell with about **300 µL of 14% Decon 90**, filling it in the same way as in step 6.
3. Leave it to soak for about **10 minutes**.
4. Remove the detergent and discard it.
5. Rinse the Hamilton syringe thoroughly with Milli-Q.
6. Rinse the cell with fresh Milli-Q as in step 3A, but **at least 20 times**. No detergent or foam may remain.

(The manual, section 7.1, gives the detergent and a brief soak followed by a water flush. The 10 minutes and 20 rinses are our working values. A 20% Contrad 70 solution is the equivalent.) Do not load detergent into the titration syringe through the instrument; for a dirty syringe, remove it and follow the [syringe detergent cleaning](03_syringe_detergent_cleaning.md).

### 3B. Titration syringe (workaround)

The full protocol, with the reasons, is in [Manual syringe wash](02_manual_syringe_wash.md). In short:

1. Put **100 µL of Milli-Q** in a PCR tube, place it in the tube holder, click **Syringe Fill** and follow the prompts.
2. Move the pipette to the **rest position** and put a Kimwipe under the needle tip.
3. On the *Instrument Controls* tab, in the *Pipette* pane: click **Close Fill Port**, set **Distance** to **40 µL**, click **Dn**.
4. Repeat steps 1 to 3 with fresh Milli-Q.
5. Put **50 µL of methanol** in a PCR tube and load it with **Syringe Fill**. Do not expel it.
6. Click **Dry Syringe** and follow the prompts (about 6 minutes).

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

### If DP does not reach the reference power

Injections should only begin once DP has settled at the set value (the green number), here 10 µcal/s.

- **Before you click Start**, DP may show a different value (we have seen 25). Check that **Reference Power** is 10, then judge DP after starting.
- **DP is moving towards 10:** this is equilibration. Wait 10 to 15 minutes.
- **DP levels off outside 9 to 11, or goes past 10 and keeps rising:** stop the run, take the pipette out of the cell and check:
  1. **Reference cell:** an underfilled cell can give a baseline *above* the reference power. Refill it (step 2).
  2. **Sample cell:** a dirty, underfilled or bubbly cell usually gives a baseline *below* it. Do the detergent wash (step 3), then reload (step 6).
  3. **Pipette:** check that it is fully seated.

A cell can look full and still be dirty or hold a small bubble. If none of this helps, tell your supervisor the DP value and whether it is steady or drifting.

## 9. Clean up

1. Take the pipette out of the cell and move it to the rest position.
2. Wash the **sample cell** by hand (step 3A).
3. Wash and dry the **titration syringe** (step 3B).
4. Fill the sample cell with clean distilled water.
5. If no more experiments are planned, close the software and switch off the instrument (back, left side).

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
| Baseline more than 1 µcal/s **below** the reference power | Sample cell underfilled, dirty, or has a bubble | Wash the cell again (step 3A) and reload it (at least 280 µL in the Hamilton syringe) |
| Baseline **above** the reference power | Reference cell underfilled | Refill the reference cell (step 2) |
| Large peaks | Methanol left in the syringe, or water in cell and syringe not the same | Wash and dry the syringe again (step 3B), use the same Milli-Q for both, check the FPA for damage |
| Uneven peaks, or baseline drifting strongly | Dirty cell | Do the detergent wash (step 3), then repeat the test |

After a fix, **repeat the whole titration**. Only start a real sample after a water run passes.

## Record of your run

Copy this into your lab notebook.

- Date and operator:
- File name:
- Reference cell refilled today (yes / no):
- Cell and syringe washed by hand (yes / no):
- Final baseline (µcal/s):
- Peak size, injections 2 to 19:
- Spikes or drift:
- Pass / fail:
- Comments:

## Reference

MicroCal iTC200 System User Manual (MAN0560): sections 4.2 (software), 5.2 (creating a method), 5.3.7 (dry syringe), 5.4 (loading and running), 6.1 (analysis in Origin), 7.2 (reference cell), 8 (troubleshooting).
