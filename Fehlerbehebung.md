🇬🇧 [English version](Troubleshooting)

# Fehlerbehebung

### Die Karten erscheinen nicht unter „Karte hinzufügen“ / „Custom element doesn't exist“

1. Home Assistant nach Installation oder Update neu gestartet?
2. Browser mit **Strg + F5** neu laden. In der Companion-App: Einstellungen → Companion App → Fehlerbehebung → **Frontend-Cache zurücksetzen**.
3. Unter **Einstellungen → Dashboards → ⋮ → Ressourcen** muss `/byd_battery_box/byd-battery-box-card.js?v=<Version>` als JavaScript-Modul stehen. Die Integration trägt das selbst ein; bei Dashboards im YAML-Modus muss die Ressource von Hand eingetragen werden.
4. Im Protokoll nach „Could not register the dashboard card“ suchen.

### Sensoren sind kurz „nicht verfügbar“

Die BMU nimmt nur eine Verbindung gleichzeitig an. Solange Be Connect verbunden ist, schlagen Abfragen fehl. Das ist gewollt: Statt veralteter Werte zeigt die Integration „nicht verfügbar“. Nach dem Schließen von Be Connect läuft alles von selbst weiter.

### Die Einrichtung meldet „Keine Verbindung zur Batterie“

IP-Adresse der BMU prüfen (in Be Connect sichtbar), Port 8080, Be Connect schließen, alte BYD-Integrationen (z. B. `byd_hvs`) entfernen.

### Die Module sind in der Grafik vertauscht

Die Zuordnung „Zellen 1–8 unten“ wurde aus Messungen abgeleitet. Mit `swap_modules: true` (Karteneditor: „Module oben/unten tauschen“) wird sie umgedreht.

### Die Zustandskarte zeigt „sammelt Daten“

Normal nach der Installation. Wie lange es dauert, steht unter [Zustandskarte](Zustandskarte#wie-schnell-sich-die-karte-füllt).

### Bilder in README oder Wiki werden nicht angezeigt

Die Bilder liegen auf `raw.githubusercontent.com`. Manche DNS- oder Werbefilter (Pi-hole, AdGuard, Router-Kindersicherung) sperren diese Adresse. Test: Seite über Mobilfunk öffnen. Für die Funktion der Integration spielt das keine Rolle.

### Ein Alarm „BMS-Fehler“ bei voller Batterie

Bis Version 0.3.0-beta.2 wurde das normale Ladeende-Bit fälschlich als „Cell overvoltage“ gemeldet. Ab 0.3.0-beta.3 ist es ein Hinweis, kein Alarm. Siehe [Batteriewissen](Batteriewissen#ladeende-und-statusmeldung-charge-stop).

### Restenergie, Kapazität oder Vollzyklen stimmen nicht (LVS)

Die BMU meldet LVL und LVS gleich. Unter Konfigurieren → Schritt 1 die **Nennkapazität je Modul** auf 4,0 kWh (LVS 4.0) stellen.

### Fehler melden

Issue auf GitHub anlegen und die **Diagnose** anhängen (Einstellungen → Geräte & Dienste → BYD Battery-Box → ⋮ → Diagnose herunterladen). Für die Protokollanalyse im Protokoll-Logger `custom_components.byd_battery_box: debug` setzen.
