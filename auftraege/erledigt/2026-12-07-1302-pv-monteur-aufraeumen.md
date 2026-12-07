---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-12-07-1204-pv-monteur-lastgang-speicher
---
# Was soll passieren
Weiter auf Zweig `diagnose` (Worktree `.wt-diagnose`). Gesamtlimit 30 min, Rückmeldung spätestens nach 22 min, nach jedem grünen Teil committen. Gezielte Tests mit `timeout 300`. Nichts ausliefern, kein PM2, keine .env. Shell: keine verketteten Befehle, kein `cd`; `git -C`, absolute Pfade, `node --test <datei>`.

- `dateigrenzen` für die eigenen Dateien grün machen: `public/js/db/diagnose/lastgang.js` (227), Funktion in `ertrag-wert.js:66` (81), `tests/diagnose-referenzfall-a.test.js` (236) aufteilen. Fremde Dateien (`routes/benutzer.js`, `tests/kundenbetrieb-iws.test.js`) nicht anfassen, aber in der Rückmeldung nennen.
- D4b-2 Rest: Filter in `/messpunkte-arbeitsgang` und im PDF-Protokoll hinter `PVM_DIAGNOSE`.
- `WR-I-AC`: Erfassung je Außenleiter über `leiter_erlaubt` (L1–L3) und Gesamt; Diagnose nutzt die Phasenwerte für AZ-2 (R ≈ ΔU/ΔI), wenn vorhanden.

# Abnahmekriterien
- Tests grün, `dateigrenzen` nur noch mit den zwei fremden Dateien rot.
