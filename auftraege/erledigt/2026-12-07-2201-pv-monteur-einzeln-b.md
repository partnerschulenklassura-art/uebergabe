---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-12-07-2102-pv-monteur-release-gesamt
---
# Was soll passieren
Zweig `altlasten-2026-12` (Worktree `.wt-altlasten`, Stand nach `a12b3428`). Gesamtlimit 30 min, Rückmeldung spätestens nach 27 min. Nichts ausliefern, kein PM2, keine .env. Shell: keine Verkettung, kein `cd`. Vorgabe Andre: alles funktionstüchtig.

Diese Dateien **einzeln und nacheinander, nie gleichzeitig**, je `timeout 320`, Dauer messen: `stil-schnappschuss-chromium`, `stil-schnappschuss-rechner-chromium`, `stil-schnappschuss-ss56-chromium`, `w5-12-fenster-handy-chromium`, `w5-12-fenster-rest-chromium`, `skala-sichtbar-handy-chromium`.
Ist eine rot oder ≥ 300 s: Ursache beheben (Fehler) bzw. weiter teilen/beschleunigen ohne Prüfinhalt zu verlieren, dann diese Datei erneut einzeln laufen lassen, committen.
Falls aus 2200 Dateien ohne Ergebnis blieben: diese zuerst.

# Abnahmekriterien
- Tabelle Datei / Ergebnis / Dauer (einzeln gemessen), Commits.
