---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-12-07-1400-pv-monteur-restpunkte
---
# Was soll passieren
Vollständiger Testlauf von `release-2026-12-07-diagnose` im Worktree `.wt-diagnose`, **Teile 17 bis 24 von 24**: `npm run test:teil -- k/24` je Teil **nacheinander, nie parallel**, je `timeout 270`. Nichts ändern außer: ist ein Test eindeutig durch `diagnose` rot und in unter 5 min mit Begründung zu beheben, beheben und committen (Release-Zweig nachziehen). Rückmeldung spätestens nach 25 min.

# Abnahmekriterien
Tabelle je Teil: Dateien, ok, rot, Abbruch ja/nein; jeder rote Test mit Einschätzung (durch `diagnose` / Altlast) und ob behoben. Bei Abbruch (124) die Dateien des Teils nennen, die nicht mehr liefen.
