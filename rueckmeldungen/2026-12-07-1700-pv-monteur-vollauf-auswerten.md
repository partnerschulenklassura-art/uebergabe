---
status: teilweise
vorschau_url:
commits: 335086a6, 6bd27f9d
---
## Umgesetzt

**1. Stand Volllauf:** Der Lauf vom Auftrag 1501 (PID 3947087) ist schon um 14:08 UTC gestorben, 68 s nach dem Start, nach 5 von 1179 Dateien (alle ok). Eine `vollauf-fertig.txt` gibt es nicht, auch keinen Abbruchvermerk. Er wurde offenbar mit der aufrufenden Sitzung beendet. Ich habe ihn um 16:03 in einem eigenen, abgekoppelten Worktree `.wt-vollauf` (Stand a31b70c0) neu gestartet. Die Dateien rund um `diagnose` kamen zuerst dran. So blieb `.wt-diagnose` für die Fixes frei.

Fortschritt um 16:20: **126/1179**, rund 2,5 h für alle Dateien. Der Lauf ist nicht fertig.

| Dateien gesamt | erledigt | ok | rot | Zeitlimit |
|---|---|---|---|---|
| 1179 | 126 | 119 | 4 | 3 |

| Datei | Einschätzung | Status |
|---|---|---|
| `ak57-kuerzel-begriffe` (BK-2) | durch `diagnose`: die 17 Dateien gibt es auf `release-2026-11-27-iws` nicht | **behoben** (335086a6), 4/4 grün |
| `ak57-kuerzel-wache` (A1) | durch `diagnose`: „§ 33“ in `lib/regelwerk/eeg-verguetung.js`, die Datei gibt es nur auf `diagnose` | **behoben**: jetzt „Paragraf 33 EEG 2009“, 9/9 grün |
| `dateigrenzen` | `messung-geraet-vor-wert-f5` (204 Zeilen) durch `diagnose`. `routes/benutzer.js` (203) und `kundenbetrieb-iws.test.js` (227) haben auf dem Release-Zweig dieselbe Zeilenzahl | f5 **behoben** (RP1 in eigene Datei ausgelagert, 172 Zeilen, 5/5 grün). Rest **Altlast** |
| `a10b-e2e-karte` | Zeitlimit. Auf dem Release-Stand ebenfalls rot: nach 491 s „Zeitgrenze beim Warten auf: abgeschlossen“ | **Altlast** (belegt) |
| `a10b-e2e-erstpruefung` | Zeitlimit; dieselbe Art e2e-Gang, Testdateien auf `diagnose` unverändert | **offen**, vermutlich Altlast (nicht belegt) |
| `a10d-e2e-zweiter-vorgang` | Zeitlimit, wie oben | **offen**, vermutlich Altlast (nicht belegt) |
| `a10j-neuzeichnen` | Prüfung „nur `bauprotokoll.js#render` beschreibt das Panel“ schlägt an. Das kommt vermutlich von den neuen Diagnose-Panel-Dateien | **offen**: kam um 16:20, keine Zeit mehr zum Nachlaufen |

**2. Behoben in `diagnose`:** Kommentar und Test (`ertrag-wert-referenzfall-a`) für die EEG-Quelle sind angepasst. Die 17 Dateien stehen mit Begründung in `tests/begriffe-bekannt.txt`; die Ratsche A1 findet in ihnen nichts.

**3. WR-I-AC:** a31b70c0 hatte „Gesamt“ nur als erste Option in der Auswahl der Karte. Neu in 6bd27f9d: In der Leiterzeile steht jetzt der Knopf **„+ Gesamt“** vor L1/L2/L3. Er legt einen Entwurf ohne Leiter an, also für den Gesamtwert. Ein erfasster Gesamtwert erscheint als „Gesamt 12 A · erfasst“, ein offener als „Gesamt — (Entwurf)“. Messpunkte ohne `leiter_frei` bleiben unverändert. Ein neuer Test ist grün; `ac-leiter-oberflaeche` und `a10b-h2a-fester-leiter` sind ebenfalls grün.

**4. Release-Zweig:** Nicht nachgezogen, weil der Volllauf nicht beendet ist.

## Offen für Andre
- **Der Volllauf braucht einen Start außerhalb der Watcher-Sitzung**, zum Beispiel in tmux oder screen: `node scratchpad/vollauf.js --parallel 3` im Worktree `.wt-vollauf`. Der jetzige Lauf läuft in meiner Sitzung und endet sehr wahrscheinlich mit ihr. Der Zwischenstand steht in `.wt-vollauf/scratchpad/vollauf-ergebnis.json`.
- Die Worktrees `.wt-vollauf` und `.wt-release-probe` (beide abgekoppelt, nur zum Testen) können nach dem Lauf weg.

## Fragen an Claude Desktop
- Für Altlast-Belege brauchen die e2e-Dateien mehr als 300 s. Sollen sie im Volllauf ein eigenes Limit bekommen, etwa 600 s, oder getrennt laufen?
- Welcher Release-Zweig ist mit „nachziehen“ gemeint: ein neuer `release-2026-12-…-diagnose` oder `release-2026-11-27-iws`?
- Darf `vollauf.js` einen Fortsetzungsmodus bekommen, der erledigte Dateien überspringt? Dann verlieren Neustarts den Stand nicht mehr.

(Claude Code beendet mit Fehler/Timeout – siehe Server-Log)
