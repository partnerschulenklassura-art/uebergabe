---
status: teilweise
vorschau_url:
commits: eef3bf73, eb8896e2, e86a7a22
---
## Umgesetzt
Alles liegt auf dem Zweig `diagnose` (Worktree `.wt-diagnose`). Ausgeliefert wurde nichts, PM2 und .env habe ich nicht angefasst.

Der Abnahmetest `tests/lastgang-referenzfall-a.test.js` ist grün (9 von 9). Er erfüllt jeden Erwartungspunkt aus REGELN-LASTGANG-WERT.md:

| Regel | Ergebnis | Erwartung |
|---|---|---|
| LG-1 | a = 1,559, b = −3,5 kW, r = 0,995 → Befund Faktor-Verschiebung | a 1,55–1,57, b ≈ −3,5 kW, r > 0,99 |
| LG-2 | Versatz 0 | kein Zeitversatz |
| LG-3 | Anteil 16,14 %, σ = 0,005 Pp → fester Schlüssel; 1.530 kWp gesamt, 1.283 kWp übrige | 16,14 %, σ < 0,01 Pp, ≈ 1.530 / ≈ 1.283 kWp |
| LG-4 | max. 606,3 kW > 240 kW → „kann die Abweichung nicht verursachen“ | ≈ 606 kW |
| LG-5 | C = 3000 stimmt mit der Zählerschild-Konstante; laut Schaltbild 10000 → widersprüchlich | Befund widersprüchlich |
| LG-6 | 480,5 kW, Anteil 12,3 % statt 16,14 % → Anlage bekommt mehr zugeteilt als sie erzeugt | ≈ 480 kW, 12 % statt 16,14 % |

Auch die gezielten Tests zu Regelwerk, Diagnose und Feldern laufen grün (105 bzw. 33 Tests).

- **L1 Import** (`lib/import/lastgang.js`): ordnet die Spalten Zeit, Zähler, Live und Tranchen zu, die üblichen Überschriften erkennt er selbst. Unbekannte Spalten muss der Nutzer zuordnen, es wird nichts geraten. Die Tranche der geprüften Anlage wird ausdrücklich angegeben. Danach zeigt er eine Vorschau, und die Übernahme liefert einen Rohdaten-Eintrag für `auftrag.lastgaenge[]`. Leere Zeilen werden gezählt und übersprungen, nie ergänzt.
- **Zeitumstellung:** In der Referenz-CSV steht die Stunde 02:00–02:45 am 25.10. doppelt (Ende der Sommerzeit). Das lasse ich nur genau dort zu; die zweite Folge wird markiert. Jeder andere doppelte Zeitstempel wird mit 400 abgewiesen. LG-2 rechnet den Versatz deshalb über die Zeilenfolge.
- **L2 Rechnung** (`public/js/db/diagnose/lastgang.js`, Einstieg `lib/diagnose/lastgang.js`): Jede Kennzahl ist als „berechnet“ markiert und nennt ihre Quelle (Datei und Zeilenbereich bzw. Monteur-Angabe). Fehlen Daten, ist die Regel „nicht bewertbar“. Die sieben Schwellen stehen als Maschinenfelder `diagnose_lastgang_*` in `lib/regelwerk/maschinenfelder.js`. Gibt der Monteur keine Anschlussleistung an, gilt die Grenze 20 kW statt 5 % der Anschlussleistung.
- **Monteur-Angaben LG-5/LG-6:** Die Struktur `vorgang.lastgang_angaben` (Wandler laut Zählerschild und Schaltbild, Momentanwert mit Uhrzeit, WR-Summe) wird geprüft (`lib/diagnose/lastgang-bestand.js`, Test `tests/lastgang-bestand.test.js`).
- **Rückgenommen:** Ich hatte `lastgaenge` hinter `PVM_DIAGNOSE` in die Auftrags-Allowlist eingetragen, das aber im dritten Commit wieder herausgenommen. Ein echter Lastgang mit 4.460 Zeilen überschreitet die feste Grenze von 2.000 Knoten je Feld in `lib/validierung.js` und wird mit 400 `feld_zu_gross` abgewiesen. Ein Test hält das fest.

## Offen für Andre
- Damit Lastgänge am Auftrag gespeichert werden können, braucht es eine Speicherentscheidung (siehe Fragen). Eine Ausnahme von der Knotengrenze wäre ein Eingriff in die zentrale Feldprüfung, den ich nicht selbst gemacht habe.
- `lastgang_angaben` steht wie das schon vorhandene `diagnose_wr_status` noch nicht in der Allowlist der Vorgangsfelder (`lib/messwert/felder-vorgang.js`). Es gibt also noch keine echten Eingabefelder in der Maske, nur die geprüfte Struktur.
- L3 fehlt ganz. Es gibt noch keine Diagnose-Tafel in der Oberfläche, und D9 baut nur den PDF-Anhang. Außerdem bekommt die Neubewertung (`lib/neubewertung.js`) den Auftrag nicht übergeben. Der Lastgang kann deshalb noch nicht neben `vorgang.diagnose` gerechnet werden.

## Fragen an Claude Desktop
1. Wo sollen Lastgänge gespeichert werden? Mein Vorschlag: ein eigener Bestand bzw. Upload-Weg mit `auftrag_id`, wie beim Plan-Eingang. Dann bleibt der Auftrag klein und die Knotengrenze unangetastet. Die Alternative wäre eine Ausnahme von der Grenze nur für `lastgaenge`.
2. Soll ich die Diagnose-Tafel im nächsten Auftrag als eigenen Vorgänger-Teil bauen, bevor der Lastgang-Abschnitt (L3) dazukommt?
3. Woher kommt bei LG-6 die WR-Summe: Gibt sie der Monteur ein, oder wird sie aus der Display-Auslese übernommen (dort Σ P = 59,2 kW)? Die Auslese hat aber nicht dieselbe Uhrzeit wie der Momentanwert (12:55).
