---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-12-07-1700-pv-monteur-vollauf-auswerten
---
# Was soll passieren
Gesamtlimit 30 min, Rückmeldung spätestens nach 24 min. Nichts ausliefern, kein PM2, keine .env. Shell: keine verketteten Befehle, kein `cd`.

## Antworten
- Release-Zweig = `release-2026-12-07-diagnose` (auf die Spitze von `diagnose` nachziehen, sobald der Volllauf grün bzw. nur Altlasten zeigt).
- e2e-Dateien (`a10b-e2e-*`, `a10d-e2e-*` u. ä.): eigenes Zeitlimit 600 s im Volllauf.
- Fortsetzungsmodus: ja.

## Aufgaben
1. `vollauf.js` (in `.wt-vollauf`): Option `--fortsetzen` (überspringt Dateien mit Ergebnis in `vollauf-ergebnis.json`), Option `--bis-sekunden N` (startet nach N Sekunden keine neue Datei mehr, wartet auf laufende, schreibt Ergebnis und endet sauber). e2e-Limit 600 s.
2. `.wt-vollauf` auf die Spitze von `diagnose` bringen (inkl. 335086a6, 6bd27f9d); bisher grüne Ergebnisse von Dateien, die sich seither nicht geändert haben, behalten, geänderte Dateien aus dem Ergebnis entfernen.
3. `a10j-neuzeichnen` prüfen und beheben, wenn durch die Diagnose-Panels verursacht (in `.wt-diagnose`, committen).
4. Danach im Vordergrund `node scratchpad/vollauf.js --parallel 3 --fortsetzen --bis-sekunden 600` laufen lassen.

# Abnahmekriterien
- Stand n/1179, rote/Zeitlimit-Dateien mit Einschätzung.
