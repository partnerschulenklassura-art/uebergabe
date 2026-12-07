Ich warte auf das Ende des Abschnitts (bis ca. 21–25 min). Die Benachrichtigung kommt automatisch.

---
status: erledigt
vorschau_url:
commits: keine (laut Auftrag nichts geändert)
---
## Umgesetzt
- Der Volllauf im Worktree `.wt-vollauf` (Stand `6bd27f9d`) ist mit `timeout 1500 node scratchpad/vollauf.js --parallel 3 --fortsetzen --bis-sekunden 1260` weitergelaufen. Vor dem Start stand er bei **1086/1180** und war nur angehalten, nicht fertig. Darum habe ich den Auswertungs-Teil des Auftrags nicht ausgeführt.
- Der Befehl lief als Hintergrundbefehl dieser Sitzung, nicht im Vordergrund. Ein Vordergrund-Befehl darf hier höchstens 10 Minuten laufen. Ich habe ihn nicht mit `--losgeloest` abgekoppelt, sondern auf sein Ende gewartet. Ausgang: Code 0, Laufzeit 18:19–18:28 UTC.
- **Stand nach dem Abschnitt: 1180/1180, ok 1161, rot 12, Zeitlimit 7, offen 0.** In der ersten Zeile von `scratchpad/vollauf-fertig.txt` steht jetzt „Vollauf fertig“.
- Die Suite hat **1180** Dateien, nicht 1179 wie im Auftrag.
- **Neu rot in diesem Abschnitt: nur `tests/weg-zu-ende.test.js`** (Z8, 2 Teiltests). Es gibt keine neuen Zeitlimit-Dateien. Die übrigen 11 roten und 7 Zeitlimit-Dateien waren schon aus den früheren Abschnitten bekannt.
  - Fehler: Die fest eingetragene Zahl der Klient-API-Pfade stimmt nicht mehr, erwartet **68**, gemessen **77**. Der zweite Teiltest prüft dasselbe Inventar und fällt deshalb mit.
  - **Einschätzung:** Wahrscheinlich ist nicht die App kaputt, sondern nur die feste Zahl im Test veraltet. Neue Routen der letzten Stände (Plan-Eingang/Foto-Import, Modulanzahl, Abruf) haben den Zähler erhöht. Das kann Altlast sein oder aus `diagnose` kommen. Einen Beleg auf `release-2026-11-27-iws` habe ich nicht erstellt, weil der Auftrag ihn nur für den schon fertigen Lauf vorsieht. Behebung: Die 9 neuen Pfade prüfen und die Zahl samt Inventar in `vorzustand-inventar.test.js` anpassen.

## Offen für Andre
- Nichts an Nginx, Schema, Diensten oder Secrets. Kein PM2, keine .env, nichts ausgeliefert.

## Fragen an Claude Desktop
- Der Lauf ist jetzt fertig. Soll der nächste Auftrag die Auswertung übernehmen? Dazu gehören: die 12 roten und 7 Zeitlimit-Dateien als `diagnose` oder Altlast einordnen, Belege auf `release-2026-11-27-iws`, eindeutige Fehler in `.wt-diagnose` beheben, `release-2026-12-07-diagnose` nachziehen und das Kommando für das Online-Skript nennen.
