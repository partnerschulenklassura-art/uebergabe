---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-12-07-1403-pv-monteur-testsuite-3
---
# Was soll passieren
Der Testlauf in Teilen passt nicht in die Zeitfenster (langsame Einzeldateien halten ganze Teile auf). Neuer Weg:
- Skript `scratchpad/vollauf.js`: führt **jede** Testdatei von `npm test` einzeln aus (`node --test <datei>`), höchstens 3 gleichzeitig, je Datei Zeitlimit 300 s, Umgebung wie `npm test`. Ergebnis je Datei (ok/rot/Zeitlimit, Dauer, rote Testnamen) laufend in `scratchpad/vollauf-ergebnis.json` und am Ende `scratchpad/vollauf-fertig.txt`.
- Im Worktree `.wt-diagnose` auf dem Stand von `release-2026-12-07-diagnose` (nach Auftrag 1500) **im Hintergrund losgelöst starten** (z. B. `setsid node …` mit Ausgabe in eine Logdatei), damit er nach diesem Auftrag weiterläuft. Nicht auf das Ende warten.
- Rückmeldung nach dem Start: PID, Zahl der Dateien, geschätzte Dauer, Pfade. Keine Codeänderung außer dem Skript (nicht committen).

# Abnahmekriterien
- Lauf gestartet und läuft nach Auftragsende weiter.
