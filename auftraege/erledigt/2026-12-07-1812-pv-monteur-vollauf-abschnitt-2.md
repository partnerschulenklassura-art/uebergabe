---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-12-07-1800-pv-monteur-vollauf-fortsetzung-einbauen
---
# Was soll passieren
Volllauf fortsetzen: im Worktree `.wt-vollauf` **im Vordergrund** `node scratchpad/vollauf.js --parallel 3 --fortsetzen --bis-sekunden 1260` (Aufruf mit `timeout 1500`). Nichts sonst ändern. Ist der Lauf schon vollständig (`vollauf-fertig.txt` vorhanden bzw. 1179/1179), stattdessen: Auswertung aller nicht grünen Dateien (durch `diagnose` / Altlast, Altlast-Beleg auf `release-2026-11-27-iws` für bis zu 3 Dateien), eindeutige `diagnose`-Fehler in `.wt-diagnose` beheben und committen, danach `release-2026-12-07-diagnose` auf die Spitze von `diagnose` nachziehen und das Online-Skript-Kommando nennen (nicht ausführen). Kein PM2, keine .env, nichts ausliefern. Shell: keine Verkettung, kein `cd`.

# Abnahmekriterien
- Stand n/1179 nach dem Abschnitt; neue rote/Zeitlimit-Dateien mit Einschätzung.
