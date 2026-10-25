🇬🇧 [English version](Live-Card)

# Live-Karte

`type: custom:byd-battery-box-card` – die Hauptkarte. Sie zeigt alle Batterietürme nebeneinander, jede Zelle und jeden Temperaturfühler, und hat eine Verlaufsansicht für Langzeittrends.

![Live-Karte](https://raw.githubusercontent.com/plumsl/byd_battery_box/main/docs/images/card-live.png)

Jeder Wert ist anklickbar und öffnet den Verlauf des zugehörigen Sensors. Fährt man mit der Maus über eine Zelle oder einen Fühler (bzw. tippt darauf), erscheint unter der Karte eine Detailzeile, z. B. „BMS 1 · Zelle 5: 3307 mV (−1 mV)“.

## Kopfbereich (Gesamtsystem)

| Feld | Bedeutung | Quelle |
|---|---|---|
| **Ladezustand** | SOC des Gesamtsystems in %, ganzzahlig, wie ihn die BMU an den Wechselrichter meldet. | BMU, alle 30 s |
| **Leistung** | Batterieleistung = Ausgangsspannung × Strom. Darunter: **entlädt** (> 20 W), **lädt** (< −20 W) oder **Ruhe**. Die BMU-Werte reagieren 30–60 s verzögert, siehe [Batteriewissen](Batteriewissen#trägheit-der-bmu-werte). | BMU |
| **Gesundheit** | SOH (State of Health) in %, darunter die Zahl der **Vollzyklen** (entladene Energie ÷ Nennkapazität). | BMU |
| **Restenergie** | Aktuell gespeicherte Energie = Nennkapazität × SOH × SOC. Darunter die **nutzbare Kapazität** (Nennkapazität × SOH). | berechnet |
| **Status** | **Normal**, Anzahl aktiver **Warnungen** (rot) oder **nicht verfügbar**, wenn die BMU nicht antwortet. Ein Klick öffnet den ersten aktiven Alarm. | Alarme |

## Ein Turm je BMS

Jede LVL besteht aus einem BMS (oben) und zwei Batteriemodulen mit je 8 Zellen. Die Karte zeichnet sie so, wie sie im Raum stehen.

| Element | Bedeutung |
|---|---|
| **BMS n** | Nummer des BMS, wie die BMU es adressiert. Ein ⚠ davor heißt: Für dieses BMS ist ein Alarm aktiv. |
| **% · A** (rechts oben) | SOC dieses BMS mit 0,1 % Auflösung und sein Strom (positiv = Entladen). |
| **Grüner Balken** | SOC dieses BMS. |
| **Spreizung** | Höchste minus niedrigste Zellspannung in mV. |
| **Balancing** | Anzahl der Zellen, die das BMS gerade ausgleicht (kommt praktisch nur bei voller Batterie vor). |
| **Kapazität · Anteil · Ri** | Relative Kapazität, Stromanteil und Innenwiderstand aus der [Zustandsanalyse](Zustandskarte). |
| **Modul B2 · Zellen 9–16** | Oberes Batteriemodul. |
| **Modul B1 · Zellen 1–8** | Unteres Batteriemodul. Die Zuordnung wurde aus Messungen abgeleitet; mit `swap_modules` lässt sie sich umdrehen. |

### Zellen

Jeder senkrechte Balken ist eine Zelle, beschriftet mit ihrer Spannung in mV. Die **Farbe zeigt die Abweichung vom Mittelwert dieses BMS**:

- Blau: Zelle liegt unter dem Mittelwert
- Grün: Zelle liegt im Mittel
- Orange: Zelle liegt über dem Mittelwert

Die volle Farbe ist bei ±`scale_mv` (Standard 15 mV) erreicht. Bei halbvoller Batterie sind alle Zellen fast gleich grün – das ist bei LFP normal. Unterschiede zeigen sich erst bei voller oder fast leerer Batterie (siehe [Batteriewissen](Batteriewissen#die-flache-spannungskurve)).

Ein kleines **Dreieck** oben in einer Zelle markiert die **auffälligste Zelle** dieses BMS aus der Zustandsanalyse. Ein farbiger Rahmen markiert balancierende Zellen, wenn `show_balancing_cells` aktiviert ist (Bit-Reihenfolge ab 0.3.1 korrigiert und auf einer LVS bestätigt).

### Temperaturfühler

Unter jedem Modul stehen vier Fühler, jeweils zwischen zwei Zellen (T1–T4 unten, T5–T8 oben). Farbe: Blau bis 10 °C, neutral bei 25 °C, Terrakotta ab 40 °C. Das obere Modul ist meist 1–3 °C wärmer – normal, siehe [Batteriewissen](Batteriewissen#temperaturen).

### Legende

Unten links die Farbskala der Zellabweichung, unten rechts die der Temperatur.

## Verlaufsansicht

Über den Umschalter **Verlauf** oben rechts. Die Diagramme nutzen die Langzeitstatistik von Home Assistant, die ab der Installation gesammelt wird – die Ansicht füllt sich also mit der Zeit.

![Verlaufsansicht](https://raw.githubusercontent.com/plumsl/byd_battery_box/main/docs/images/card-history.png)

| Diagramm | Zeitraum | Was man daran sieht |
|---|---|---|
| **Gesundheitszustand** | 1 Jahr, Tagesmittel | SOH des Systems (grau) und jedes BMS. Ändert sich nur in ganzen Prozent und sehr langsam. |
| **Relative Kapazität je BMS** | 1 Jahr | Ob ein Modul gegenüber den anderen nachlässt. Der wichtigste Langzeitindikator. |
| **Stromanteil je BMS** | 90 Tage | Schleichende Verschiebungen deuten auf Anschluss- oder Innenwiderstand. |
| **Innenwiderstand je BMS** | 90 Tage | Experimentell; aussagekräftig ist der Trend. |
| **Zellspreizung je BMS** | 90 Tage, Tagesmaximum | Steigt das Tagesmaximum über Wochen, arbeitet das Balancing nicht mehr nach. |
| **Ladezustand je BMS** | 30 Tage | Zeigt, wie unterschiedlich die BMS ihren SOC schätzen. |
| **Zellabweichung (Heatmap)** | 30 Tage | Jede Zeile eine Zelle, jede Spalte ein Tag. Hinweis: Tagesmittel glätten die Unterschiede bei LFP stark; eine dauerhaft andersfarbige Zeile ist trotzdem auffällig. |

## Optionen

Siehe [Installation und Konfiguration](Installation-und-Konfiguration#live-karte).
