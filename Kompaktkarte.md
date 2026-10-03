🇬🇧 [English version](Compact-Card)

# Kompaktkarte

`type: custom:byd-battery-compact-card` – die wichtigsten Werte auf kleinem Raum, gedacht fürs Smartphone. **Antippen öffnet die große Live-Karte als Popup.**

![Kompaktkarte](https://raw.githubusercontent.com/plumsl/byd_battery_box/main/docs/images/compact-card.png)

| Element | Bedeutung |
|---|---|
| **Ring** | SOC des Systems. Farbe: grün ab 40 %, gelb 20–40 %, rot unter 20 %. |
| **Leistung** | Betrag der Batterieleistung in W, darunter **lädt / entlädt / Ruhe** (Schwelle 50 W). |
| **Restlaufzeit** | „leer in …“ beim Entladen = (Restenergie − Reserve) ÷ Leistung; „voll in …“ beim Laden = (nutzbare Kapazität − Restenergie) ÷ Leistung. Die Reserve ergibt sich aus `reserve_soc`. Es ist eine Momentaufnahme bei gleichbleibender Leistung. |
| **Punkt je BMS** | Ampel aus der [Zustandsbewertung](Zustandskarte#bewertungsregeln-ampel) und aktiven Alarmen. Langes Drücken bzw. Mausüber zeigt den Klartext. |
| **BMS n · %** | SOC dieses BMS. |
| **Streifen** | Die 16 Zellen des BMS in den Farben der Zellabweichung (wie in der Live-Karte), links Zelle 1. |

## Popup

![Popup](https://raw.githubusercontent.com/plumsl/byd_battery_box/main/docs/images/compact-popup.png)

Schließen mit ✕, Tippen neben die Karte oder Esc. Ein Tipp auf eine Zelle im Popup schließt es und öffnet den Verlauf dieser Zelle.

## Schnellerer Leistungssensor

Die BMU meldet Strom und Leistung mit 30–60 s Verzögerung. Hat der Wechselrichter einen eigenen Batterieleistungs-Sensor **mit Vorzeichen**, kann er als `power_entity` eingetragen werden. Erwartet wird: positiv = Entladen. Ist es umgekehrt, `power_invert: true` setzen.

Liefert der Wechselrichter Laden und Entladen als zwei getrennte Sensoren (z. B. SMA Sunny Island), legt man einen Template-Hilfssensor an: **Einstellungen → Geräte & Dienste → Helfer → Helfer erstellen → Template → Template-Sensor**, Einheit W, Zustand:

```jinja
{{ states('sensor.sunnyisland_battery_power_discharge_total') | float(0)
 - states('sensor.sunnyisland_battery_power_charge_total') | float(0) }}
```

## Optionen

Siehe [Installation und Konfiguration](Installation-und-Konfiguration#kompaktkarte).
