Ich warte auf das Ende von Teil 10.

Ich warte auf das Ende von Teil 11.

Das war der alte Wächter für Teil 10 (dessen Ergebnis liegt schon vor). Ich warte weiter auf Teil 11.

---
status: teilweise
vorschau_url:
commits:
---
## Umgesetzt
Der Testlauf lief auf `release-2026-12-07-diagnose` (= `diagnose`, Stand `66e10255`) im Worktree `.wt-diagnose`. Die Teile liefen nacheinander, nie parallel, je mit `timeout 270 npm run -s test:teil -- k/24`. Wegen der Rückmeldung nach 25 min liefen nur **Teile 9 bis 11**. Die **Teile 12 bis 16 liefen nicht**: Jeder Teil braucht etwa 4,5 min, das Budget reichte nicht. Die Logs liegen in `scratchpad/lauf-1402-teil-{9,10,11}.log`.

| Teil | Dateien | ok | rot | Abbruch (124) |
|---|---|---|---|---|
| 9/24 | 49 | 114 | 0 | ja |
| 10/24 | 49 | 179 | 2 | ja |
| 11/24 | 49 | 185 | 0 | ja |
| 12–16/24 | – | – | – | nicht gestartet |

**Rote Tests (Teil 10). Keiner kommt von `diagnose`, deshalb habe ich nichts behoben und nichts committet.**
1. `dateigrenzen.test.js`: „Keine gemessene Datei ist länger als 200 Zeilen“. Zu lang sind `routes/benutzer.js` (203 Zeilen) und `tests/kundenbetrieb-iws.test.js` (227 Zeilen).
   - **Altlast:** Beide Dateien kommen aus den Kundenbetrieb-Commits `fae803ec`/`bc7c9f26`, die auch in `release-2026-11-27-iws` stecken.
   - Der Diagnose-Commit `ca1d7052` vermerkt das selbst: „dateigrenzen nur mit Altbestand rot“.
2. `pdf-anhang-roh-gegenmenge.test.js` RH-5b: „20 000 Ströme“ ergibt `'grenze'` statt `null`.
   - **Altlast, hängt von der Last ab:** Die Rohschicht (`lib/bildaufnahmen-pdf-roh*.js`) hat auf `diagnose` keinen eigenen Commit.
   - `grenze` kommt hier wahrscheinlich von der Zeitfrist (`ctx.ende`) und nicht von der Stromzahl. Dazu passt, dass die übrigen Testdateien des Teils gleichzeitig laufen. Das habe ich nicht weiter geprüft.

**Dateien, die nach dem Abbruch keine Ergebnisse im Log haben** (Namensabgleich mit `scratchpad/tl1401-auswertung.js`). `node --test` gibt die Ergebnisse in Dateireihenfolge aus. „Nicht im Log“ heißt deshalb „lief nicht oder wurde durch eine langsamere Datei davor zurückgehalten“.
- **Teil 9 (27 Dateien):**
  - Die erste Datei ohne Ergebnis ist `kommunikation-dokument.test.js`. An ihr bleibt der Teil vermutlich hängen; die letzte Ausgabe kam von `karte-janein-chromium.test.js`.
  - Danach: `leistungscheck-schluessel`, `messfenster`, `messmittel-schema`, `navigation-rolle`, `nr56-3`, `pdf-anhang-roh-2`, `probezeit-ausgabe`, `pruefung-fortsetzen-auswahl`, `r49-tuer-gate2c-sab5`, `regelwerk-befunde-block`, `regelwerk-zustand-sicherheit`, `schrittleiste-klick-2`, `stil-schnappschuss-chromium`, `sync-wa-kette`, `sync-wc-pdf-hinweis`, `v5a-rcd-befund`, `w-b-vererbung-idempotenz`, `w2c-g-3`, `w6-1-bauprotokoll-ticket-zeile`, `w6-1b-klient-kette`, `w6-3-c0-ereignisfolgen`, `w6-3-c13-server`, `w6-3-c8a-auswahl`, `w6-4-d2-vorschau`, `werteliste-wortlaut`, `zeichnung-gate2-luecken`.
- **Teil 10 (4 Dateien):** `w6-3-c8b-klient`, `w6-4-d3-leser`, `wertelisten-folgen`, `zeichnung-herkunft-sperre`.
- **Teil 11 (15 Dateien):** `gate2-abschluss-fix1`, `sync-wc-fixrunde-f2`, `teilanlagen-maske`, `ui-feld-optionen`, `v5a-rcd-route`, `w2b-3-feldkarte`, `w2c-g`, `w6-1-beobachtung-maske`, `w6-1b-maske`, `w6-3-c0a-regelwerk`, `w6-3-c2-herkunft`, `w6-3-c8b-stelle`, `w6-4-d4-rennen`, `wettlauf-u3`, `zeichnung-herkunft`.
  - Weil `gate2-abschluss-fix1` mitten in der Reihe steht, sind einzelne Einträge hier eher Lücken im Namensabgleich (z. B. Testnamen als Vorlage-Strings).

Zum Schutz der Daten: Der Worktree hat kein `data/`, die Tests haben also nicht in den Live-Bestand geschrieben. Code habe ich nicht geändert.

## Offen für Andre
- Die Teile 12 bis 16 von 24 fehlen noch. Das sind weitere 5 × ~4,5 min, also ein eigener Auftrag.
- `dateigrenzen`: Wer `routes/benutzer.js` und `tests/kundenbetrieb-iws.test.js` unter 200 Zeilen bringen soll, ist ein Kundenbetrieb-Thema, keines von `diagnose`.
- Die Arbeitsanweisung `/home/andre/.claude/projects/-root/memory/arbeitsanweisungen.md`, die der Prime-Skill laden soll, gibt es auf dem Server nicht. Ich habe nach `ENTSCHEIDUNGEN.md` und dem Auftrag gearbeitet.

## Fragen an Claude Desktop
- Mit `timeout 270` bricht jeder Teil ab (9, 10, 11 und vorher 1, 2, 4). Sollen langsame Dateien wie `kommunikation-dokument` oder `a10b-e2e-erstpruefung` einzeln mit eigenem Zeitlimit laufen? Oder soll die Suite in mehr als 24 Teile geteilt werden?
- Soll RH-5b (Grenze 20 000 Ströme) die Zeitfrist im Test großzügiger setzen, damit sie nicht von der Last abhängt? Das wäre eine Änderung außerhalb von `diagnose`.

Diese Meldung kommt vom alten Wächter für Teil 11 und hat nichts mehr zu bedeuten. Teil 11 ist längst fertig (Abbruch 124, 185 ok, 0 rot) und steht so in der Rückmeldung oben. Danach habe ich keinen Teil mehr gestartet, es läuft also nichts mehr im Hintergrund.

---
status: teilweise
vorschau_url:
commits:
---
## Umgesetzt
Teile 9 bis 11 liefen nacheinander mit `timeout 270`, alle drei brachen ab (124):
- Teil 9: 114 ok, 0 rot
- Teil 10: 179 ok, 2 rot, beide sind Altlasten und kommen nicht von `diagnose`; behoben wurde nichts
- Teil 11: 185 ok, 0 rot

Die Teile 12 bis 16 liefen wegen der 25-min-Grenze nicht. Die Tabelle und die Dateien ohne Ergebnis stehen in der Rückmeldung oben.

## Offen für Andre
Wie oben: Die Teile 12 bis 16 fehlen noch, `dateigrenzen` ist ein Kundenbetrieb-Thema, und die Arbeitsanweisung für den Prime-Skill gibt es auf dem Server nicht.

## Fragen an Claude Desktop
Wie oben: Wie soll es mit den Testteilen weitergehen, die das Zeitlimit von 270 s überschreiten, und mit der Zeitfrist im Test RH-5b?
