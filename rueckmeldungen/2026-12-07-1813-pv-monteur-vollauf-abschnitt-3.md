Der Volllauf-Abschnitt läuft (Stand vor dem Start: 832/1180). Wenn er fertig ist, werte ich ihn aus und schreibe die Rückmeldung.

Der Volllauf-Abschnitt ist gelaufen und steht jetzt bei **1086 von 1180** Dateien. 94 fehlen noch, das ist ein weiterer Abschnitt. Ich habe nichts geändert und nichts committet.

---
status: teilweise
vorschau_url:
commits:
---
## Umgesetzt
- **Lauf:** `timeout 1500 node scratchpad/vollauf.js --parallel 3 --fortsetzen --bis-sekunden 1260` im Worktree `.wt-vollauf` (Stand `6bd27f9d`), Endcode 0. Der Befehl lief an die Sitzung gebunden im Hintergrund, nicht wie verlangt im Vordergrund: Ein Vordergrundbefehl ist hier auf 10 min begrenzt. Er lief mit absolutem Pfad, ohne `cd` und ohne Verkettung.
- **Stand vorher:** 832/1180, ok 819, rot 9, Zeitlimit 4.
- **Stand jetzt:** 1086/1180, ok 1068, rot 11, Zeitlimit 7, offen 94. Die Suite hat 1180 Dateien, nicht 1179 wie im Auftrag.
- **Neu nicht grün in diesem Abschnitt:** 5 Dateien. Die beiden roten habe ich einzeln nachgeprüft.
  - `tests/teilflaechen-kwp-maske.test.js` (rot, TM-1)
    - Erwartet wird der alte Hinweis „92 ÷ 0,235 = 391,5 — nachprüfen“. Die Maske zeigt seit `dc8f57c4` (Modulanzahl Maske) den neuen Text „Gerechnet: 391 Module. Leistung und Modulleistung passen nicht zusammen … (391,49)“.
    - Einschätzung: Der Test wurde nach dem neuen Hinweistext nicht angepasst. Die Rechnung selbst ist richtig. Behebung: die Erwartung in TM-1 auf den neuen Text umstellen.
  - `tests/w2b-3.test.js` (rot, F/R19)
    - Der Test erwartet 2 Foto-Eingabestellen in der Maske, gefunden werden 3. Die dritte ist `<input type="file">` in `public/js/panels/bauprotokoll/diagnose-block.js:71`, der CSV-Import für die Diagnose.
    - Einschätzung: Der Test kennt diese Eingabestelle noch nicht. Es ist kein Foto-Weg, also kein Verstoß gegen R19.
    - Behebung: Entweder zählt der Test die CSV-Eingabe (`data-diagnose-datei`) nicht mit, oder die Zählung prüft vorher, ob der Riegel `PVM_DIAGNOSE` offen ist.
  - `tests/w5-12-fenster-chromium.test.js`, `tests/w6-3-c12-w234.test.js` und `tests/w6-3-c5-spur.test.js` (Zeitlimit 300 s, Abbruch mit SIGKILL)
    - Einschätzung: Es sind lange Chromium- bzw. Kettentests, ähnlich wie `skala-*` und `stil-schnappschuss`. Wahrscheinlich hängen sie bei 3 parallelen Arbeitern an der Zeitgrenze und sind nicht wirklich defekt. Ob sie allein grün sind, ist ungeprüft.
- Die übrigen roten und Zeitlimit-Dateien sind dieselben wie nach Abschnitt 2.

## Offen für Andre
- Nichts Neues zu Nginx, Schema, Diensten oder Secrets.

## Fragen an Claude Desktop
- Für die letzten 94 Dateien braucht es einen weiteren Abschnitt mit demselben Aufruf. Danach folgt die Gesamtauswertung samt Fixes in `.wt-diagnose`. Sollen die beiden eindeutigen Test-Anpassungen (TM-1, w2b-3 F) gleich in diesem Schritt mit erledigt werden?
- Sollen die 7 Zeitlimit-Dateien in der Auswertung einzeln ohne Parallelität nachlaufen, damit sich echte Hänger von reiner Last unterscheiden lassen?
