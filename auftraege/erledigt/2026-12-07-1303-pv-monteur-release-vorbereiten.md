---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-12-07-1204-pv-monteur-lastgang-speicher
---
# Was soll passieren
Weiter auf Zweig `diagnose` (Worktree `.wt-diagnose`). Gesamtlimit 30 min, Rückmeldung spätestens nach 22 min, nach jedem grünen Teil committen. Gezielte Tests mit `timeout 300`. Nichts ausliefern, kein PM2, keine .env. Shell: keine verketteten Befehle, kein `cd`; `git -C`, absolute Pfade, `node --test <datei>`.

- Gesamtsuite in Teilen: `npm run test:teil -- k/12` für so viele Teile, wie in 25 min passen (Reihenfolge 1, 2, 3 …); Ergebnis je Teil und alle roten Tests mit Einschätzung (durch `diagnose` verursacht oder Altlast) in die Rückmeldung. Die restlichen Teile benennen.
- Release-Zweig `release-2026-12-07-diagnose` aus `diagnose` (Stichtage wie bei früheren Releases) und `scripts/diagnose-online.sh` nach Muster der bisherigen Online-Skripte: Sicherung (Daten, .env), Auslieferung nach `/root/pv-monteur-live`, `PVM_DIAGNOSE=an` setzen (Wert nicht ausgeben), `pm2 reload pv-monteur`, Gesundheitsprüfung, Probe mit Attrappe, Rückweg bei Fehler. **Nicht ausführen.**
- Rückmeldung: Gesamtliste der Commits auf `diagnose`, genau ein Befehl für Andre mit ` #` am Ende, Liste der Freigaben (neuer Bestand `lastgaenge`, neue Vorgangsfelder, `PVM_DIAGNOSE`).

# Abnahmekriterien
- Release-Zweig und Skript bereit, Testlage transparent.
