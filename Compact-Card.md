🇩🇪 [Deutsche Version](Kompaktkarte)

# Compact Card

`type: custom:byd-battery-compact-card` – the most important values in a small space, made for smartphones. **Tapping opens the full live card as a popup.**

![Compact card](https://raw.githubusercontent.com/plumsl/byd_battery_box/main/docs/images/compact-card.png)

| Element | Meaning |
|---|---|
| **Ring** | SOC of the system. Colour: green from 40 %, yellow 20–40 %, red below 20 %. |
| **Power** | Absolute battery power in W, below **charging / discharging / idle** (threshold 50 W). |
| **Remaining time** | "empty in …" when discharging = (remaining energy − reserve) ÷ power; "full in …" when charging = (usable capacity − remaining energy) ÷ power. The reserve comes from `reserve_soc`. It is a snapshot assuming constant power. |
| **Dot per BMS** | Traffic light from the [health assessment](Health-Card#assessment-rules-traffic-light) and active alarms. Long press / hover shows the text. |
| **BMS n · %** | SOC of this BMS. |
| **Strip** | The 16 cells of the BMS in the deviation colours (as in the live card), cell 1 on the left. |

## Popup

![Popup](https://raw.githubusercontent.com/plumsl/byd_battery_box/main/docs/images/compact-popup.png)

Close with ✕, by tapping next to the card or with Esc. Tapping a cell in the popup closes it and opens the history of that cell.

## Faster power sensor

The BMU reports current and power with a 30–60 s delay. If the inverter has its own **signed** battery power sensor, it can be set as `power_entity`. Expected: positive = discharging. If it is the other way round, set `power_invert: true`.

If the inverter reports charging and discharging as two separate sensors (e.g. SMA Sunny Island), create a template helper: **Settings → Devices & services → Helpers → Create helper → Template → Template sensor**, unit W, state:

```jinja
{{ states('sensor.sunnyisland_battery_power_discharge_total') | float(0)
 - states('sensor.sunnyisland_battery_power_charge_total') | float(0) }}
```

## Options

See [Installation and Configuration](Installation-and-Configuration#compact-card).
