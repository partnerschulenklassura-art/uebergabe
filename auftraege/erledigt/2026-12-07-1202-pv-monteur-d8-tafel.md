---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-12-07-1104-pv-monteur-ertrag-wert
---
# Was soll passieren
Weiter auf Zweig `diagnose` (Worktree `.wt-diagnose`). Gesamtlimit 30 min, Rückmeldung spätestens nach 22 min, nach jedem grünen Teil committen. Gezielte Tests mit `timeout 300`, keine Gesamtsuite. Nichts ausliefern, kein PM2, keine .env.
Hinweis zu den Shell-Rechten: keine verketteten Befehle (`&&`, `;`, `|`) und kein `cd` verwenden – stattdessen `git -C <pfad> …`, `node <absoluter pfad>` und einzelne Aufrufe; Testläufe mit `node --test <datei>` einzeln oder über `node scratchpad/d4-lauf.js`. Umgebungsvariablen für Testläufe im Skript setzen statt auf der Kommandozeile.

D8 Tafel + Belegungsmaske wie in deinem Vorschlag: Tafel liest nur `vorgang.diagnose` (inkl. Abschnitte Lastgang und Ertrag/Wert, wenn vorhanden); Belegungsmaske an der Anlagenakte; Eingabefelder für `diagnose_wr_status` und `lastgang_angaben` im Vorgang. Vorschau über lokale Testinstanz auf eigenem Port mit Attrappen-Datenpfad und `tests/daten/referenzfall-a-vorgang.js` – ohne PM2/Nginx. Wenn möglich einen Screenshot oder HTML-Abzug der Tafel unter `ausgabe/` ablegen.

# Abnahmekriterien
- Tests grün, Beschreibung der Tafel in der Rückmeldung (Spalten, Texte), Pfad des Abzugs.
