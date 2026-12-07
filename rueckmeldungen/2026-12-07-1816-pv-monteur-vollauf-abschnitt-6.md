---
status: teilweise
vorschau_url:
commits: de632b69
---
## Umgesetzt
- **Den Volllauf musste ich nicht fortsetzen, er war schon fertig.** In `.wt-vollauf/scratchpad/vollauf-fertig.txt` steht **1180/1180** (nicht 1179, es gibt eine Testdatei mehr): 1161 ok, 12 rot, 7 Zeitlimit, 0 offen. Gelaufen ist er auf dem Stand 6bd27f9d. Deshalb habe ich die Auswertung gemacht und jede nicht grüne Datei auf der Spitze von `diagnose` einzeln erneut laufen lassen.
- **Schon grün durch die Commits 1800 und 1815** (bf9bab77, 049b753d): a10j-neuzeichnen, auslieferung-wachen, w2b-3, teilflaechen-kwp-maske, weg-zu-ende, heute-sprung.
- **Grün, wenn sie allein laufen** (vermutlich Ausreißer unter Last bei 3 parallelen Läufen): gate2-w2-fuss-haftet-chromium, kalt-verdeckt-sichtbar-chromium.
- **Altlast, auf `release-2026-11-27-iws` ebenfalls rot:**
  - gate-delta-nr196-server: DR-0, DR-1 und DR-2 sind rot.
  - dateigrenzen: `routes/benutzer.js` hat 203 Zeilen, `tests/kundenbetrieb-iws.test.js` 227. Beide Dateien stammen aus dem Kundenbetrieb IWS und sind auf `diagnose` unverändert.
- **Fehler aus `diagnose`, behoben (de632b69):** schritt-assistent SA-1/SA-2 erwarteten 575 Einträge in der Wissensbasis, es waren 595.
  - Ursache: Die fünf Display-Messpunkte aus D4 (WR-P/U/I-DC-EINGANG, WR-I-AC, WR-ABLEITSTROM, je 4 Einträge) standen auch bei geschlossenem Riegel `PVM_DIAGNOSE` in der Wissensbasis (`lib/wissensbasis-quellen.js`). `GET /messpunkte` blendet sie bei geschlossenem Riegel aus.
  - Jetzt filtert die Wissensbasis wie die Route: geschlossen 575, offen 595 (nachgezählt). Alle 7 Tests zur Wissensbasis und d4-route-riegel sind grün. Auf iws waren schritt-assistent und saetze-klient grün, das bestätigt die Herkunft aus `diagnose`.
- **Fehler aus `diagnose`, nicht behoben:** saetze-klient SK-8 zählt 43 Hinweise über 140 Zeichen, die Grenze ist 40. Die drei neuen stehen alle in `public/js/db/diagnose/katalog.js`: zwei Maßnahmentexte (332 und 314 Zeichen, „Display prüfen … Kreuztausch …“ und „alle WR des UV abschalten …“) und eine Quellennotiz zu DG-9 (159 Zeichen). Ob man die kürzt, ist eine inhaltliche Entscheidung, siehe Fragen.
- **Zeitlimit (7 Dateien)**: karte-ag-klient, skala-chromium, skala-sichtbar-chromium, stil-schnappschuss-chromium, w5-12-fenster-chromium, w6-3-c12-w234, w6-3-c5-spur.
  - skala-chromium läuft auch allein in das Zeitlimit (270 s).
  - Keine dieser Testdateien und kein `public/css` wurde seit iws geändert. Ich schätze sie deshalb als Altlast oder hängende Browser-Probe ein. Auf iws belegt habe ich das nicht, die Grenze von 3 Altlast-Belegen war ausgeschöpft.
- **Release-Zweig:** `release-2026-12-07-diagnose` steht jetzt auf de632b69, der Spitze von `diagnose`. Kommando zum Live-Schalten (nicht ausgeführt):
  `bash <(git -C /root/pv-monteur show release-2026-12-07-diagnose:scripts/diagnose-online.sh) release-2026-12-07-diagnose`
- **Eigener Fehler:** Ein Aufruf von mir hat versehentlich `vollauf.js` aus `.wt-diagnose` gestartet. Er endete nach einer Datei. Dabei wurde die unversionierte Datei `.wt-diagnose/scratchpad/vollauf-ergebnis.json` überschrieben, der alte Inhalt ist nicht wiederherstellbar. Das maßgebliche Ergebnis in `.wt-vollauf` ist unberührt.
- Meine Prüfskripte liegen unversioniert in `/root/pv-monteur/scratchpad/` (`rote-pruefen.js`, `wb-zaehlen.js`).

## Offen für Andre
- Nichts an Nginx, Datenbank-Schema, Diensten oder Secrets. Das Online-Skript oben bitte nur nach Freigabe ausführen. Es trägt `PVM_DIAGNOSE=an` in die .env ein und macht `pm2 reload`.

## Fragen an Claude Desktop
1. **SK-8:** Sollen die drei langen Texte im Diagnose-Katalog auf höchstens 140 Zeichen gekürzt oder in eine Tabelle verschoben werden? Oder darf der Grenzwert in `saetze-klient` von 40 auf 43 steigen?
2. **Altlast dateigrenzen und gate-delta-nr196:** Sollen beide in einem eigenen Auftrag auf `kundenbetrieb`/`main` behoben werden?
3. **Zeitlimit-Dateien:** Sollen sie als eigener Auftrag auf iws belegt und untersucht werden? skala-chromium hängt reproduzierbar.
