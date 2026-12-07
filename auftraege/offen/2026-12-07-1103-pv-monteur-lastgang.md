---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-12-07-1002-pv-monteur-diagnose-c-urteil
---
# Was soll passieren
Weiter auf Zweig `diagnose` (Worktree `.wt-diagnose`). Gesamtlimit 30 min, Rückmeldung spätestens nach 22 min, nach jedem grünen Teil committen. Gezielte Tests mit `timeout 300`, keine Gesamtsuite. Nichts ausliefern, kein PM2, keine .env. Fehlt ein Vorgänger-Teil, zuerst den fertigstellen und melden.

## L1–L3 Lastgang-Abgleich
Fachregeln und Erwartung: `projekte/pv-monteur/diagnose/REGELN-LASTGANG-WERT.md` (Abschnitt Lastgang), Testdaten `projekte/pv-monteur/diagnose/referenzfall-a-lastgang.csv` (nach `tests/daten/` kopieren).
- L1 Import (CSV, Spaltenzuordnung, Vorschau, Bestand `lastgaenge` am Auftrag, nur Rohdaten).
- L2 reine Rechnung `public/js/db/diagnose/lastgang.js` für LG-1 bis LG-6 (Monteur-Angaben für LG-5/LG-6 als Eingabefelder am Vorgang).
- L3 Anzeige als Abschnitt der Diagnose-Tafel und im PDF-Anhang.
Wenn die 30 min nicht reichen: L1+L2 mit Test fertig, L3 im nächsten Auftrag.

# Abnahmekriterien
- `tests/lastgang-referenzfall-a.test.js` erfüllt die Erwartung aus REGELN-LASTGANG-WERT.md.
