🇩🇪 [Deutsche Version](Fehlerbehebung)

# Troubleshooting

### The cards do not appear under "Add card" / "Custom element doesn't exist"

1. Was Home Assistant restarted after installation or update?
2. Reload the browser with **Ctrl + F5**. In the companion app: Settings → Companion app → Troubleshooting → **Reset frontend cache**.
3. Under **Settings → Dashboards → ⋮ → Resources** there must be `/byd_battery_box/byd-battery-box-card.js?v=<version>` as a JavaScript module. The integration adds it itself; for dashboards in YAML mode the resource has to be added manually.
4. Look for "Could not register the dashboard card" in the log.

### Sensors are briefly "unavailable"

The BMU accepts only one connection at a time. While Be Connect is connected, polls fail. This is intended: instead of stale values the integration shows "unavailable". After closing Be Connect everything continues by itself.

### Setup reports "Cannot connect to the battery"

Check the IP address of the BMU (shown in Be Connect), port 8080, close Be Connect, remove old BYD integrations (e.g. `byd_hvs`).

### The modules are swapped in the drawing

The assignment "cells 1–8 at the bottom" was derived from measurements. `swap_modules: true` (card editor: "Swap upper/lower module") reverses it.

### The health card shows "collecting data"

Normal after installation. How long it takes is listed under [Health Card](Health-Card#how-quickly-the-card-fills-up).

### Images in README or wiki are not shown

The images are hosted on `raw.githubusercontent.com`. Some DNS or ad filters (Pi-hole, AdGuard, router parental controls) block this address. Test: open the page via mobile data. It does not affect the integration.

### A "BMS fault" alarm when the battery is full

Up to version 0.3.0-beta.2 the normal end-of-charge bit was wrongly reported as "Cell overvoltage". From 0.3.0-beta.3 it is a note, not an alarm. See [Battery Knowledge](Battery-Knowledge#end-of-charge-and-the-charge-stop-status).

### Remaining energy, capacity or full cycles are wrong (LVS)

The BMU reports LVL and LVS the same way. Under Configure → step 1 set the **nominal capacity per module** to 4.0 kWh (LVS 4.0).

### Reporting a bug

Open an issue on GitHub and attach the **diagnostics** (Settings → Devices & services → BYD Battery-Box → ⋮ → Download diagnostics). For protocol analysis set `custom_components.byd_battery_box: debug` in the logger.
