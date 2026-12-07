---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-12-07-1900-pv-monteur-abschluss
---
# Was soll passieren
Die drei Altlasten beheben, die schon live sind. **Nicht** in `release-2026-12-07-diagnose` mischen. Eigener Zweig `altlasten-2026-12` von `diagnose` (Spitze nach Auftrag 1900), eigener Worktree `.wt-altlasten`. Gesamtlimit 30 min, Rückmeldung spätestens nach 25 min. Nichts ausliefern, kein PM2, keine .env. Shell: keine Verkettung, kein `cd`.

1. `dateigrenzen`: `routes/benutzer.js` (203) und `tests/kundenbetrieb-iws.test.js` (227) sinnvoll aufteilen, Verhalten unverändert; betroffene Tests grün.
2. `gate-delta-nr196-server`: `/api/v1/cockpit` und `/api/v1/leistungscheck` (Zugriff per Schlüssel) als begründete Ausnahmen in die Wache aufnehmen; vorher prüfen, dass beide Wege ohne gültigen Schlüssel 401/403 liefern (Test).
3. `skala-chromium`: Ursache des Hängens eingrenzen (läuft auch live > 300 s). Wenn in der Zeit lösbar, beheben; sonst Befund und Vorschlag.
4. Falls Auftrag 1900 die fünf Zeitlimit-Dateien als Altlast belegt hat: kurze Einschätzung je Datei (hängt / nur langsam), keine Änderung.

# Abnahmekriterien
- Zweig `altlasten-2026-12` mit Commits, `dateigrenzen` und `gate-delta-nr196-server` grün; Befund zu `skala-chromium`.
- Vorschlag, wann/wie der Zweig ausgerollt wird (z. B. als nächstes Release nach `release-2026-12-07-diagnose`).
