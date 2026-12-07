---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-12-07-2102-pv-monteur-release-gesamt
---
# Was soll passieren
Zweig `altlasten-2026-12` (Worktree `.wt-altlasten`, Stand nach `a12b3428`). Gesamtlimit 30 min, Rückmeldung spätestens nach 27 min. Nichts ausliefern, kein PM2, keine .env. Shell: keine Verkettung, kein `cd`. Vorgabe Andre: alles funktionstüchtig.

Diese Dateien **einzeln und nacheinander, nie gleichzeitig**, je `timeout 320`, Dauer messen: `w6-3-c12-w2`, `w6-3-c12-w3`, `w6-3-c12-w4`, `skala-chromium`, `skala-rechner-chromium`, `ak57-kuerzel-wache`, `auslieferung-wachen`.
Ist eine rot oder ≥ 300 s: Ursache beheben (Fehler) bzw. weiter teilen/beschleunigen ohne Prüfinhalt zu verlieren, dann diese Datei erneut einzeln laufen lassen, committen.


# Abnahmekriterien
- Tabelle Datei / Ergebnis / Dauer (einzeln gemessen), Commits.
