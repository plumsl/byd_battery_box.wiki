🇬🇧 [English version](Battery-Knowledge)

# Batteriewissen

Diese Seite erklärt, wie eine Battery-Box LVL aufgebaut ist, was normale Werte sind und wie man auffällige Werte deutet. Die Beispiele stammen aus einer echten Anlage mit drei LVL 15.4 (seit 08/2023 in Betrieb).

> ⚠️ Keine Herstellerdokumentation. Bei echten Störungen oder Garantiefragen den Installateur bzw. BYD kontaktieren. Arbeiten an Klemmen und Kabeln der Batterie nur durch Elektrofachkräfte – auch bei 51 V fließen sehr hohe Ströme.

## Aufbau der LVL

| Ebene | Aufgabe |
|---|---|
| **BMU** (Battery Management Unit) | Zentrale Steuerung, eine pro System. Spricht mit dem Wechselrichter, fasst alle BMS zusammen. An sie verbindet sich die Integration. |
| **BMS** (Battery Management System) | Eins pro LVL-Turm, sitzt oben. Misst 16 Zellspannungen und 8 Temperaturen, steuert das Balancing. |
| **Batteriemodule B1 und B2** | Zwei pro Turm übereinander, je 8 LFP-Zellen in Reihe. Zusammen 16 Zellen in Reihe = 51,2 V Nennspannung, 15,36 kWh. |

**LVS:** Bei der Battery-Box LVS ist jedes LVS-4.0-Modul ein eigenes BMS mit 16 Zellen und 4,0 kWh. Die Integration funktioniert gleich; in den Optionen die Nennkapazität je Modul auf 4,0 kWh stellen.

Mehrere Türme sind **parallel** geschaltet: Sie haben immer dieselbe Spannung, der Strom teilt sich auf. Darauf beruht die [Zustandsanalyse](#zustandsanalyse-wie-die-werte-entstehen).

## LFP-Zellen

Die LVL verwendet Lithium-Eisenphosphat (LFP). Typische Werte (ungefähr, je nach Last und Temperatur):

| Zustand | Zellspannung |
|---|---|
| Nennspannung | 3,20 V |
| In Ruhe bei 20–90 % SOC | 3,25–3,35 V (sehr flach) |
| Ladeende | 3,45–3,55 V |
| Absolute Obergrenze | 3,65 V |
| Fast leer | unter 3,10 V, fällt dann steil |

### Die flache Spannungskurve

Zwischen etwa 20 und 90 % SOC ändert sich die Spannung einer LFP-Zelle kaum. Daraus folgt:

- **In der Mitte sehen alle Zellen gleich aus.** Unterschiede von 1–5 mV sind dort normal (Beispiel: SOC 94 %, alle Zellen 3318–3320 mV; SOC 25 %, 3255–3262 mV).
- **Unterschiede zeigen sich nur an den Enden.** Eine Zelle mit etwas weniger Kapazität erreicht das Ladeende zuerst und läuft dort hoch, und sie ist am unteren Ende zuerst leer.
- **Der SOC lässt sich nicht aus der Spannung ablesen.** Das BMS zählt die Ladung mit (Coulomb-Zählung) und kalibriert sich bei Vollladung neu.

## Zellspreizung

Spreizung = höchste minus niedrigste Zellspannung eines BMS.

| Situation | Typisch | Auffällig |
|---|---|---|
| SOC 20–90 %, in Ruhe oder wenig Last | 1–10 mV | dauerhaft > 30 mV |
| Ladeende, Batterie voll | 20–60 mV, Balancing aktiv | über Wochen steigend, > 150 mV |
| Fast leer | 10–40 mV | > 100 mV |

**Balancing:** Am Ladeende entlädt das BMS die höchsten Zellen über kleine Widerstände, bis sie zu den anderen aufschließen. Es ist deshalb normal, dass „Zellen im Balancing“ nur bei voller Batterie > 0 ist. Steigt die Spreizung bei Vollladung über Wochen, schafft das Balancing den Ausgleich nicht mehr – ein Hinweis auf eine schwächer werdende Zelle.

## Ladeende und Statusmeldung „Charge stop“

![Ladeende](https://raw.githubusercontent.com/plumsl/byd_battery_box/main/docs/images/charge-end-de.png)

Echte Messwerte vom 01.10.2026: Beim Laden mit bis zu 138 A steigt die höchste Zelle kurz vor 100 % SOC steil an. Bei ca. **3,50 V** stoppt das BMS die Ladung (Strom → 0) und setzt sein Statusbit 2 (orange hinterlegt). Danach entspannen sich die Zellen langsam; das Bit bleibt gesetzt, bis wieder entladen wird.

Die Integration zeigt diesen Zustand als Hinweis **„Charge stop: cell voltage high“** an. Er ist **kein Fehler**, sondern das normale Ende jeder Vollladung. Erst über **3,60 V** (einstellbar) meldet der Alarm „Zellüberspannung“.

## Temperaturen

- **Wohlfühlbereich:** 15–30 °C. Bei Kälte sinkt die nutzbare Leistung; Laden unter 0 °C ist bei LFP grundsätzlich nicht zulässig und wird vom BMS begrenzt.
- **Oberes Modul wärmer:** T5–T8 (Modul B2) liegen typisch 1–3 °C über T1–T4 (B1), weil Wärme aufsteigt und das BMS oben sitzt. Beispiel: B1 26–27 °C, B2 28–29 °C.
- **Auffällig** ist ein einzelner Fühler, der dauerhaft mehrere Grad von seinen Nachbarn abweicht. Das kann eine Zelle mit höherem Widerstand sein, die sich unter Last stärker erwärmt – oder ein Fühlerproblem.

## SOC und SOH

- **SOC** ist eine Schätzung des BMS (Ladungszählung). Die BMS einer Anlage zeigen unterwegs leicht unterschiedliche Werte (Beispiel: 27,4 / 26,0 / 26,5 %) und gleichen sich bei Vollladung wieder an. Unterschiede von wenigen Prozent sind normal.
- **SOH** ist die Einschätzung des Herstellers zur verbliebenen Kapazität, nur in ganzen Prozent. Er ändert sich sehr langsam; ein Sprung um 1 % ist kein Ereignis.
- **Vollzyklen:** Bei 15,36 kWh je Turm entspricht 1 Vollzyklus 46,1 kWh entladener Energie bei drei Türmen (bei 2 × LVS 4.0: 8 kWh). Grundlage ist die eingestellte Nennkapazität je Modul.
- **Wirkungsgrad:** Entladene ÷ geladene Energie, gemessen auf der Batterieseite. Etwa 90–92 % sind für Laden und Entladen zusammen normal (Beispielanlage: 91 %).

## Trägheit der BMU-Werte

![Trägheit](https://raw.githubusercontent.com/plumsl/byd_battery_box/main/docs/images/bmu-lag-de.png)

Strom und Leistung der BMU reagieren mit etwa 30–60 s Verzögerung auf Laständerungen. Im Beispiel zog der Verbrauch um 19:40 kurz auf 50 A, die BMU meldete weiter 25 A. Für Zellwerte, SOC und Zähler spielt das keine Rolle; für eine sekundengenaue Leistungsanzeige ist der Wechselrichter die bessere Quelle (siehe [Kompaktkarte](Kompaktkarte#schnellerer-leistungssensor)).

**Vorzeichen:** In dieser Integration ist positiver Strom bzw. positive Leistung immer **Entladen**.

## Zustandsanalyse: wie die Werte entstehen

### Relative Kapazität

Parallel geschaltete Module haben immer dieselbe Spannung. Zwischen zwei Vollladungen durchläuft deshalb jedes Modul denselben Spannungsbereich, und **die Energie, die es dabei abgibt, ist proportional zu seiner tatsächlichen Kapazität** – unabhängig von der SOC-Schätzung des BMS. Die Integration vergleicht die Energiezähler der BMS über die letzten 10 Vollzyklen (mindestens 20 % tief). 100 % = Durchschnitt der Module.

Bis 3 Zyklen gemessen sind, nutzt sie die Energiezähler seit Inbetriebnahme. Das ist aussagekräftig, wenn alle Module gleichzeitig installiert wurden.

![Relative Kapazität](https://raw.githubusercontent.com/plumsl/byd_battery_box/main/docs/images/relative-capacity-de.png)

Beispielanlage: BMS 1 hat seit 08/2023 rund 4,5 % weniger Energie abgegeben **und** aufgenommen als BMS 2 – beide Zähler zeigen unabhängig dasselbe. Modul 1 hat also etwas weniger nutzbare Kapazität (Achse beginnt bei 94 %).

### Stromanteil

Anteil eines Moduls am Gesamtstrom, gemittelt über ca. 2 Tage (der Anteil verschiebt sich innerhalb eines Zyklus mit dem SOC). Er hängt von Kapazität **und** Widerstand ab. Liegt er dauerhaft unter dem Kapazitätsanteil, fließt der Strom bevorzugt an diesem Modul vorbei – typisch für einen höheren Übergangswiderstand an Klemmen oder Kabeln.

### Innenwiderstand (experimentell)

Springt der Strom zwischen zwei Messungen (z. B. Wärmepumpe springt an), ändert sich die Spannung um ΔU = R × ΔI. Die Integration wertet solche Sprünge bei SOC 25–85 % aus und bildet den Median. Der Wert enthält Kabel und Klemmen und ist als Absolutwert nur grob; **aussagekräftig ist der Vergleich der Module und der Trend**.

### Auffälligste Zelle

Bei jeder Momentaufnahme mit SOC ≥ 98 % (Ladeende) und ≤ 25 % (tiefe Entladung) wird die Abweichung jeder Zelle vom Mittel gemittelt. Eine Zelle mit weniger Kapazität liegt oben hoch **und** unten tief; ihre Punktzahl ist „oben minus unten“. In Anlagen, die selten unter 25 % entladen, beruht die Bewertung zunächst nur auf dem Ladeende.

## Deutung: Was bedeutet es, wenn …

### … ein Modul eine deutlich niedrigere relative Kapazität hat?

Zwei Erklärungen, die man am **Trend** unterscheidet:

| Verlauf | Wahrscheinliche Ursache | Was tun |
|---|---|---|
| Abstand bleibt über Monate gleich (z. B. konstant 97 %) | Fertigungsstreuung der Zellen, verschiedene Produktionschargen | Nichts. Wenige Prozent sind normal. |
| Abstand wächst langsam | Dieses Modul altert schneller (schwächere Zelle, höhere Temperatur, höherer Widerstand) | Stromanteil, Innenwiderstand, Temperaturen und auffälligste Zelle dieses Moduls ansehen. Bei mehr als 6 % Abweichung oder weiter fallendem Trend den Installateur informieren. |
| Plötzlicher Sprung | Austausch, Firmware-Update, Messfehler | Diagnose herunterladen, Zeitpunkt prüfen. |

### … der Stromanteil dauerhaft unter dem erwarteten Anteil liegt?

Das Modul bekommt weniger Strom, als seine Kapazität erwarten lässt. Häufigste Ursache: **höherer Übergangswiderstand** an Klemmen, Kabelschuhen oder Sicherungen. Hinweise darauf: höherer Innenwiderstand dieses Moduls, wärmere Fühler unter Last. Eine gelockerte Verbindung lässt sich mit dem vorgeschriebenen Drehmoment beheben – **nur durch eine Elektrofachkraft und bei abgeschaltetem System**.

### … eine Zelle bei Vollladung dauerhaft hochläuft?

Diese Zelle hat etwas weniger Kapazität als ihre Nachbarn. Solange das Balancing sie ausgleicht (Spreizung fällt nach dem Ladeende wieder), ist das unkritisch. Wächst ihre Abweichung über Wochen oder erreicht sie 3,60 V, sollte der Installateur informiert werden – das BMS begrenzt dann die Ladung des ganzen Turms nach dieser einen Zelle.

### … die Spreizung in der Mitte (SOC 30–80 %) groß ist?

In diesem Bereich ist sie normalerweise 1–10 mV. Dauerhaft über 30 mV ohne Last deutet auf eine Zelle mit Problem oder ein Messproblem hin. Auf den Ruhezustand achten: Unter hoher Last vergrößern Widerstände die Spreizung vorübergehend.

### … die BMS unterschiedliche SOC-Werte zeigen?

Normal bis wenige Prozent. Ein Modul mit etwas weniger Kapazität gibt weniger Strom ab, sein BMS zählt deshalb langsamer herunter und zeigt mitten im Zyklus einen **höheren** SOC – bei Vollladung gleichen sich die Werte wieder an. Dauerhaft mehr als 10 % (Alarm „SOC-Ungleichgewicht“) ist auffällig.

### … ein Temperaturfühler abweicht?

Einzelner Fühler dauerhaft mehrere Grad über seinen Nachbarn: Zelle oder Verbindung in diesem Bereich erwärmt sich stärker – unter Last beobachten. Einzelner Fühler mit unplausiblen Werten (z. B. −40 °C oder sprunghaft): wahrscheinlich ein Fühlerproblem.

### … das Statusbit „Charge stop“ gesetzt ist?

Normal am Ende jeder Vollladung, siehe [oben](#ladeende-und-statusmeldung-charge-stop).

### … Leistung oder Strom vom Wechselrichter abweichen?

Meist die [Trägheit der BMU](#trägheit-der-bmu-werte). Dauerhafte Abweichungen von mehr als einigen Prozent bei gleichbleibender Last sind dagegen ungewöhnlich.
