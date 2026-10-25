🇩🇪 [Deutsche Version](Live-Karte)

# Live Card

`type: custom:byd-battery-box-card` – the main card. It shows all battery towers side by side, every cell and every temperature sensor, and has a history view for long-term trends.

![Live card](https://raw.githubusercontent.com/plumsl/byd_battery_box/main/docs/images/card-live.png)

Every value can be clicked and opens the history of its sensor. Hovering over (or tapping) a cell or sensor shows a detail line below the card, e.g. "BMS 1 · Cell 5: 3307 mV (−1 mV)".

## Header (whole system)

| Field | Meaning | Source |
|---|---|---|
| **State of charge** | SOC of the system in %, integer, as reported by the BMU to the inverter. | BMU, every 30 s |
| **Power** | Battery power = output voltage × current. Below: **discharging** (> 20 W), **charging** (< −20 W) or **idle**. BMU values lag by 30–60 s, see [Battery Knowledge](Battery-Knowledge#lag-of-the-bmu-values). | BMU |
| **Health** | SOH (state of health) in %, below the number of **full cycles** (discharged energy ÷ nominal capacity). | BMU |
| **Remaining** | Energy currently stored = nominal capacity × SOH × SOC. Below the **usable capacity** (nominal capacity × SOH). | calculated |
| **Status** | **Normal**, number of active **warnings** (red) or **unavailable** if the BMU does not answer. A click opens the first active alarm. | alarms |

## One tower per BMS

Every LVL consists of a BMS (top) and two battery modules with 8 cells each. The card draws them as they stand in the room.

| Element | Meaning |
|---|---|
| **BMS n** | Number of the BMS as addressed by the BMU. A ⚠ in front means an alarm is active for this BMS. |
| **% · A** (top right) | SOC of this BMS with 0.1 % resolution and its current (positive = discharging). |
| **Green bar** | SOC of this BMS. |
| **Spread** | Highest minus lowest cell voltage in mV. |
| **Balancing** | Number of cells the BMS is currently balancing (practically only when full). |
| **Capacity · Share · Ri** | Relative capacity, current share and internal resistance from the [health analysis](Health-Card). |
| **Module B2 · Cells 9–16** | Upper battery module. |
| **Module B1 · Cells 1–8** | Lower battery module. The assignment was derived from measurements; `swap_modules` reverses it. |

### Cells

Each vertical bar is one cell, labelled with its voltage in mV. The **colour shows the deviation from the average of this BMS**:

- Blue: below average
- Green: at average
- Orange: above average

The full colour is reached at ±`scale_mv` (default 15 mV). At medium SOC all cells look almost equally green – normal for LFP. Differences only show up when full or nearly empty (see [Battery Knowledge](Battery-Knowledge#the-flat-voltage-curve)).

A small **triangle** at the top of a cell marks the **weakest cell** of this BMS from the health analysis. A coloured frame marks balancing cells when `show_balancing_cells` is enabled (bit order fixed in 0.3.1 and confirmed on an LVS).

### Temperature sensors

Below each module are four sensors, each between two cells (T1–T4 bottom, T5–T8 top). Colour: blue up to 10 °C, neutral at 25 °C, terracotta from 40 °C. The upper module is usually 1–3 °C warmer – normal, see [Battery Knowledge](Battery-Knowledge#temperatures).

### Legend

Bottom left the colour scale of the cell deviation, bottom right the temperature scale.

## History view

Via the **History** switch at the top right. The charts use Home Assistant's long-term statistics, which are collected from installation onwards – the view fills up over time.

![History view](https://raw.githubusercontent.com/plumsl/byd_battery_box/main/docs/images/card-history.png)

| Chart | Period | What it shows |
|---|---|---|
| **State of health** | 1 year, daily mean | SOH of the system (grey) and every BMS. Changes only in whole percent and very slowly. |
| **Relative capacity per BMS** | 1 year | Whether one module falls behind the others. The most important long-term indicator. |
| **Current share per BMS** | 90 days | Gradual shifts point to connection or internal resistance. |
| **Internal resistance per BMS** | 90 days | Experimental; the trend is what matters. |
| **Cell spread per BMS** | 90 days, daily maximum | If the daily maximum rises over weeks, balancing no longer keeps up. |
| **State of charge per BMS** | 30 days | How differently the BMS estimate their SOC. |
| **Cell deviation (heatmap)** | 30 days | Each row a cell, each column a day. Note: daily means smooth out LFP differences strongly; a row that is permanently a different colour is still conspicuous. |

## Options

See [Installation and Configuration](Installation-and-Configuration#live-card).
