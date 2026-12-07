---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-12-07-2000-pv-monteur-altlasten
---
# Was soll passieren
Arbeiten auf Zweig `altlasten-2026-12` (Worktree `.wt-altlasten`). Gesamtlimit 30 min, Rückmeldung spätestens nach 25 min. Nichts ausliefern, kein PM2, keine .env. Shell: keine Verkettung, kein `cd`. Vorgabe von Andre: Was nicht funktioniert, wird funktionstüchtig hergestellt.

1. Falls aus 2100/2101 noch etwas offen ist: zuerst das fertigstellen (gleiche Vorgaben).
2. Wenn `altlasten-2026-12` vollständig grün ist (alle bisher roten bzw. Zeitlimit-Dateien einzeln grün, `dateigrenzen`, `gate-delta-nr196-server`, Diagnose-Referenzfälle): `release-2026-12-07-diagnose` per Fast-Forward auf `altlasten-2026-12` setzen – ein gemeinsames Release.
3. `scripts/diagnose-online.sh` mit `bash -n` prüfen (falls erlaubt) und gegen den Release-Stand lesen.
4. Rückmeldung: Endstand des Release-Zweigs, Liste aller seit Live-Stand enthaltenen Commits (kurz), der Ausroll-Befehl und die Freigabeliste.

# Abnahmekriterien
- Release-Zweig enthält Diagnose + Altlasten, alles grün; Ausroll-Befehl genannt (nicht ausgeführt).
