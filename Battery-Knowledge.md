🇩🇪 [Deutsche Version](Batteriewissen)

# Battery Knowledge

This page explains how a Battery-Box LVL is built, which values are normal and how to read conspicuous values. The examples come from a real system with three LVL 15.4 (in operation since 08/2023).

> ⚠️ Not manufacturer documentation. For real faults or warranty questions contact your installer or BYD. Work on battery terminals and cables only by qualified electricians – even at 51 V very high currents flow.

## Structure of the LVL

| Level | Task |
|---|---|
| **BMU** (battery management unit) | Central control, one per system. Talks to the inverter and combines all BMS. The integration connects to it. |
| **BMS** (battery management system) | One per LVL tower, at the top. Measures 16 cell voltages and 8 temperatures and controls balancing. |
| **Battery modules B1 and B2** | Two per tower, stacked, each with 8 LFP cells in series. Together 16 cells in series = 51.2 V nominal, 15.36 kWh. |

**LVS:** In a Battery-Box LVS every LVS 4.0 module is its own BMS with 16 cells and 4.0 kWh. The integration works the same; set the nominal capacity per module to 4.0 kWh in the options.

Several towers are connected **in parallel**: they always have the same voltage and share the current. The [health analysis](#health-analysis-how-the-values-are-determined) is based on this.

## LFP cells

The LVL uses lithium iron phosphate (LFP). Typical values (approximate, depending on load and temperature):

| Condition | Cell voltage |
|---|---|
| Nominal voltage | 3.20 V |
| At rest at 20–90 % SOC | 3.25–3.35 V (very flat) |
| End of charge | 3.45–3.55 V |
| Absolute upper limit | 3.65 V |
| Nearly empty | below 3.10 V, then drops steeply |

### The flat voltage curve

Between about 20 and 90 % SOC the voltage of an LFP cell hardly changes. Consequences:

- **In the middle all cells look the same.** Differences of 1–5 mV are normal there (example: SOC 94 %, all cells 3318–3320 mV; SOC 25 %, 3255–3262 mV).
- **Differences only show at the ends.** A cell with slightly less capacity reaches the end of charge first and rises there, and it is the first to run empty at the bottom.
- **SOC cannot be read from the voltage.** The BMS counts the charge (coulomb counting) and recalibrates on every full charge.

## Cell spread

Spread = highest minus lowest cell voltage of a BMS.

| Situation | Typical | Conspicuous |
|---|---|---|
| SOC 20–90 %, at rest or low load | 1–10 mV | permanently > 30 mV |
| End of charge, battery full | 20–60 mV, balancing active | rising over weeks, > 150 mV |
| Nearly empty | 10–40 mV | > 100 mV |

**Balancing:** at the end of charge the BMS bleeds the highest cells through small resistors until they line up with the others. It is therefore normal that "balancing cells" is > 0 only when full. If the spread at full charge rises over weeks, balancing no longer keeps up – a sign of a weakening cell.

## End of charge and the "Charge stop" status

![End of charge](https://raw.githubusercontent.com/plumsl/byd_battery_box/main/docs/images/charge-end-en.png)

Real measurements from 2026-10-01: when charging with up to 138 A, the highest cell rises steeply just before 100 % SOC. At about **3.50 V** the BMS stops charging (current → 0) and sets its status bit 2 (orange background). The cells then relax slowly; the bit stays set until discharging starts again.

The integration shows this state as the note **"Charge stop: cell voltage high"**. It is **not a fault** but the normal end of every full charge. Only above **3.60 V** (adjustable) does the "Cell overvoltage" alarm turn on.

## Temperatures

- **Comfort zone:** 15–30 °C. In the cold the usable power drops; charging LFP below 0 °C is generally not permitted and is limited by the BMS.
- **Upper module warmer:** T5–T8 (module B2) are typically 1–3 °C above T1–T4 (B1), because heat rises and the BMS sits on top. Example: B1 26–27 °C, B2 28–29 °C.
- **Conspicuous** is a single sensor that permanently deviates by several degrees from its neighbours. That can be a cell with higher resistance warming up more under load – or a sensor problem.

## SOC and SOH

- **SOC** is an estimate of the BMS (charge counting). The BMS of one system show slightly different values during a cycle (example: 27.4 / 26.0 / 26.5 %) and align again on full charge. Differences of a few percent are normal.
- **SOH** is the manufacturer's estimate of the remaining capacity, in whole percent only. It changes very slowly; a step of 1 % is not an event.
- **Full cycles:** with 15.36 kWh per tower, 1 full cycle equals 46.1 kWh discharged with three towers (2 × LVS 4.0: 8 kWh). It is based on the configured nominal capacity per module.
- **Efficiency:** discharged ÷ charged energy, measured on the battery side. About 90–92 % for charging and discharging together is normal (example system: 91 %).

## Lag of the BMU values

![Lag](https://raw.githubusercontent.com/plumsl/byd_battery_box/main/docs/images/bmu-lag-en.png)

Current and power of the BMU react to load changes with a delay of about 30–60 s. In the example, consumption briefly rose to 50 A at 19:40, while the BMU kept reporting 25 A. This does not matter for cell values, SOC and counters; for a second-accurate power display the inverter is the better source (see [Compact Card](Compact-Card#faster-power-sensor)).

**Sign:** in this integration positive current/power always means **discharging**.

## Health analysis: how the values are determined

### Relative capacity

Modules connected in parallel always have the same voltage. Between two full charges every module therefore runs through the same voltage window, and **the energy it delivers is proportional to its actual capacity** – independent of the BMS' SOC estimate. The integration compares the energy counters of the BMS over the last 10 full cycles (at least 20 % deep). 100 % = average of the modules.

Until 3 cycles have been measured it uses the energy counters since commissioning. These are meaningful if all modules were installed at the same time.

![Relative capacity](https://raw.githubusercontent.com/plumsl/byd_battery_box/main/docs/images/relative-capacity-en.png)

Example system: since 08/2023, BMS 1 has delivered **and** absorbed about 4.5 % less energy than BMS 2 – both counters independently show the same. Module 1 therefore has slightly less usable capacity (axis starts at 94 %).

### Current share

Share of one module in the total current, averaged over about 2 days (the share shifts with SOC within a cycle). It depends on capacity **and** resistance. If it stays below the capacity share, current preferably bypasses this module – typical for a higher contact resistance at terminals or cables.

### Internal resistance (experimental)

If the current jumps between two measurements (e.g. a heat pump starts), the voltage changes by ΔU = R × ΔI. The integration evaluates such steps at SOC 25–85 % and takes the median. The value includes cables and terminals and is only rough as an absolute number; **what matters is the comparison between modules and the trend**.

### Weakest cell

For every snapshot at SOC ≥ 98 % (end of charge) and ≤ 25 % (deep discharge), the deviation of each cell from the mean is averaged. A cell with less capacity is high at the top **and** low at the bottom; its score is "top minus bottom". In systems that rarely discharge below 25 %, the assessment is initially based on the end of charge only.

## Interpretation: what does it mean if …

### … one module has a clearly lower relative capacity?

Two explanations, distinguished by the **trend**:

| Course | Likely cause | What to do |
|---|---|---|
| Gap stays the same for months (e.g. constantly 97 %) | Manufacturing spread of the cells, different production batches | Nothing. A few percent are normal. |
| Gap grows slowly | This module ages faster (weaker cell, higher temperature, higher resistance) | Check current share, internal resistance, temperatures and weakest cell of this module. With more than 6 % deviation or a continuing drop, inform your installer. |
| Sudden jump | Replacement, firmware update, measurement error | Download diagnostics, check the time. |

### … the current share stays below the expected share?

The module receives less current than its capacity suggests. Most common cause: **higher contact resistance** at terminals, cable lugs or fuses. Hints: higher internal resistance of this module, warmer sensors under load. A loose connection can be fixed with the prescribed torque – **only by a qualified electrician with the system switched off**.

### … one cell rises at every full charge?

This cell has slightly less capacity than its neighbours. As long as balancing evens it out (the spread falls again after the end of charge) this is uncritical. If its deviation grows over weeks or it reaches 3.60 V, inform your installer – the BMS then limits charging of the whole tower by this one cell.

### … the spread is large in the middle (SOC 30–80 %)?

In this range it is normally 1–10 mV. Permanently above 30 mV without load points to a problem cell or a measurement issue. Watch the conditions: under high load, resistances temporarily increase the spread.

### … the BMS show different SOC values?

Normal up to a few percent. A module with slightly less capacity delivers less current, so its BMS counts down more slowly and shows a **higher** SOC in the middle of a cycle – the values align again on full charge. Permanently more than 10 % ("SOC imbalance" alarm) is conspicuous.

### … a temperature sensor deviates?

A single sensor permanently several degrees above its neighbours: the cell or connection in this area warms up more – watch it under load. A single sensor with implausible values (e.g. −40 °C or jumping): probably a sensor problem.

### … the "Charge stop" status bit is set?

Normal at the end of every full charge, see [above](#end-of-charge-and-the-charge-stop-status).

### … power or current differ from the inverter?

Usually the [lag of the BMU](#lag-of-the-bmu-values). Permanent deviations of more than a few percent at constant load are unusual.
