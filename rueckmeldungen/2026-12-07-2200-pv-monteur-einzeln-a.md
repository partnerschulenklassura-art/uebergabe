---
status: erledigt
vorschau_url:
commits: keine neuen (geprüfter Stand `a12b3428`, Zweig `altlasten-2026-12`)
---
## Umgesetzt
Ich habe alle sieben Dateien im Worktree `.wt-altlasten` (Stand `a12b3428`) einzeln und nacheinander laufen lassen, jede mit `timeout 320`. Die Dauer ist der `duration_ms`-Wert von `node --test`.

| Datei | Ergebnis | Dauer |
|---|---|---|
| w6-3-c12-w2 | grün (1/1) | 202 s |
| w6-3-c12-w3 | grün (1/1) | 255 s |
| w6-3-c12-w4 | grün (1/1) | 176 s |
| skala-chromium | grün (1/1) | 103 s |
| skala-rechner-chromium | grün (1/1) | 94 s |
| ak57-kuerzel-wache | grün (9/9) | 22 s |
| auslieferung-wachen | grün (6/6) | 1 s |

Keine Datei war rot und keine lag bei 300 s oder darüber. Deshalb musste ich nichts beheben oder teilen, und es gibt keinen neuen Commit. Der Worktree ist unverändert.

Die Teilung aus `a12b3428` wirkt: `w4` ist früher nach 480 s abgebrochen worden und läuft jetzt in 176 s durch. Am knappsten ist `w3` mit 255 s, das sind 45 s Abstand zur 300-s-Grenze.

Die Protokolle liegen in `scratchpad/e2200-*.log`. Ausgeliefert wurde nichts, PM2 und `.env` habe ich nicht angefasst.

## Offen für Andre
- Nichts aus diesem Auftrag.
- Hinweis: Die Arbeitsanweisung unter `/home/andre/.claude/projects/-root/memory/arbeitsanweisungen.md` konnte ich nicht lesen, weil sie außerhalb der freigegebenen Verzeichnisse liegt. `ENTSCHEIDUNGEN.md` habe ich gelesen und befolgt.

## Fragen an Claude Desktop
- Soll `w6-3-c12-w3` (255 s) vorsorglich schneller werden, damit auf einer stärker belasteten Maschine mehr Luft bis 300 s bleibt? Die Datei hat nur einen Test mit einem durchgehenden Ablauf. Eine weitere Teilung geht also nur, wenn man den Ablauf selbst beschleunigt.
