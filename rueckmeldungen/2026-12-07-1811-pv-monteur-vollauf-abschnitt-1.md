Der Volllauf ist ab Stand 301/1180 wieder gestartet: an die Sitzung gebunden, mit `timeout 1500` und `--bis-sekunden 1260`. Ich melde mich, sobald er fertig ist.

---
status: erledigt
vorschau_url:
commits: –
---
## Umgesetzt
- **Stand nach diesem Abschnitt: 481/1180** (vorher 301). 473 grün, 7 rot, 1 Zeitlimit, 699 noch offen. Lief von 17:03:54 bis 17:28:27 UTC.
- Die Suite hat 1180 Testdateien, nicht 1179. `vollauf-fertig.txt` gab es schon vor dem Start, aber darin stand „angehalten“ (301/1180). Der Lauf war also nicht vollständig und der Auswertungs-Zweig aus dem Auftrag kam nicht dran.
- Aufruf: `timeout 1500 node /root/pv-monteur/.wt-vollauf/scratchpad/vollauf.js --parallel 3 --fortsetzen --bis-sekunden 1260`. Das Skript bestimmt den Worktree selbst, daher ohne `cd` und ohne Verkettung. Das Werkzeug lässt Befehle im Vordergrund höchstens 10 Minuten laufen. Deshalb lief der Abschnitt nicht losgelöst, sondern an die Sitzung gebunden im Hintergrund, und ich habe auf sein Ende gewartet. Er endete sauber (Exit 0).
- Am Code wurde nichts geändert, daher gibt es keine Commits.

**Neue nicht grüne Dateien in diesem Abschnitt.** Um echte Fehler von Last-Ausreißern zu unterscheiden, habe ich die roten Dateien danach einzeln noch einmal laufen lassen.

| Datei | Einzeln erneut | Einschätzung |
|---|---|---|
| `gate-delta-nr196-server.test.js` (3 von 6 rot) | wieder rot | **Der Test ist veraltet, eine Altlast.** Vor dem Zugangs-Abgleich hängen inzwischen 6 Wege statt der erwarteten 4: dazu gekommen sind `/api/v1/cockpit` und `/api/v1/leistungscheck` (Zugriff per Schlüssel, Cockpit seit 19.11.). Deshalb fallen auch DR-1/DR-2 aus. Der Test sollte diese Wege als Ausnahmen kennen, statt dass am Code etwas geändert wird. |
| `kalt-verdeckt-sichtbar-chromium.test.js` (M-2) | wieder rot | **Echter Fehler.** Nach der verzögerten Antwort von `karte-handy-stand` wird das sichtbare Panel nicht neu gezeichnet. Er hängt vermutlich mit dem roten `a10j-neuzeichnen` aus dem ersten Abschnitt zusammen (der Riegel bei `bauprotokoll.js#render`). Ob er aus `diagnose` kommt oder schon älter ist, ist noch nicht belegt. |
| `heute-sprung.test.js` (P-S1) | einzeln grün | Wahrscheinlich ein Ausreißer, weil drei Dateien gleichzeitig liefen. |
| `gate2-w2-fuss-haftet-chromium.test.js` (L-1) | einzeln grün (24,7 s) | Wahrscheinlich ein Ausreißer, weil drei Dateien gleichzeitig liefen. |
| `karte-ag-klient.test.js` | nicht erneut laufen lassen (300 s) | Zeitlimit (300 s) erreicht. Noch unklar, ob der Test hängt oder nur langsam ist. |

Aus dem ersten Abschnitt weiter rot: `dateigrenzen`, `auslieferung-wachen`, `a10j-neuzeichnen`.

## Offen für Andre
- Nichts aus diesem Abschnitt.
- Bei rund 180 Dateien pro Abschnitt braucht der Rest noch etwa 4 Abschnitte. Schneller ginge es, wenn du den Lauf einmal außerhalb der Watcher-Sitzung startest (tmux/screen), also mit `node scratchpad/vollauf.js --parallel 3 --fortsetzen` im Ordner `.wt-vollauf`.

## Fragen an Claude Desktop
1. Soll die Wache in `gate-delta-nr196-server` die beiden Schlüssel-Wege `/api/v1/cockpit` und `/api/v1/leistungscheck` als erlaubte anmeldefreie Wege aufnehmen? Dazu käme ein eigener Test, dass diese Wege ohne gültigen Schlüssel 401 liefern. Das wäre ein Fix in `.wt-diagnose`.
2. Sollen M-2 (`kalt-verdeckt-sichtbar`) und `a10j-neuzeichnen` gemeinsam untersucht werden, mit Gegenprobe auf `release-2026-11-27-iws`? Oder erst nach dem vollständigen Lauf?
3. Das Fertig-Kriterium im Auftrag („`vollauf-fertig.txt` vorhanden“) passt nicht: Das Skript schreibt die Datei auch, wenn es nur anhält. Ob der Lauf fertig ist, zeigt nur „offen: 0“ in der Datei.
