🇬🇧 [English version](Sensors-and-Alarms)

# Sensoren und Alarme

Die Entitäts-IDs hängen von Sprache und Bereich ab (z. B. `sensor.byd_bms_1_zelle_5_spannung` oder `sensor.technik_byd_bms_1_…`). Die Karten finden ihre Sensoren automatisch.

## Gerät „BYD Battery-Box“ (BMU) – alle 30 s

| Sensor | Einheit | Bedeutung |
|---|---|---|
| Ladezustand | % | SOC des Systems, ganzzahlig |
| Gesundheitszustand | % | SOH des Systems |
| Spannung | V | Batteriespannung |
| Ausgangsspannung | V | Spannung am Ausgang zum Wechselrichter (Diagnose) |
| Strom | A | Gesamtstrom, **positiv = Entladen** |
| Leistung | W | Ausgangsspannung × Strom, positiv = Entladen |
| Max. / Min. Zellspannung | V | Höchste/niedrigste Zelle im System (Auflösung 10 mV) |
| Max. / Min. Zelltemperatur | °C | Wärmster/kältester Fühler |
| Geladene / Entladene Energie | kWh | Zähler seit Inbetriebnahme; geeignet fürs **Energie-Dashboard** (Batterie: Energie in / aus) |
| Wirkungsgrad | % | Entladene ÷ geladene Energie seit Inbetriebnahme |
| Status | – | „Normal“ oder die gemeldeten Fehler; Attribute `error_code`, `errors` |
| Restenergie | kWh | Nennkapazität × SOH × SOC |
| Nutzbare Kapazität | kWh | Nennkapazität × SOH; Attribut `nominal_capacity` |
| Vollzyklen | – | Entladene Energie ÷ Nennkapazität |
| Energie letzter Zyklus | kWh | Entladene Energie zwischen den letzten beiden Vollladungen; Attribute `depth`, `per_bms` |
| SOC-Differenz zwischen BMS | % | Höchster minus niedrigster BMS-SOC (alle 5 min) |
| Zellspreizung (gesamt) | mV | Höchste minus niedrigste Zelle aller BMS (alle 5 min) |
| Wechselrichter, Anzahl BMS, P/T-Version | – | Diagnose; Attribute `application`, `phase` |

## Geräte „BYD BMS 1 … n“ – alle 5 min

| Sensor | Einheit | Bedeutung |
|---|---|---|
| Ladezustand | % | SOC dieses BMS, 0,1 % Auflösung |
| Gesundheitszustand | % | SOH dieses BMS |
| Spannung, Strom, Leistung | V, A, W | Werte dieses BMS (positiv = Entladen) |
| Max. / Min. Zellspannung | mV | Attribut `cell` = Zellnummer |
| Zellspreizung | mV | Höchste minus niedrigste Zelle |
| Mittlere Zellspannung | mV | Durchschnitt der 16 Zellen |
| Max. / Min. Zelltemperatur | °C | Attribut `sensor` = Fühlernummer |
| Zellen im Balancing | – | Anzahl; Attribute `bits` (Rohdaten), `cells_experimental` |
| Geladene / Entladene Energie | kWh | Zähler dieses BMS |
| Status | – | Fehler oder Hinweise; Attribute `status_code`, `flags` (Fehler), `info` (Hinweise wie „Charge stop: cell voltage high“) |
| Zelle 1 … 16 Spannung | mV | Attribute `bms`, `cell`, `module` (B1/B2) |
| Temperatur 1 … 8 | °C | Attribute `bms`, `sensor`, `module` |
| Relative Kapazität | % | Siehe [Zustandskarte](Zustandskarte); Attribute `source`, `cycles_used`, `lifetime`, `last_cycle`, `last_cycle_depth` |
| Stromanteil | % | Attribute `samples`, `last_sample` |
| Auffälligste Zelle | – | Zellnummer; Attribute `score_mv`, `ranking` (Top 3), `scores_mv` (alle 16), `top_snapshots`, `bottom_snapshots` |
| Innenwiderstand | mΩ | Experimentell; Attribut `samples` |

## Alarme (Problem-Sensoren)

| Alarm | Gerät | Wird aktiv, wenn … |
|---|---|---|
| Systemfehler | BMU | die BMU einen Fehlercode ≠ 0 meldet |
| SOC-Ungleichgewicht | BMU | sich der SOC der BMS um mehr als die eingestellte Grenze unterscheidet |
| Zellüberspannung | BMS | die höchste Zelle über der Grenze liegt |
| Zellunterspannung | BMS | die niedrigste Zelle unter der Grenze liegt |
| Zellspreizung zu hoch | BMS | die Spreizung über der Grenze liegt (bei SOC ≥ 95 % gilt die zweite Grenze) |
| Temperatur zu hoch / zu niedrig | BMS | der wärmste/kälteste Fühler die Grenze überschreitet |
| BMS-Fehler | BMS | das BMS ein Fehlerbit meldet (Hinweisbits wie das Ladeende zählen nicht) |

Jeder Alarm hat die Messwerte als Attribute (z. B. `value`, `cell`, `limit`). Zusätzlich erscheint ein Eintrag unter **Einstellungen → Reparaturen**, der verschwindet, sobald der Wert mit etwas Abstand (Hysterese) wieder im Normalbereich liegt.

![Reparaturhinweis](https://raw.githubusercontent.com/plumsl/byd_battery_box/main/docs/images/repair-issue.png)

Für Push-Nachrichten lässt sich eine normale Automatisierung auf den Zustand „Problem erkannt“ eines dieser Sensoren anlegen.

## Diagnose

**Einstellungen → Geräte & Dienste → BYD Battery-Box → ⋮ → Diagnose herunterladen** liefert alle Werte, die Rohpakete der letzten Abfrage und den Stand der Zustandsanalyse. Bitte bei Fehlermeldungen (Issues) anhängen; die IP-Adresse wird automatisch entfernt.
