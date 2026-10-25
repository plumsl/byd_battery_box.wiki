🇩🇪 [Deutsche Version](Zustandskarte)

# Health Card

`type: custom:byd-battery-health-card` – assesses the condition of every module and summarises it as a traffic light and plain text.

![Health card](https://raw.githubusercontent.com/plumsl/byd_battery_box/main/docs/images/health-card.png)

## Header

| Field | Meaning |
|---|---|
| **Traffic light** (top right) | Worst assessment of all BMS. |
| **Health (SOH)** | SOH of the BMU in %. |
| **Full cycles** | Energy discharged since commissioning ÷ nominal capacity. 1 full cycle = the whole nominal capacity discharged once, regardless of how many partial discharges. |
| **Usable capacity** | Nominal capacity × SOH, below the nominal capacity (nominal capacity per module × number of BMS, configurable: LVL 15.36 kWh, LVS 4.0 kWh). |
| **Last cycle** | Energy discharged between the last two full charges and how deep the battery was discharged. |

## One block per BMS

| Element | Meaning |
|---|---|
| **Traffic light and text** | Assessment according to the rules below, e.g. "Capacity 2.8 % below average." |
| **Relative capacity** | Capacity of this module compared with the average of all modules (100 %). The bar ranges from 90 to 110 %, the centre is the average. Below it the data basis: "from n full cycles" or – until 3 cycles have been measured – "from lifetime counters". |
| **Capacity trend** | Relative capacity over 90 days (dashed: 100 %). |
| **Current share** | Share of this module in the total current, averaged over about 2 days. Next to it the **expected** share = relative capacity ÷ number of modules. |
| **Internal resistance** | Experimental estimate in mΩ; until there is enough data: "collecting data (n of 5 load steps)". |
| **Weakest cell** | The cell that rises first at the end of charge and drops first in a deep discharge, with its deviation in mV. Before that: "collecting data (n of 3 full charges)". |

How the values are determined and how to read them is explained in [Battery Knowledge](Battery-Knowledge#health-analysis-how-the-values-are-determined).

## Assessment rules (traffic light)

| Criterion | 🟢 | 🟡 warning | 🔴 problem |
|---|---|---|---|
| Relative capacity | ±3 % | ±3–6 % | more than ±6 % |
| Current share below expected share (from 100 samples) | < 2 points | 2–4 points | > 4 points |
| Internal resistance above the average of the other modules | < 20 % | 20–50 % | > 50 % |
| Deviation of the weakest cell | ≤ 15 mV | 15–30 mV | > 30 mV |
| Capacity trend over 90 days (from 14 days of data) | > −1.5 points | −1.5 to −3 | < −3 points |
| Active alarm of the BMS | – | – | always red |

The assessment is guidance, not a manufacturer diagnosis. Yellow means "keep an eye on it", not "defective".

## How quickly the card fills up

| Value | Needs | Typical |
|---|---|---|
| Relative capacity (from cycles) | 3 full-charge cycles at least 20 % deep | 3–5 days |
| Current share (assessment) | 100 samples with > 15 A total current | 1–2 days |
| Internal resistance | 5 load steps > 8 A per module at SOC 25–85 % | 1–3 days |
| Weakest cell | 3 snapshots at SOC ≥ 98 % (top) or ≤ 25 % (bottom) | 3 days (top); bottom only with deep discharges |
| Capacity trend | 14 days | 2 weeks |

The analysis is stored and survives restarts.

## Options

`title` and, with several battery systems, `device_id`.
