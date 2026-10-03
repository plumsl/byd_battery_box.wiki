🇩🇪 [Deutsche Version](Sensoren-und-Alarme)

# Sensors and Alarms

Entity ids depend on language and area (e.g. `sensor.byd_bms_1_cell_5_voltage` or `sensor.technik_byd_bms_1_…`). The cards find their sensors automatically.

## Device "BYD Battery-Box" (BMU) – every 30 s

| Sensor | Unit | Meaning |
|---|---|---|
| State of charge | % | SOC of the system, integer |
| State of health | % | SOH of the system |
| Voltage | V | Battery voltage |
| Output voltage | V | Voltage at the inverter output (diagnostic) |
| Current | A | Total current, **positive = discharging** |
| Power | W | Output voltage × current, positive = discharging |
| Max / min cell voltage | V | Highest/lowest cell in the system (10 mV resolution) |
| Max / min cell temperature | °C | Warmest/coldest sensor |
| Energy charged / discharged | kWh | Counters since commissioning; suitable for the **Energy dashboard** (battery: energy in / out) |
| Round-trip efficiency | % | Discharged ÷ charged energy since commissioning |
| Status | – | "Normal" or the reported errors; attributes `error_code`, `errors` |
| Remaining energy | kWh | Nominal capacity × SOH × SOC |
| Usable capacity | kWh | Nominal capacity × SOH; attribute `nominal_capacity` |
| Full cycles | – | Discharged energy ÷ nominal capacity |
| Energy last cycle | kWh | Energy discharged between the last two full charges; attributes `depth`, `per_bms` |
| SOC spread between BMS | % | Highest minus lowest BMS SOC (every 5 min) |
| Cell voltage spread (system) | mV | Highest minus lowest cell of all BMS (every 5 min) |
| Inverter, BMS count, P/T version | – | Diagnostic; attributes `application`, `phase` |

## Devices "BYD BMS 1 … n" – every 5 min

| Sensor | Unit | Meaning |
|---|---|---|
| State of charge | % | SOC of this BMS, 0.1 % resolution |
| State of health | % | SOH of this BMS |
| Voltage, current, power | V, A, W | Values of this BMS (positive = discharging) |
| Max / min cell voltage | mV | Attribute `cell` = cell number |
| Cell voltage spread | mV | Highest minus lowest cell |
| Average cell voltage | mV | Mean of the 16 cells |
| Max / min cell temperature | °C | Attribute `sensor` = sensor number |
| Balancing cells | – | Count; attributes `bits` (raw), `cells_experimental` |
| Energy charged / discharged | kWh | Counters of this BMS |
| Status | – | Faults or notes; attributes `status_code`, `flags` (faults), `info` (notes such as "Charge stop: cell voltage high") |
| Cell 1 … 16 voltage | mV | Attributes `bms`, `cell`, `module` (B1/B2) |
| Temperature 1 … 8 | °C | Attributes `bms`, `sensor`, `module` |
| Relative capacity | % | See [Health Card](Health-Card); attributes `source`, `cycles_used`, `lifetime`, `last_cycle`, `last_cycle_depth` |
| Current share | % | Attributes `samples`, `last_sample` |
| Weakest cell | – | Cell number; attributes `score_mv`, `ranking` (top 3), `scores_mv` (all 16), `top_snapshots`, `bottom_snapshots` |
| Internal resistance | mΩ | Experimental; attribute `samples` |

## Alarms (problem sensors)

| Alarm | Device | Turns on when … |
|---|---|---|
| System fault | BMU | the BMU reports an error code ≠ 0 |
| SOC imbalance | BMU | the SOC of the BMS differs by more than the configured limit |
| Cell overvoltage | BMS | the highest cell is above the limit |
| Cell undervoltage | BMS | the lowest cell is below the limit |
| Cell spread high | BMS | the spread is above the limit (at SOC ≥ 95 % the second limit applies) |
| Temperature high / low | BMS | the warmest/coldest sensor crosses the limit |
| BMS fault | BMS | the BMS reports a fault bit (note bits such as the end of charge do not count) |

Every alarm carries the measured values as attributes (e.g. `value`, `cell`, `limit`). An entry also appears under **Settings → Repairs**; it disappears as soon as the value is back in the normal range with some margin (hysteresis).

![Repair issue](https://raw.githubusercontent.com/plumsl/byd_battery_box/main/docs/images/repair-issue.png)

For push notifications, create a normal automation on the "Problem detected" state of these sensors.

## Diagnostics

**Settings → Devices & services → BYD Battery-Box → ⋮ → Download diagnostics** contains all values, the raw frames of the last poll and the state of the health analysis. Please attach it to issues; the IP address is removed automatically.
