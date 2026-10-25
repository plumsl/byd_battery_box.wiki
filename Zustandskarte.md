🇬🇧 [English version](Health-Card)

# Zustandskarte

`type: custom:byd-battery-health-card` – bewertet den Zustand jedes Moduls und fasst ihn als Ampel und Klartext zusammen.

![Zustandskarte](https://raw.githubusercontent.com/plumsl/byd_battery_box/main/docs/images/health-card.png)

## Kopfbereich

| Feld | Bedeutung |
|---|---|
| **Ampel** (oben rechts) | Schlechteste Bewertung aller BMS. |
| **Gesundheit (SOH)** | SOH der BMU in %. |
| **Vollzyklen** | Entladene Energie seit Inbetriebnahme ÷ Nennkapazität. 1 Vollzyklus = einmal die gesamte Nennkapazität entladen, egal in wie vielen Teilentladungen. |
| **Nutzbare Kapazität** | Nennkapazität × SOH, darunter die Nennkapazität (Nennkapazität je Modul × Anzahl der BMS, einstellbar: LVL 15,36 kWh, LVS 4,0 kWh). |
| **Letzter Zyklus** | Entladene Energie zwischen den letzten beiden Vollladungen und wie tief entladen wurde. |

## Ein Block je BMS

| Element | Bedeutung |
|---|---|
| **Ampel und Klartext** | Bewertung nach den Regeln unten, z. B. „Kapazität 2,8 % unter Durchschnitt.“ |
| **Relative Kapazität** | Kapazität dieses Moduls im Vergleich zum Durchschnitt aller Module (100 %). Der Balken reicht von 90 bis 110 %, die Mitte ist der Durchschnitt. Darunter steht die Datenbasis: „aus n Vollzyklen“ oder – solange noch keine 3 Zyklen gemessen sind – „aus Lebensdauer-Zählern“. |
| **Kapazitätstrend** | Verlauf der relativen Kapazität über 90 Tage (gestrichelt: 100 %). |
| **Stromanteil** | Anteil dieses Moduls am Gesamtstrom, gemittelt über ca. 2 Tage. Daneben der **erwartete** Anteil = relative Kapazität ÷ Anzahl der Module. |
| **Innenwiderstand** | Experimentelle Schätzung in mΩ, solange zu wenig Daten vorliegen: „sammelt Daten (n von 5 Laständerungen)“. |
| **Auffälligste Zelle** | Die Zelle, die bei Vollladung zuerst hochläuft und bei tiefer Entladung zuerst absackt, mit ihrer Abweichung in mV. Vorher: „sammelt Daten (n von 3 Vollladungen)“. |

Wie die Werte entstehen und wie man sie deutet, steht ausführlich im [Batteriewissen](Batteriewissen#zustandsanalyse-wie-die-werte-entstehen).

## Bewertungsregeln (Ampel)

| Kriterium | 🟢 | 🟡 Warnung | 🔴 Problem |
|---|---|---|---|
| Relative Kapazität | ±3 % | ±3–6 % | mehr als ±6 % |
| Stromanteil unter erwartetem Anteil (ab 100 Messungen) | < 2 Punkte | 2–4 Punkte | > 4 Punkte |
| Innenwiderstand über dem Mittel der anderen Module | < 20 % | 20–50 % | > 50 % |
| Abweichung der auffälligsten Zelle | ≤ 15 mV | 15–30 mV | > 30 mV |
| Kapazitätstrend über 90 Tage (ab 14 Tagen Daten) | > −1,5 Punkte | −1,5 bis −3 | < −3 Punkte |
| Aktiver Alarm des BMS | – | – | immer rot |

Die Bewertung ist eine Orientierungshilfe, keine Diagnose des Herstellers. Gelb heißt „beobachten“, nicht „defekt“.

## Wie schnell sich die Karte füllt

| Wert | Braucht | Typisch |
|---|---|---|
| Relative Kapazität (aus Zyklen) | 3 Vollladezyklen mit mindestens 20 % Tiefe | 3–5 Tage |
| Stromanteil (Bewertung) | 100 Messungen mit > 15 A Gesamtstrom | 1–2 Tage |
| Innenwiderstand | 5 Laständerungen > 8 A je Modul bei SOC 25–85 % | 1–3 Tage |
| Auffälligste Zelle | 3 Momentaufnahmen bei SOC ≥ 98 % (oben) bzw. ≤ 25 % (unten) | 3 Tage (oben), unten nur bei tiefen Entladungen |
| Kapazitätstrend | 14 Tage | 2 Wochen |

Die Analyse wird gespeichert und übersteht Neustarts.

## Optionen

`title` und bei mehreren Batteriesystemen `device_id`.
