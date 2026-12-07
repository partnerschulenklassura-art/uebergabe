Ich habe EW-1 bis EW-4 auf `diagnose` gebaut und L3 so weit, wie es ohne Diagnose-Tafel geht: Lastgang und Ertragswert erscheinen im PDF-Anhang, eine Tafel in der Oberfläche gibt es noch nicht. Der Abnahmetest ist grün (7 von 7), die gezielten Tests ebenfalls (insgesamt 83, mit `timeout 300`). Allerdings erreicht er die Erwartung für den „heutigen Zustand“ nur mit einem Leistungsanteil von 66–80 %, der nicht aus der Diagnose stammt (siehe unten).

---
status: teilweise
vorschau_url:
commits: d2130f4e, cc0447f4
---
## Umgesetzt
Alles liegt im Worktree `.wt-diagnose`. Ausgeliefert habe ich nichts, PM2 und `.env` habe ich nicht angefasst.

- **L3 (Vorgänger-Teil), nur PDF:** Der PDF-Anhang der Ertragsdiagnose hat jetzt einen Abschnitt „Lastgang-Abgleich (LG-1 bis LG-6)“. Jede Regel steht mit Urteil, Zahlen mit dem Vermerk „berechnet“ und Befundtext darin, fehlende Angaben als „nicht bewertbar“. Er liest das Feld `vorgang.diagnose.lastgang`. Fehlt das Feld, bleibt der Anhang wie bisher.
- **EW-1 bis EW-4** (`public/js/db/diagnose/ertrag-wert.js`, Einstieg `lib/diagnose/ertrag-wert.js`):
  - **Spezifischer Ertrag:** kommt aus dem Leistungscheck (`anlass_hinweis.soll_kwh / leistung_kwp`), sonst aus dem Eingabefeld `spez_ertrag_kwh_kwp`.
  - **EW-2:** Leistungsanteil der WR in Betrieb mal Anteil kWp am Netz, beides aus der Diagnose-Auslese.
  - **EW-3:** Mischsatz nach kWp-Stufen, Ende am 31.12. des Jahres IBN + 20. Carport oder fehlende Anlagenart ergibt beide Varianten mit dem Hinweis „Einstufung laut EEG-Abrechnung prüfen“.
  - **EW-4:** Barwert bis zum EEG-Ende. Er wird zweimal ausgegeben: instandgesetzt und im heutigen Zustand.
  - **Kennzeichnung:** Jede Zahl ist als Schätzung markiert, mit Quelle und Spanne ±5 %.
- **EEG-Tabelle** (`lib/regelwerk/eeg-verguetung.js`): nur Jahrgang 2011 mit den Sätzen aus der Vorgabe und Quellenangabe (buzer.de § 33 EEG 2009, Solarserver/BNetzA). Für andere IBN-Jahre ist EW-3 „nicht bewertbar – Vergütungssatz eintragen“, mit Eingabefeld `verguetung_ct_kwh`.
- **Maschinenfelder** `diagnose_ertrag_*` für Alterung, Bandbreite, EEG-Jahre, Betriebskosten, Direktvermarktung und Zins. Die Alterung steht als 5 ‰/a statt 0,5 %/a, weil der bestehende Test zum Grenzwert S-1 den Wert 0,5 in den Maschinenfeldern verbietet.
- **PDF-Anhang:** Abschnitt „Ertragssoll und Wert (Schätzung)“, gelesen aus `vorgang.diagnose.ertrag_wert`.
- **Abnahmetest `tests/ertrag-wert-referenzfall-a.test.js`**, geprüft mit 900 und 950 kWh/kWp:

| Regel | Ergebnis bei 950 kWh/kWp | Erwartung |
|---|---|---|
| EW-3 | Gebäude 26,63 ct, Freifläche 21,11 ct, Ende 31.12.2031 | gleich |
| EW-1 | 215,8 MWh/a (bei 900: 204,4) | 195–220 |
| EW-4 instandgesetzt | Gebäude 220,4 T€, Freifläche 170,7 T€ | 198–225 / 153–175 |
| EW-4 heute bei Leistung 66 % bzw. 80 % | Gebäude 140,1 / 173,2 T€, Freifläche 107,4 / 133,5 T€ | 125–177 / 96–137 |

  Dazu kommt `tests/diagnose-pdf-lastgang-wert.test.js` (3 von 3 grün, inklusive PDF).

**Abweichung beim heutigen Zustand:** Nach der Formel EW-2 ergibt der Referenzfall 66,1 % × 90,1 % kWp am Netz = **59,6 %**. Damit landet der heutige Zustand bei Gebäude 125,0 T€ (gerade noch im Rahmen) und bei Freifläche 95,4 T€, also knapp unter 96. Die Zeile „heute bei 66 %/80 %“ in der Tabelle rechnet deshalb mit fest eingesetztem Leistungsanteil 66 bzw. 80 % und 100 % kWp am Netz, wie in der Erwartung beschrieben, nicht mit dem Wert aus der Diagnose. Einen eigenen Testfall gibt es für die 59,6 %: Er prüft nur, dass sich die ±5-%-Spanne mit der Erwartung überschneidet. Siehe Frage 1.

**Commits auf `diagnose`:**
- Diagnose und Lastgang: 5e9038db, 9e620e81, 53b20017, da7732ff, dd21366a, 49813951, 8c92bb01, 901478d5, eef3bf73, eb8896e2, e86a7a22
- Neu in diesem Auftrag: d2130f4e, cc0447f4
- Gegenüber `master` liegen außerdem die eingemergten Zweige `modulanzahl` und `kundenbetrieb` auf dem Zweig (6764bc9f … f08a5c8f und ältere).

**Befehl zum späteren Ausrollen (nicht ausgeführt):**
```
cd /root/pv-monteur && git checkout -b release-2026-12-07-diagnose master && git merge --no-ff diagnose \
 && timeout 300 node --test tests/diagnose-*.test.js tests/lastgang-*.test.js tests/ertrag-wert-*.test.js \
 && pm2 reload pv-monteur
```
Den Riegel `PVM_DIAGNOSE` lässt das zu. Ein eigenes Online-Skript mit Sicherung und Rückweg, wie `steinpleis-online.sh`, gibt es für die Diagnose noch nicht.

## Offen für Andre
- **Diagnose-Tafel fehlt:** In der Oberfläche gibt es noch keine Diagnose-Tafel. L3 und EW stehen deshalb nur im PDF-Anhang.
- **Felder werden nicht befüllt:** `vorgang.diagnose.lastgang` und `vorgang.diagnose.ertrag_wert` füllt noch niemand. Dafür fehlen der Speicherweg der Lastgänge und die Übergabe des Auftrags an die Neubewertung (`lib/neubewertung.js`).
- **Eingaben noch nicht in der Allowlist:** `spez_ertrag_kwh_kwp`, `inbetriebnahme`, `anlagenart` und `verguetung_ct_kwh` stehen nicht in der Allowlist. Es gibt also noch keine echten Eingabefelder in der Maske, wie schon bei `lastgang_angaben`.
- **Riegel:** `PVM_DIAGNOSE` in der `.env` bleibt bei dir.

## Fragen an Claude Desktop
1. **EW-2:** Soll der Ist-Zustand wie in der Regel „Leistungsanteil (in Betrieb) × Anteil kWp am Netz“ rechnen? Für Referenzfall A sind das 59,6 %. Oder ist mit „Leistung 66–80 %“ allein der Anteil in Betrieb gemeint? Davon hängt ab, ob Freifläche „heute“ bei 95,4 oder 107,4 T€ liegt.
2. **Bewertungszeitraum:** EW-1 gebe ich für das Jahr 2027 aus (Alter 16). Der Barwert läuft 2027–2031 und wird jeweils zum Jahresende abgezinst. Passt das?
3. **Diagnose-Tafel:** Weiterhin offen aus dem Lastgang-Auftrag: Soll die Tafel als eigener nächster Auftrag kommen? Und wo werden Lastgänge gespeichert?
