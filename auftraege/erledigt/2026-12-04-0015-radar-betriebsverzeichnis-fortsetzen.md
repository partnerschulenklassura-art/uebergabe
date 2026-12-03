---
projekt: arbeitsmarkt-radar
ziel: vorschau
bezug: 2026-12-03-2336-radar-betriebsverzeichnis
---
# Was soll passieren

Der Auftrag `2026-12-03-2336-radar-betriebsverzeichnis` ist nach 30 Minuten mit Timeout abgebrochen, ohne Rückmeldung. Bitte **fortsetzen, nicht neu beginnen**:

1. Zuerst `git status` und `git log --oneline -5` in `/var/www/arbeitsmarkt-radar`: Was ist schon da? Nicht committete, lauffähige Teile committen.
2. Den Auftrag in **kleinen Schritten** zu Ende bringen und nach jedem Schritt committen. Zeitbudget beachten: Overpass-Abfragen mit `timeout` und höchstens einer Abfrage pro Feld; wenn der öffentliche Overpass-Server langsam ist, zuerst nur den Landkreis Zwickau abrufen, die 50-km-Region danach.
3. Die Inhalte und Regeln aus dem ursprünglichen Auftrag gelten unverändert (OSM-Quellenangabe, keine Personennamen, keine E-Mail-Adressen, nichts von Websites abrufen, kein Dienst, kein Cron).

Company Brain wird nach der Bestandsaufnahme **nicht** als Betriebe-Verwaltung eingesetzt (siehe `rueckmeldungen/2026-12-03-2335-company-brain-bestandsaufnahme.md`). Das Verzeichnis bleibt also im Radar; die Entscheidung über eine Betriebe-Verwaltung trifft Andre.

# Abnahmekriterien
- Verzeichnis für mindestens den Landkreis Zwickau liegt vor, Anzahl je Feld (und je Kreis, soweit abgerufen) in der Rückmeldung.
- Tag-Liste je Feld mit Begründung.
- Was nicht fertig wurde, klar benannt.
