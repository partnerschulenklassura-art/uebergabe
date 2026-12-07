---
status: teilweise
vorschau_url:
commits: 8dea4d62
---
## Umgesetzt
Der Abnahmeweg für den Lastgang-Referenzfall ist durchgehend grün: Import → Speicher → Neubewertung → PDF. Dazu kommt Commit `8dea4d62` auf `diagnose` (Worktree `.wt-diagnose`).

- **Eigener Bestand `lastgaenge`** (`lib/diagnose/lastgang-speicher.js`): Er läuft über die vorhandene Speicher-API in eine eigene JSON-Datei, mit `firma_id` und Bezug `auftrag_id`. Die Werte liegen kompakt als Spalten-Arrays (`werte.zeit/zaehler_kw/live_kw/tranchen{}`, `zeitumstellung{Index: Wert}`). Die Knotengrenze `MAX_KNOTEN` in `lib/validierung.js` ist unverändert, und der Auftrag hat kein Feld `lastgaenge`. Über `/api/store` gibt es keinen Schreibweg (Rechte NIEMAND).
- **Route `/api/diagnose/lastgang`**: `POST /vorschau` schreibt nichts, `POST /uebernahme` legt den Lastgang am Auftrag der eigenen Firma an (ein fremder Auftrag ergibt 404), `GET /auftrag/:id` liefert nur Kopfdaten. Bei geschlossenem `PVM_DIAGNOSE` antwortet die Route mit 404.
- **Neubewertung**: `neubewerteVorgang` bekommt `alleLastgaenge` und rechnet aus dem jüngsten Lastgang des Auftrags `vorgang.diagnose.lastgang` (LG-1 bis LG-6). Die Anlagenwerte stammen nur aus der Akte (`leistung_kwp`, `wechselrichter_nennleistung_kw`) und aus `lastgang_angaben`. Verdrahtet ist das im Abschluss und in der Vorschau der Abschluss-Bedingungen.
- **Test** `tests/lastgang-speicher.test.js`, 4/4 grün:
  - Der Rundweg ist verlustfrei. Dabei kam ein echter Fehler ans Licht: `zeitumstellung` ist ein Text, kein Wahrheitswert. Behoben.
  - Mandantentrennung hält.
  - Referenzfall A ergibt LG-1 a ≈ 1,56 (Befund), LG-4 „ausgeschlossen“, LG-5 Befund, LG-6 ≈ 12 %; der PDF-Abschnitt erscheint mit 6 Zeilen.
  - Bei geschlossenem Riegel wird nichts gelesen.
- **Nachbartests einzeln grün**: lastgang-referenzfall-a, diagnose-vorgang, diagnose-pdf-lastgang-wert, ticket-bestand-registrierung, ladealle-bestandsname, feldschema-waechter, kundenbetrieb-iws, quelltext, ladewege, w6-4-d4-route und vorzustand-inventar.
- **Wachen**: In `vorzustand-inventar` habe ich die Zahlen mit Begründung erhöht (71→73 Schreibeinstiege, 68→69 Speicheraufrufe). `dateigrenzen` ist weiterhin rot, aber nur durch den bekannten Altbestand (`routes/benutzer.js`, `public/js/db/diagnose/lastgang.js`, `ertrag-wert.js`, zwei Testdateien); meine eigene Überschreitung in `server.js` ist behoben.
- **Zeit**: Die 22-Minuten-Marke für die Rückmeldung ist überschritten.

## Offen für Andre
- **Freigabe neuer Bestand**: `data/lastgaenge.json` entsteht beim ersten Schreiben. Falls das als Eingriff ins Datenbank-Schema gilt, braucht es deine Freigabe vor dem Ausrollen.
- **DSGVO-Löschung nicht geprüft**: Ob `lib/firma-loeschung.js` den neuen Bestand mitlöscht, habe ich nicht nachgemessen.
- **Ausrollen (nicht ausgeführt)**: Für `diagnose` gibt es noch kein Skript. Vorschlag: `git -C /root/pv-monteur merge --no-ff diagnose`, dann ein Release nach dem Muster von `scripts/steinpleis-online.sh`; `PVM_DIAGNOSE` bleibt zu, bis du es freigibst.
- **Commits auf `diagnose`** seit dem Merge von `modulanzahl` (`76853ee7`), älteste zuerst: 5e9038db, 9e620e81, 53b20017, da7732ff, dd21366a, 49813951, 8c92bb01, 901478d5, eef3bf73, eb8896e2, e86a7a22, d2130f4e, cc0447f4, ca1d7052, 1415c6b0, c82413f9, 25326a83, fd48f504, 371ef6ed, 6366d67e, 91ca10a9, 95515a97, 8dea4d62.

## Fragen an Claude Desktop
1. **Speichern über PUT**: Beim normalen Speichern eines Vorgangs (`lib/aufnahme.js` über `speicher-quer`) bekommt die Neubewertung den Lastgang noch nicht. Dort fehlt `diagnose.lastgang`, bis Abschluss oder Bedingungs-Vorschau neu rechnen. Soll ich das nachziehen? Es bedeutet einen Lesezugriff im Schreibgang.
2. **Tafel (D8)**: Sie liest `vorgang.diagnose.lastgang` schon, ist aber noch nicht in die Panels eingehängt. Ist das der nächste Schritt?
3. **Rechte der Übernahme**: Sie ist jeder angemeldeten Rolle erlaubt, also Monteur und Leitung. Oder nur der Leitung?
4. **Monteur-Angaben**: `lastgang_angaben` und `diagnose_wr_status` stehen weiterhin nicht in der Allowlist des Vorgangs (bekannt aus 1101). Ohne sie sind LG-5 und LG-6 im echten Betrieb nicht bewertbar.
5. **Route ungetestet über HTTP**: Für die neue Route gibt es keinen Test über HTTP, nur über die Funktionen dahinter. Soll ich einen nachziehen?
