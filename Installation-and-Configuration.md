🇩🇪 [Deutsche Version](Installation-und-Konfiguration)

# Installation and Configuration

## Requirements

- BYD Battery-Box Premium **LVL** with the BMU on the local network (tested: 3 × LVL 15.4, BMU V1.35, BMS V1.17, SMA Sunny Island).
- Home Assistant **2025.1** or newer, HACS.
- The BMU accepts **only one TCP connection at a time**. Be Connect and other BYD integrations (e.g. `byd_hvs`) must not poll in parallel.

## Installation via HACS

1. HACS → ⋮ → **Custom repositories** → `https://github.com/plumsl/byd_battery_box`, type **Integration**.
2. Download **BYD Battery-Box**, restart Home Assistant.
3. **Settings → Devices & services → Add integration → BYD Battery-Box**.
4. Enter the IP address of the BMU (keep port 8080). The first setup takes about 15 seconds because every BMS is read completely.
5. Reload the browser once with **Ctrl + F5**. The three cards are then available under "Add card".

The integration creates a device **BYD Battery-Box** (BMU) and one device **BYD BMS 1 … n** per BMS, linked to the BMU.

## Integration options

**Settings → Devices & services → BYD Battery-Box → Configure.** The dialog has two steps; changes apply immediately without a restart.

![Polling intervals](https://raw.githubusercontent.com/plumsl/byd_battery_box/main/docs/images/options-intervals.png)

### Step 1: Polling and battery

| Option | Default | Range | Meaning |
|---|---|---|---|
| Overview interval | 30 s | 10–600 s | SOC, current, power and energy counters of the BMU. One small request. |
| Cell data interval | 300 s | 60–3600 s | Cell voltages, temperatures and details of every BMS. One cycle takes about 5 s per BMS; Be Connect cannot connect meanwhile. |
| Nominal capacity per module | 15.36 kWh | 1–30 kWh | Energy of one module (one BMS). **LVL 15.4: 15.36 kWh, LVS 4.0: 4.0 kWh.** The BMU reports LVL and LVS with the same type code, so LVS must be set here. Affects remaining energy, usable capacity and full cycles; below 8 kWh the devices are named "LVS". (from 0.3.1) |

Intervals below 10 s / 60 s are blocked: the BMU itself updates its values with a delay (see [Battery Knowledge](Battery-Knowledge#lag-of-the-bmu-values)), faster polling only adds load.

### Step 2: Alarm thresholds

![Alarm thresholds](https://raw.githubusercontent.com/plumsl/byd_battery_box/main/docs/images/options-alarms.png)

| Option | Default | Range | The alarm turns on when … | Reset (hysteresis) |
|---|---|---|---|---|
| Cell voltage high | 3600 mV | 3400–3700 | the highest cell of a BMS is above | 20 mV below |
| Cell voltage low | 2900 mV | 2500–3200 | the lowest cell is below | 20 mV above |
| Cell spread (normal) | 50 mV | 10–300 | highest minus lowest cell is above (SOC < 95 %) | 5 mV below |
| Cell spread (battery full) | 150 mV | 20–400 | as above, but at SOC ≥ 95 % | 5 mV below |
| Temperature high | 45 °C | 30–60 | the warmest sensor is above | 2 °C below |
| Temperature low | 5 °C | −10–20 | the coldest sensor is below | 2 °C above |
| SOC difference between BMS | 10 % | 2–50 | the SOC of the BMS differs by more | 2 % below |

Why two spread limits? LFP cells naturally drift apart when full, before balancing evens them out. A single limit would raise false alarms on every full charge. Details: [Battery Knowledge](Battery-Knowledge#cell-spread).

Active alarms appear as problem sensors and under **Settings → Repairs** and clear themselves. See [Sensors and Alarms](Sensors-and-Alarms).

## Card options

Every option is available in the visual card editor. Overview in YAML:

### Live card

```yaml
type: custom:byd-battery-box-card
title: Battery storage         # optional
scale_mv: 15                   # deviation (mV) that reaches the full colour (2–100)
swap_modules: false            # draw B1 (cells 1–8) at the top instead of the bottom
show_header: true              # header with Live/History switch
show_balancing_cells: false    # mark balancing cells (experimental)
colors:
  low: "#378ADD"               # cell below average
  mid: "#5DCAA5"               # cell at average
  high: "#EF9F27"              # cell above average
  balancing: "#E24B4A"         # frame of balancing cells
  cold: "#378ADD"              # temperature 10 °C and below
  normal: "#E3E1D9"            # temperature 25 °C
  warm: "#D85A30"              # temperature 40 °C and above
```

![Card editor](https://raw.githubusercontent.com/plumsl/byd_battery_box/main/docs/images/card-editor.png)

### Health card

```yaml
type: custom:byd-battery-health-card
title: Battery health          # optional
```

### Compact card

```yaml
type: custom:byd-battery-compact-card
power_entity: sensor.battery_power   # optional: faster signed power sensor
power_invert: false            # true if this sensor is negative when discharging
reserve_soc: 10                # discharge limit used for "empty in …" (%)
scale_mv: 15                   # as for the live card
colors: { ... }                # as for the live card
popup_card:                    # options of the full card in the popup (optional)
  swap_modules: false
```

### Several battery systems

With more than one BMU, every card selects its system with `device_id: <device id of the BMU>`. The device id is shown in the address bar when opening the device under Settings → Devices.

## Example dashboard

A complete dashboard page is in [`examples/dashboard.yaml`](https://github.com/plumsl/byd_battery_box/blob/main/examples/dashboard.yaml): create a dashboard → ⋮ → Edit → ⋮ → Raw configuration editor → paste.
