---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-12-07-1002-pv-monteur-diagnose-c-urteil
---
# Was soll passieren
Weiter auf Zweig `diagnose` (Worktree `.wt-diagnose`). Gesamtlimit 30 min, Rückmeldung spätestens nach 22 min, nach jedem grünen Teil committen. Gezielte Tests mit `timeout 300`, keine Gesamtsuite. Nichts ausliefern, kein PM2, keine .env. Fehlt ein Vorgänger-Teil, zuerst den fertigstellen und melden.

## EW-1 bis EW-4 Ertragssoll und Wert
Fachregeln und Erwartung: `projekte/pv-monteur/diagnose/REGELN-LASTGANG-WERT.md` (Abschnitt Ertragssoll und Wert). Rechnung `public/js/db/diagnose/ertrag-wert.js`; EEG-Tabelle 2011 als Datei im Regelwerk mit Quellenangabe (buzer.de § 33 EEG 2009, Solarserver/BNetzA-Absenkung 2011) – nur die Sätze aus der Vorgabe, keine weiteren Jahrgänge erfinden; andere IBN-Jahre → `nicht_bewertbar` „Vergütungssatz eintragen“ mit Eingabefeld. Spezifischer Ertrag aus dem vorhandenen Leistungscheck/PVGIS falls im Code erreichbar, sonst Eingabefeld. Anzeige in Tafel und PDF-Anhang als „Schätzung“.
Falls noch L3 offen ist: zuerst L3.

# Abnahmekriterien
- `tests/ertrag-wert-referenzfall-a.test.js` innerhalb der Bandbreiten der Erwartung.
- Rückmeldung mit Gesamtliste der Commits auf `diagnose` und dem Befehl, mit dem Andre später ausrollen kann (nicht ausführen).
