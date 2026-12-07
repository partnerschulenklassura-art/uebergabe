Ich warte noch auf diese Nachläufe auf `diagnose`: a10j, kalt-verdeckt und die 7 Zeitlimit-Dateien. Ausgewertet sind schon 11 der 19 nicht grünen Dateien: 7 sind jetzt grün, 2 sind Altlast, 1 ist eine offene Entscheidung (SK-8) und 1 ist durch den Nachlauf überholt.

Gut: kalt-verdeckt ist grün. Es fehlen noch a10j und die 7 Zeitlimit-Dateien.

a10j ist grün. Jetzt laufen nur noch die 7 Zeitlimit-Dateien.

karte-ag-klient ist grün (260,6 s). Es fehlen noch 6 Zeitlimit-Dateien.

Ich habe `skala-chromium` gegen den Live-Release (`.wt-release-probe`) gestartet. Das ist der dritte Altlast-Beleg.

`w6-3-c5-spur` hat auch einzeln das Limit von 300 s erreicht, ohne Meldung zu einem fehlgeschlagenen Test. Es bleibt also beim Zeitlimit. Die Datei ist seit dem Live-Release unverändert. Ich warte auf die restlichen Ergebnisse.

`skala-sichtbar-chromium` hat auch einzeln das Limit von 300 s erreicht. Ich warte weiter.

Die Hintergrundläufe melden sich selbst, sobald sie fertig sind. Ich warte darauf.

`skala-chromium` erreicht auch auf dem Live-Release das Limit von 300 s. Das ist also Altlast und kommt nicht aus `diagnose`. Offen sind noch `w6-3-c12-w234`, `stil-schnappschuss-chromium` und `w5-12-fenster-chromium`.

`w6-3-c12-w234` hat ebenfalls das Limit erreicht. Offen sind noch `stil-schnappschuss` und `w5-12-fenster` aus Gruppe B.

---
status: teilweise
vorschau_url:
commits: keine neuen (Spitze von `diagnose` und `release-2026-12-07-diagnose` bleibt de632b69)
---
## Umgesetzt
Der Volllauf war schon fertig, deshalb habe ich keinen neuen Abschnitt gestartet. Stand: **1180/1180 Dateien**, davon 1161 ok, 12 rot, 7 Zeitlimit, offen 0. Gelaufen ist er auf 6bd27f9d. Der Auftrag rechnet mit 1179, der Lauf hat 1180 gezählt. Ich habe stattdessen die Auswertung gemacht: Jede der 19 nicht grünen Dateien lief einzeln auf der Spitze von `diagnose` (de632b69) noch einmal.

- **Jetzt grün (11):**
  - Schon durch die Commits 1800, 1815 und 1816 behoben: a10j-neuzeichnen, auslieferung-wachen, schritt-assistent, teilflaechen-kwp-maske, w2b-3, weg-zu-ende.
  - Waren nur im Volllauf rot, weil die Maschine stark belastet war: gate2-w2-fuss-haftet-chromium, heute-sprung, kalt-verdeckt-sichtbar-chromium.
  - Waren im Volllauf über dem Zeitlimit: karte-ag-klient (jetzt 261 s).
  - saetze-klient: SK-5 ist jetzt grün, SK-8 bleibt rot (siehe unten).
- **Altlast, auf `release-2026-11-27-iws` genauso rot (3 Belege):**
  - dateigrenzen: `routes/benutzer.js` hat 203 Zeilen, `tests/kundenbetrieb-iws.test.js` 227. Beide Dateien sind auf dem Release und auf `diagnose` gleich.
  - gate-delta-nr196-server: `/api/v1/cockpit` und `/api/v1/leistungscheck` stehen nicht in der Liste der anmeldefreien Wege des Tests. Beide kamen mit Cockpit und Leistungscheck dazu.
  - skala-chromium: erreicht auch auf dem Release das Limit von 300 s.
- **Aus `diagnose`, aber nicht eindeutig zu beheben:** saetze-klient SK-8 zählt 43 Texte über 140 Zeichen, erlaubt sind 40. Die drei neuen stehen in `public/js/db/diagnose/katalog.js`:
  - die Herkunftsangabe zu DG-9,
  - die Maßnahme M-KREUZ, wörtlich aus REGELN-DIAGNOSE übernommen,
  - die Maßnahme M-AC-ADER.

  Kürzen würde den Wortlaut der Regeln ändern. Deshalb habe ich nichts geändert.
- **Auch einzeln über 300 s, also weiter Zeitlimit (5):** skala-sichtbar-chromium, stil-schnappschuss-chromium, w5-12-fenster-chromium, w6-3-c12-w234, w6-3-c5-spur. Die Testdateien sind seit dem Release unverändert. Ob ihre Abläufe durch `diagnose` langsamer wurden, ist nicht belegt; einen Altlast-Beleg gibt es nur für skala-chromium. Wahrscheinlich sind sie einfach zu langsam, belegt ist das nicht.
- **Release:** `release-2026-12-07-diagnose` steht bereits auf der Spitze von `diagnose` (de632b69). Nachziehen war nicht nötig.
- **Online-Skript-Kommando (nicht ausgeführt):**
  `bash <(git -C /root/pv-monteur show release-2026-12-07-diagnose:scripts/diagnose-online.sh) release-2026-12-07-diagnose`

Die Ergebnisse stehen in `scratchpad/abschnitt7-*.txt`. Kein PM2, keine .env, nichts ausgeliefert.

## Offen für Andre
- Das Online-Skript oben nach Freigabe ausführen. Es setzt `PVM_DIAGNOSE=an` in die .env und lädt pm2 neu.
- Das Release hat 3 Altlast-Rote: dateigrenzen, gate-delta-nr196-server, skala-chromium. Dazu kommen SK-8 und 4 Zeitlimit-Dateien, die ich nicht als Altlast belegen konnte.

## Fragen an Claude Desktop
1. SK-8: Soll die Grenze von 40 auf 43 steigen, weil die Maßnahmen-Texte wörtlich aus REGELN-DIAGNOSE stammen? Oder sollen die Texte in eine `begriffe-saetze`-Tabelle wandern beziehungsweise gekürzt werden?
2. Die Altlast in dateigrenzen und gate-delta-nr196 (Cockpit- und Leistungscheck-Wege in die Ausnahmen der Wache aufnehmen, `routes/benutzer.js` teilen): eigener Auftrag auf `kundenbetrieb` oder `main`?
3. Die 5 Dateien über dem Zeitlimit: Limit für diese Chromium-Dateien anheben oder eigener Auftrag zur Laufzeit?
