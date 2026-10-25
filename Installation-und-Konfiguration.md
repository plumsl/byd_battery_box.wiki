🇬🇧 [English version](Installation-and-Configuration)

# Installation und Konfiguration

## Voraussetzungen

- BYD Battery-Box Premium **LVL** mit BMU im lokalen Netzwerk (getestet: 3 × LVL 15.4, BMU V1.35, BMS V1.17, SMA Sunny Island).
- Home Assistant **2025.1** oder neuer, HACS.
- Die BMU nimmt **nur eine TCP-Verbindung gleichzeitig** an. Be Connect und andere BYD-Integrationen (z. B. `byd_hvs`) dürfen nicht parallel abfragen.

## Installation über HACS

1. HACS → ⋮ → **Benutzerdefinierte Repositories** → `https://github.com/plumsl/byd_battery_box`, Typ **Integration**.
2. **BYD Battery-Box** herunterladen, Home Assistant neu starten.
3. **Einstellungen → Geräte & Dienste → Integration hinzufügen → BYD Battery-Box**.
4. IP-Adresse der BMU eingeben (Port 8080 bleibt). Die erste Einrichtung dauert ca. 15 Sekunden, weil alle BMS vollständig ausgelesen werden.
5. Browser einmal mit **Strg + F5** neu laden. Danach stehen die drei Karten unter „Karte hinzufügen“ zur Verfügung.

Die Integration legt ein Gerät **BYD Battery-Box** (BMU) und je BMS ein Gerät **BYD BMS 1 … n** an, die mit der BMU verknüpft sind.

## Optionen der Integration

**Einstellungen → Geräte & Dienste → BYD Battery-Box → Konfigurieren.** Der Dialog hat zwei Schritte; Änderungen wirken sofort, ohne Neustart.

![Abfrageintervalle](https://raw.githubusercontent.com/plumsl/byd_battery_box/main/docs/images/options-intervals.png)

### Schritt 1: Abfrage und Batterie

| Option | Standard | Bereich | Bedeutung |
|---|---|---|---|
| Intervall Übersicht | 30 s | 10–600 s | SOC, Strom, Leistung, Energiezähler der BMU. Eine einzige kleine Anfrage. |
| Intervall Zelldaten | 300 s | 60–3600 s | Zellspannungen, Temperaturen und Details aller BMS. Ein Durchlauf dauert ca. 5 s pro BMS; währenddessen kann sich Be Connect nicht verbinden. |
| Nennkapazität je Modul | 15,36 kWh | 1–30 kWh | Energie eines Moduls (eines BMS). **LVL 15.4: 15,36 kWh, LVS 4.0: 4,0 kWh.** Die BMU meldet LVL und LVS mit demselben Typcode, deshalb muss LVS hier eingestellt werden. Wirkt auf Restenergie, nutzbare Kapazität und Vollzyklen; unter 8 kWh heißen die Geräte „LVS“. (ab 0.3.1) |

Kürzere Intervalle als 10 s bzw. 60 s sind gesperrt: Die BMU aktualisiert ihre Werte selbst nur verzögert (siehe [Batteriewissen](Batteriewissen#trägheit-der-bmu-werte)), schnelleres Abfragen bringt nur Last.

### Schritt 2: Alarmschwellen

![Alarmschwellen](https://raw.githubusercontent.com/plumsl/byd_battery_box/main/docs/images/options-alarms.png)

| Option | Standard | Bereich | Alarm wird aktiv, wenn … | Rückstellung (Hysterese) |
|---|---|---|---|---|
| Zellspannung zu hoch | 3600 mV | 3400–3700 | die höchste Zelle eines BMS darüber liegt | 20 mV darunter |
| Zellspannung zu niedrig | 2900 mV | 2500–3200 | die niedrigste Zelle darunter liegt | 20 mV darüber |
| Zellspreizung (normal) | 50 mV | 10–300 | höchste minus niedrigste Zelle darüber liegt (SOC < 95 %) | 5 mV darunter |
| Zellspreizung (Batterie voll) | 150 mV | 20–400 | wie oben, aber bei SOC ≥ 95 % | 5 mV darunter |
| Temperatur zu hoch | 45 °C | 30–60 | der wärmste Fühler darüber liegt | 2 °C darunter |
| Temperatur zu niedrig | 5 °C | −10–20 | der kälteste Fühler darunter liegt | 2 °C darüber |
| SOC-Differenz zwischen BMS | 10 % | 2–50 | sich der SOC der BMS um mehr unterscheidet | 2 % darunter |

Warum zwei Spreizungs-Grenzen? LFP-Zellen laufen im vollen Zustand naturgemäß auseinander, bevor das Balancing sie angleicht. Mit einer einzigen Grenze gäbe es bei jeder Vollladung Fehlalarme. Details: [Batteriewissen](Batteriewissen#zellspreizung).

Aktive Alarme erscheinen als Problem-Sensoren und unter **Einstellungen → Reparaturen**; sie verschwinden selbstständig. Siehe [Sensoren und Alarme](Sensoren-und-Alarme).

## Kartenoptionen

Alle Optionen lassen sich im visuellen Karteneditor einstellen. Kurzüberblick in YAML:

### Live-Karte

```yaml
type: custom:byd-battery-box-card
title: Batteriespeicher        # optional
scale_mv: 15                   # Abweichung (mV), bei der die volle Farbe erreicht ist (2–100)
swap_modules: false            # B1 (Zellen 1–8) oben statt unten zeichnen
show_header: true              # Kopfzeile mit Umschalter Live/Verlauf
show_balancing_cells: false    # balancierende Zellen markieren (experimentell)
colors:
  low: "#378ADD"               # Zelle unter dem Mittelwert
  mid: "#5DCAA5"               # Zelle im Mittelwert
  high: "#EF9F27"              # Zelle über dem Mittelwert
  balancing: "#E24B4A"         # Rahmen balancierender Zellen
  cold: "#378ADD"              # Temperatur 10 °C und kälter
  normal: "#E3E1D9"            # Temperatur 25 °C
  warm: "#D85A30"              # Temperatur 40 °C und wärmer
```

![Karteneditor](https://raw.githubusercontent.com/plumsl/byd_battery_box/main/docs/images/card-editor.png)

### Zustandskarte

```yaml
type: custom:byd-battery-health-card
title: Batteriezustand         # optional
```

### Kompaktkarte

```yaml
type: custom:byd-battery-compact-card
power_entity: sensor.batterieleistung   # optional: schnellerer Leistungssensor mit Vorzeichen
power_invert: false            # true, wenn dieser Sensor beim Entladen negativ ist
reserve_soc: 10                # Entladegrenze für „leer in …“ (%)
scale_mv: 15                   # wie bei der Live-Karte
colors: { ... }                # wie bei der Live-Karte
popup_card:                    # Optionen der großen Karte im Popup (optional)
  swap_modules: false
```

### Mehrere Batteriesysteme

Gibt es mehr als eine BMU, wählt jede Karte mit `device_id: <Geräte-ID der BMU>` das System aus. Die Geräte-ID steht in der Adresszeile, wenn man das Gerät unter Einstellungen → Geräte öffnet.

## Beispiel-Dashboard

Eine vollständige Dashboard-Seite liegt unter [`examples/dashboard.yaml`](https://github.com/plumsl/byd_battery_box/blob/main/examples/dashboard.yaml): Dashboard anlegen → ⋮ → Bearbeiten → ⋮ → Raw-Konfigurationseditor → Inhalt einfügen.
