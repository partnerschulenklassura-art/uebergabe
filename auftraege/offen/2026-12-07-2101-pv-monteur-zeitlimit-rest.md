---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-12-07-2000-pv-monteur-altlasten
---
# Was soll passieren
Arbeiten auf Zweig `altlasten-2026-12` (Worktree `.wt-altlasten`). Gesamtlimit 30 min, Rückmeldung spätestens nach 25 min. Nichts ausliefern, kein PM2, keine .env. Shell: keine Verkettung, kein `cd`. Vorgabe von Andre: Was nicht funktioniert, wird funktionstüchtig hergestellt.

`w5-12-fenster-chromium`, `w6-3-c12-w234`, `w6-3-c5-spur` je einzeln mit 600 s auf `altlasten-2026-12` laufen lassen (nacheinander). Hängt eine Datei oder ist sie rot: Ursache eingrenzen und beheben. Ist sie nur langsam (> 300 s): beschleunigen oder sinnvoll in zwei Dateien teilen, bis < 300 s, ohne Prüfinhalt zu verlieren. Zeit reicht nicht für alle drei: der Reihe nach, Rest benennen.

# Abnahmekriterien
- Je Datei: grün, Dauer, ggf. Änderung + Commit.
