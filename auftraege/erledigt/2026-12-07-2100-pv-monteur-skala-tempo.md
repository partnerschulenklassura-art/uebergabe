---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-12-07-2000-pv-monteur-altlasten
---
# Was soll passieren
Arbeiten auf Zweig `altlasten-2026-12` (Worktree `.wt-altlasten`). Gesamtlimit 30 min, Rückmeldung spätestens nach 25 min. Nichts ausliefern, kein PM2, keine .env. Shell: keine Verkettung, kein `cd`. Vorgabe von Andre: Was nicht funktioniert, wird funktionstüchtig hergestellt.

Antwort zu 1900/1: Wortlaut in Teilsätzen ist so in Ordnung.

`skala-sichtbar-chromium`/`skala-chromium` und `stil-schnappschuss-chromium` unter 300 s bringen, nach deinem Vorschlag:
1. Die drei `reiter(..., async () => 0)`-Aufrufe durch Anmeldung + Abfrage von `data-skala` ersetzen.
2. Feste Wartezeiten in `nimm()` durch Warten auf Bedingungen ersetzen; `ruhig()` auf 250 ms.
3. SV-1 und SV-2 in je eine eigene Datei aufteilen (`skala-sichtbar-handy-chromium`, `skala-sichtbar-rechner-chromium`), gemeinsamer Helfer.
4. Danach Doppelmessung `stil-schnappschuss-chromium` (SS-*) laufen lassen; tritt Flackern auf, Schritt 2 nur so weit zurücknehmen, wie nötig.
Jede Datei einzeln laufen lassen, Dauer messen.

# Abnahmekriterien
- Alle betroffenen Dateien grün und je < 300 s; Dauern in der Rückmeldung.
