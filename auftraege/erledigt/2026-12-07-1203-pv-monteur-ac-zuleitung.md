---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-12-07-1104-pv-monteur-ertrag-wert
---
# Was soll passieren
Weiter auf Zweig `diagnose` (Worktree `.wt-diagnose`). Gesamtlimit 30 min, Rückmeldung spätestens nach 22 min, nach jedem grünen Teil committen. Gezielte Tests mit `timeout 300`, keine Gesamtsuite. Nichts ausliefern, kein PM2, keine .env.
Hinweis zu den Shell-Rechten: keine verketteten Befehle (`&&`, `;`, `|`) und kein `cd` verwenden – stattdessen `git -C <pfad> …`, `node <absoluter pfad>` und einzelne Aufrufe; Testläufe mit `node --test <datei>` einzeln oder über `node scratchpad/d4-lauf.js`. Umgebungsvariablen für Testläufe im Skript setzen statt auf der Kommandozeile.

Neue Regeln **AZ-1 bis AZ-5** (AC-Zuleitung, Spannungsfall unter Last) nach `projekte/pv-monteur/diagnose/REGELN-AC-ZULEITUNG.md` im Übergabe-Repo. Andocken an die vorhandenen AC-Messpunkte (U L-N, U L-L) und das Fehlerbild FB-04 AC-Zuleitung (`regelwerk/pfade-fehlerbild.js`); Messreihe je Messort mit Laststufe als Vorgangsdaten (Riegel `PVM_DIAGNOSE`). Reine Rechnung `public/js/db/diagnose/ac-zuleitung.js`, Ursache U-AC-ADER / U-AC-N und Maßnahme M-AC-ADER in den Katalog, Anzeige im PDF-Anhang (und in der Tafel, falls D8 fertig).
Test `tests/ac-zuleitung-referenzfall-a.test.js` mit den Werten aus der Erwartung; ausdrücklich prüfen, dass die alte Regel 210 V als „in Ordnung“ gewertet hätte und AZ-1/AZ-2 den Fehler trotzdem finden.

# Abnahmekriterien
- Erwartung Referenzfall A erfüllt, Tests grün.
