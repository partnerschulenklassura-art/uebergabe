---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-12-07-1104-pv-monteur-ertrag-wert
---
# Was soll passieren
Weiter auf Zweig `diagnose` (Worktree `.wt-diagnose`). Gesamtlimit 30 min, Rückmeldung spätestens nach 22 min, nach jedem grünen Teil committen. Gezielte Tests mit `timeout 300`, keine Gesamtsuite. Nichts ausliefern, kein PM2, keine .env.
Hinweis zu den Shell-Rechten: keine verketteten Befehle (`&&`, `;`, `|`) und kein `cd` verwenden – stattdessen `git -C <pfad> …`, `node <absoluter pfad>` und einzelne Aufrufe; Testläufe mit `node --test <datei>` einzeln oder über `node scratchpad/d4-lauf.js`. Umgebungsvariablen für Testläufe im Skript setzen statt auf der Kommandozeile.

Lastgang speichern: **eigener Bestand `lastgaenge`** (eigene JSON-Datei über die vorhandenen Speicherfunktionen, Bezug `auftrag_id`, Mandant `firma_id`), nicht als Feld am Auftrag – die Knotengrenze in `lib/validierung.js` bleibt unverändert. Werte kompakt speichern (z. B. Spalten-Arrays). Route für Import-Vorschau/Übernahme hinter `PVM_DIAGNOSE`; die Neubewertung bekommt den Lastgang des Auftrags, damit `vorgang.diagnose.lastgang` gerechnet wird; Abschnitt in der Tafel (falls D8 fertig).
Falls das als Datenbank-Schema-Eingriff gilt: Code und Tests auf dem Zweig bauen, Freigabe unter „Offen für Andre“ nennen.
Am Ende: Gesamtliste aller Commits auf `diagnose` und der Befehl zum späteren Ausrollen (nicht ausführen).

# Abnahmekriterien
- Lastgang-Referenzfall über Import → Speicher → Neubewertung → PDF grün.
