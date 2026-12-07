Frage 6 ist geklärt: Der Zweig ist nicht live, Details folgen in der Rückmeldung. Ich warte auf die drei Leseaufträge.

Das Datenmodell ist erfasst. Zwei Leseaufträge laufen noch.

Messwerte und Prüfregeln sind erfasst. Ein Leseauftrag (Ausgabe, Import, R1) läuft noch.

---
status: erledigt
vorschau_url:
commits: keine (Auftrag war nur lesen und planen)
---

## Umgesetzt

Ich habe nur gelesen und nichts geändert. Der Arbeitsbaum sieht aus wie zu Beginn. Er war aber schon vorher nicht ganz sauber: `scripts/betrieb-online.sh` ist geändert, und es gibt neue Dateien in `scratchpad/` und `.wt-kundenbetrieb/`. Diese Änderungen stammen nicht aus diesem Auftrag, ich habe sie nicht angefasst.

### 1. Wie Messwerte heute erfasst werden

- **Speicher:** Es gibt keine SQL-Datenbank. Jede Datensatzart liegt als eigene JSON-Datei unter `PVM_DATEN_PFAD` bzw. `data/` (`lib/datei.js:20`, `lib/speicher-bestaende.js:17-27`). Messwerte stehen als Liste `vorgang.messwerte[]` im Bestand `protokolle` (`lib/speicher-bestaende.js:18`).
- **Aufbau eines Messwerts:** `messpunkt_id`, `positionsinstanz_id`, `wert`, `einheit`, `messreihe_id`, `geraetezeit` (`lib/messwert/felder-messung.js:61-188`).
- **Wechselrichter und Strang:** Sie ergeben sich nur über die Positionsinstanz: `STRANG-DC`, `WECHSELRICHTER` und `WR-DC-EINGANG` = „MPP-Tracker-Anschluss“ (`lib/regelwerk/positionen.js:83,105,107`). Ein Feld für die Nummer des MPP-Eingangs gibt es nicht.
- **Eingabemaske:** `public/js/panels/bauprotokoll/` (`eingabe.js`, `felder.js`, `fuehrung-strangtabelle.js`).

| Größe | Stand | Fundstelle |
|---|---|---|
| P (W) je Eingang | **fehlt** | nur `pave_wert_kw` für die Wirkleistungsbegrenzung (`felder-messung-r2.js:14`) |
| U Leerlauf / U im MPP | ja | `DC-U-LEERLAUF` `messpunkte-dc.js:18`, `DC-U-MPP` (Display, ohne Urteil) `:103` |
| I (Isc / Betriebsstrom) | ja | `DC-I-KURZSCHLUSS` `:47`, `DC-I-BETRIEB` (Zange) `:75` |
| AC-Strom je WR | **nur teilweise** | `strom_a` an der Messort-Kette, nur mit `PVM_FEHLERSUCHE` und nicht je WR (`lib/messwert/felder-messort.js:20`) |
| Riso (MΩ) | ja | `DC-R-ISO-*` `messpunkte-dc.js:132,176,224`, vom WR abgelesen `DC-WR-RISO` `:598`, `AC-R-ISO` `messpunkte-ac.js:340` |
| Ableitstrom (mA) | **fehlt** | kein Messpunkt (`lib/demo/daten-messung.js:65`), nur RCD-Werte |
| Uhrzeit der Auslese | ja | `geraetezeit` `felder-messung.js:140`, `wr_meldung_zeit` `felder-messung-wr.js:45` |
| Einstrahlung / Wetter | ja | `einstrahlung` `felder-messfenster.js:29`, `witterung` `felder-vorgang.js:49` (geht in keine Bewertung ein) |
| Modultemperatur | ja | `t_modul_rueckseite` `felder-messfenster.js:45`, Wind `:49` |
| Verschmutzung / Verschattung | **nur als Befund** | `regelwerk/befunde.js:198,209`; die Lücke steht ausdrücklich in `aufnahme-quervergleich.js:37-40` |

### 2. Automatische Prüfregeln

Die Urteile lauten `in_ordnung`, `befund`, `nicht_bewertbar`, `gefahr` oder `gefahr_im_verzug`. Sie entstehen nur über `lib/rechenwerk/index.js:4`. „Träger“ heißt: Der Wert wird nur gedruckt, ohne Urteil.

| Datei:Zeile | Regel | Grenzwert | Quelle |
|---|---|---|---|
| `rechenwerk/quervergleich.js:57-99` | Strang gegen den Median der baugleichen Stränge | ±5 %, mindestens 3 Werte, schweigt bei mehr als 1/3 auffälligen Strängen | IEC 62446-1 („Richtwert“, `messpunkte-dc.js:36,64,92`) |
| `regelwerk/einstrahlungsgleichheit.js:17` | gleiche Einstrahlung beim Vergleich | 2 % vom Median | eigene Festlegung |
| `regelwerk/messfenster.js:41-155` | Messfenster | ≥ 500 W/m², Thermografie ≥ 600 W/m², Wind ≤ 4 m/s | IEC 62446-1/-3 |
| `rechenwerk/sollwertabgleich.js:9-56` | Umrechnung Uoc/Isc auf STC | Träger | Moduldatenblatt (IEC 60891 nur bei der Kennlinie) |
| `rechenwerk/wechselrichter.js:14-27` | gemessenes Uoc > `wr_u_dc_max`, Uoc bei −10 °C, MPP-Fenster, Startspannung | `gefahr` bzw. Träger | Herstellerangabe, DIN VDE 0100-712 |
| `messpunkte-dc.js:166,214,250` | DC-Riso | ≥ 1 MΩ (≤ 120 V: 0,5), Gefahr < 0,1 MΩ | IEC 62446-1, DIN VDE 0126-23-1 |
| `messpunkte-ac.js:362,380` | AC-Riso | ≥ 1 MΩ, Gefahr < 0,1 MΩ | DIN VDE 0100-600 |
| `messpunkte-ac.js:60,91,147,174` | U L-N, U L-L, U N-PE, Unsymmetrie | 207–253 V, 360–440 V, ≤ 5 V, ≤ 2 % | DIN EN 50160, DIN VDE 0100-410/-600 |
| `rechenwerk/gleichlauf.js:15-20` | Gleichlauf der drei Außenleiter | 3 % | Praxiswert |
| `messpunkte-ac.js:330`, `messpunkte-dc.js:588` | Schutzleiter, Potentialausgleich | ≤ 1 Ω, Gefahr > 10 Ω | DIN VDE 0100-600, DIN EN 61557-4 |
| `messpunkte-ac.js:474-525` | RCD-Abschaltzeit | 300 ms bzw. 40 ms, selektiv 130–500 ms | DIN VDE 0100-600 6.4.3.7.1 |
| `messpunkte-dc.js:436`, `rechenwerk/gefahrschwelle.js:14-40` | Thermografie ΔT | 10 K, Gefahr > 30 K; VdS-Klassen 10 / 35 / 70 K | DIN 54191, VdS 2858 |
| `rechenwerk/zeit.js:10` | Gerätezeit plausibel | 5 min | eigene Festlegung |

**Eine geführte Fehlersuche gibt es schon,** hinter dem Schalter `PVM_FEHLERSUCHE` (`lib/fehlersuche-riegel.js:12`):
- Fehlerbilder FB-01 Isolation und FB-04 AC-Zuleitung (`regelwerk/pfade-fehlerbild.js:12`)
- Prüfung der Fehlerbild-Wahl (`lib/fehlerbild-wahl.js:49-83`)
- Prüfpfad Wechselrichter (`regelwerk/pruefpfad-wechselrichter.js`)

Eine Ertragsdiagnose (Leistung je Eingang bzw. je kWp) fehlt dort.

### 3. Datenmodell Anlage, WR, Strang

- **Auftrag:**
  - `leistung_kwp`, `modul_kwp`, `teilflaechen[]` mit `{azimut, neigung, module}` (`lib/auftrag-anlagendaten.js:17-30`)
  - nur mit `PVM_ANLAGENDATEN` zusätzlich `kwp` und `modul_wp` je Teilfläche (`:32,59-66`)
- **Anlage:**
  - `wechselrichtertyp` als Text und **ein** Satz WR-Datenblattwerte `wr_u_dc_max` usw., ausdrücklich nur ein WR je Anlage (`lib/anlagen.js:44-65`, `:48-50`)
  - nur mit Schalter: `wechselrichter_nennleistung_kw` und `strang_zuordnung[] {zeile_id, strang_instanz_id, wr_instanz_id}` (`lib/anlagen-schriftstueck.js:9,26-27,51-64`). Laut Kommentar geht das in keine Rechnung ein (`public/js/panels/auftraege/anlage-felder.js:64-65`).
- **Modul-Datenblattwerte** hängen an der Strang-Position: `modul_uoc_stc`, `modul_isc_stc`, `modul_beta_uoc`, `modul_alpha_isc`, `module_in_reihe` (`lib/regelwerk/moduldatenblatt.js:20-41`). Felder für Vmpp und Impp gibt es nicht.
- **Antwort:**
  - kWp je WR: **nein**.
  - Zuordnung Strang → MPP-Eingang und Stränge je Eingang: **nein**.
  - Strang → WR: ja, mit Schalter.
  - Module je Strang: ja, an der Strang-Position.
  - Mehrere WR mit Datenblatt: heute nur über je eine Teilanlage pro WR (`lib/anlagen-teilanlage.js:4-13`).

### 4. Wo `lib/diagnose/*.js` andockt, und R1

- **Bauweise wie `modulanzahl.js`:**
  - Kern in `public/js/db/diagnose/*.js`, ES5 und rein, mit `module.exports` oder `global.X` (Muster `public/js/db/modulanzahl.js:8,85-86`)
  - `lib/diagnose/*.js` enthält nur ein `require` darauf (`lib/modulanzahl.js:4`)
  - `<script>`-Eintrag in `public/index.html` (Muster `:250`)
- **Server, Ebene Vorgang (empfohlen):** in der Kette der Neubewertung `lib/neubewertung.js:71-90`, nach dem Gleichlauf. Die Hülle folgt dem Muster `lib/aufnahme-gleichlauf.js:17-32`. Das Server-Feld wird deklariert wie `gleichlauf` in `lib/messwert/felder-vorgang-server.js:152-171`.
- **Server, Ebene Auftrag:** über `lib/auftrag-anlagendaten.js:79-94`, mit dem Server-Feld in `routes/store/felder-listen.js:40`.
- **Ergebnisse erscheinen**
  - in der Maske unter `bauprotokoll/`,
  - im Protokoll über `lib/dokument/rumpf.js:122` und `lib/dokument/pdf.js:115`; die Gleichlauf-Zeile mit festem Satz ist das Vorbild (`lib/dokument/gleichlauf-zeile.js:15`),
  - in der Befundliste über `lib/befund-handlung.js`, nur als Angebot nach dem Muster `anbieten` in `regelwerk/pfad-isolation.js:39-67`.
- **R1** (`prompt.md:27`) ist eingehalten, wenn:
  - nur Werte des Monteurs eingehen (`erfassung: 'monteur'`, `regelwerk/enums.js:205-209`),
  - jede Kennzahl als Server-Feld mit `herkunft: 'berechnet'` und den Kennungen der Ausgangsmesswerte gespeichert wird (die Belegqualität `BERECHNET` gibt es schon, `enums.js:71`, Anzeigetext `lib/fuehrung-text.js:50`),
  - Ursachen und Maßnahmen nur aus einer geschlossenen Liste im Regelwerk kommen, ohne Sprachmodell,
  - Schwellen in `regelwerk/maschinenfelder.js` stehen und nicht fest im Rechencode.

### 5. Import von Tabellen

- **Nur ein CSV/TSV-Import, und der schreibt nichts:** `POST /api/store/protokolle/:id/messdaten-vorschau` (`routes/store/messdaten-import.js:38`). Er liest Text bis 2 MB (`lib/import/messdaten-grenzen.js:13-51`) und kennt vier Größen: RPE, Riso, Uoc, Isc (`lib/import/messdaten-spalten.js:36-53`). In der Oberfläche ruft ihn nichts auf.
- **ODS/XLSX, Monteurs-Messblatt, Lastgang mit 15-Minuten-Werten:** nichts vorhanden. In `package.json` steht keine Tabellenbibliothek.

### 6. Steinpleis

- **Der Code ist nicht live.**
  - Live läuft `release-2026-11-27-iws` (f08a5c8f). Dieser Stand enthält weder `modulanzahl` (6764bc9f) noch `steinpleis-import` (ae73d88b); beide Commits liegen nur auf `modulanzahl`, `steinpleis-import` und `release-2026-11-19-steinpleis`.
  - `scripts/steinpleis-online.sh` wurde laut Rückmeldungen vom 19.11. und 27.11. nicht ausgeführt.
  - Ob der Auftrag trotzdem im Live-Datenbestand liegt, konnte ich nicht prüfen: Der Datenpfad steht in der `.env`, und eine Dateisuche außerhalb des Repos war gesperrt.
- **Anlagendaten** (`tools/steinpleis-auftrag.json`):
  - WAK Green Power GbR, 246,89 kWp, Inbetriebnahme 2011 (Platzhalter 01.01.2011), WR Power-One Aurora (Anzahl und Typen offen)
  - Teilflächen KV1 56,42 / KV2 83,72 / KV3 106,75 kWp, `module: 0`, ohne `modul_wp`, Ausrichtung als Platzhalter
  - Anlass Fehlersuche, § 10b EEG, AC-Kabel KV2 L1 defekt
- **Daten der Begehung vom 02.12.2026:** im Repo nicht vorhanden.

### Paketplan (je ≤ 25 min)

Neuer Schalter `PVM_DIAGNOSE` in `lib/diagnose-riegel.js`. Er gilt nur mit `PVM_ANLAGENDATEN`, nach dem Muster von `lib/akte-vor-ort-riegel.js`.

| Paket | Inhalt | Dateien | Test |
|---|---|---|---|
| D1 | Riegel und Schalterstand im Browser | `lib/diagnose-riegel.js`, `routes/store/karte-handy.js`, `public/js/app/anlagendaten-stand.js` | `tests/diagnose-riegel.test.js` |
| D2 | WR-Belegung an der Anlage: `wr_belegung[] {wr_instanz_id, eingang_instanz_id, eingang_nr, straenge, module_je_strang, modul_wp, teilflaeche}`, Prüfung des Zusammenhangs mit `positionen[]` | `lib/anlagen-wr-belegung.js`, `lib/anlagen-schriftstueck.js`, `lib/anlagen-zusammenhang.js` | `tests/anlagen-wr-belegung.test.js` |
| D3 | Reine Rechnung Belegung: kWp je Eingang und je WR, Summe gegen `leistung_kwp` und Teilflächen | `public/js/db/diagnose/belegung.js`, `lib/diagnose/belegung.js` | `tests/diagnose-belegung.test.js` |
| D4 | Messpunkte für die Display-Auslese: `WR-P-DC-EINGANG` (W), `WR-U-DC-EINGANG` (V), `WR-I-DC-EINGANG` (A), `WR-I-AC-L1..3` (A), `WR-ABLEITSTROM` (mA), ohne Urteil, mit `erfassung: 'monteur'`; Inventarwachen nachziehen | `lib/regelwerk/messpunkte-wr.js` | `tests/messpunkte-wr-auslese.test.js` |
| D5 | Reine Rechnung Auslese: spezifische Leistung W/kWp je Eingang und WR, Normierung auf Einstrahlung und Temperatur, Vergleich mit dem Median der Geschwister; jede Zahl mit `herkunft: 'berechnet'` und `aus: [messwert_id]`; Schwellen in `regelwerk/maschinenfelder.js` | `public/js/db/diagnose/auslese.js`, `lib/diagnose/auslese.js` | `tests/diagnose-auslese.test.js` |
| D6 | Liste der Ursachen und Maßnahmen (Regeln aus dem nächsten Auftrag) plus Rechnung für das Urteil | `lib/regelwerk/diagnose-ursachen.js`, `public/js/db/diagnose/urteil.js` | `tests/diagnose-urteil.test.js` |
| D7 | Server-Hülle in der Neubewertung, Server-Feld `diagnose` am Vorgang | `lib/aufnahme-diagnose.js`, `lib/neubewertung.js`, `lib/aufnahme.js`, `lib/messwert/felder-vorgang-server.js` | `tests/aufnahme-diagnose.test.js` |
| D8 | Anzeige in der Maske, nur lesen, mit Kennzeichnung „berechnet aus Messwerten“ | `public/js/panels/bauprotokoll/diagnose-tafel.js`, `public/index.html` | `tests/diagnose-tafel.test.js` |
| D9 | Eigener Block im Protokoll, ob mit Abdruck oder ohne, siehe Fragen | `lib/dokument/diagnose-block.js`, `rumpf.js` | `tests/dokument-diagnose.test.js` |
| D10 | Referenzfall Steinpleis von Anfang bis Ende | Testdaten `tests/daten/steinpleis-begehung-2026-12-02.json` | `tests/diagnose-steinpleis.test.js` |
| D11 (optional) | CSV-Messblatt für die Display-Auslese, aufbauend auf `lib/import/messdaten-spalten.js`; ODS/XLSX und Lastgang erst nach Entscheidung | `lib/import/auslese-spalten.js` | `tests/import-auslese.test.js` |

## Offen für Andre

- **Steinpleis-Release:** `release-2026-11-19-steinpleis` ist nicht live. Es baut nicht auf dem jetzigen Live-Stand `release-2026-11-27-iws` auf und müsste vor einem Ausrollen darauf gesetzt werden. Bitte entscheiden, ob und wann es live geht.
- **Steinpleis-Auftrag im Live-Bestand:** Bitte prüfen, ob er dort schon angelegt ist. Ich konnte das nicht prüfen, weil der Datenpfad in der `.env` steht.
- **Neue Felder:** `wr_belegung`, die neuen Messpunkte und das Server-Feld `diagnose` erweitern die Feldlisten der JSON-Bestände. Es gibt keine SQL-Migration, aber die Felder gelten praktisch als Schema. Bitte vorab freigeben.
- **Später:** `PVM_DIAGNOSE=an` in der Live-`.env` setzen.
- **ODS/XLSX:** Ein Import bräuchte eine neue npm-Abhängigkeit. Das wäre deine Entscheidung.
- **Startablauf „prime“:** Er verweist auf `/home/andre/.claude/projects/-root/memory/arbeitsanweisungen.md`, und diese Datei gibt es auf dem Server nicht. Für PV-Monteur fehlt dort außerdem ein Projekteintrag.

## Fragen an Claude Desktop

1. Kannst du die Begehungsdaten vom 02.12.2026 als Tabelle oder Text mitliefern? Gebraucht werden Anzahl und Typen der Aurora-WR, Belegung (Eingänge, Stränge, Module je Strang, Wp), Display-Werte mit Uhrzeit, Riso, AC-Ströme und Wetter. Daraus würden die Testdaten für D10.
2. Soll die Display-Auslese als eigener Vorgang mit Prüfanlass `fehlersuche` und neuen Messpunkten gespeichert werden (mein Vorschlag, D4)? Die Alternative wäre ein eigener Bestand „begehungen“.
3. Soll die Diagnose ins unterschriebene Protokoll mit Abdruck, oder in einen getrennten Anhang „Berechnete Kennzahlen“ ohne Wirkung auf das Gesamtergebnis?
4. Soll `PVM_DIAGNOSE` zusätzlich `PVM_FEHLERSUCHE` voraussetzen?
5. Gehören Lastgänge (15-Minuten-Werte vom Netzbetreiber oder Logger) in dieses Modul oder in ein späteres?
6. Soll das Steinpleis-Release vor dem Bau ausgerollt werden, damit `kwp` und `modul_wp` je Teilfläche live nutzbar sind?
