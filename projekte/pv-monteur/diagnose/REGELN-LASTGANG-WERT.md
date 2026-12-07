# Fachregeln Lastgang-Abgleich und Ertrag/Wert – Vorgabe Claude Desktop, 07.12.2026

R1 gilt: Eingang sind importierte Daten des Netzbetreibers/Direktvermarkters und Angaben des Monteurs. Jede Kennzahl `herkunft: 'berechnet'` mit Quelle (Datei, Zeilenbereich). Schwellen in `regelwerk/maschinenfelder.js`.

## Lastgang (Import CSV, Trennzeichen `;`, Dezimalkomma, 15-min-Werte)
Spalten werden beim Import zugeordnet: Zeitstempel, Zählerwert gesamt (Netzverknüpfungspunkt), Live-Wert (Direktvermarkter/Steuerbox), Tranchen je Anlage (optional, mehrere), Kennung, welche Tranche zur geprüften Anlage gehört. Leere Zeilen ignorieren, nie ergänzen.

| Nr | Regel | Schwelle | Ergebnis |
|---|---|---|---|
| LG-1 | **Verhältnis Live/Zähler:** lineare Regression Live = a × Zähler + b über alle Werte mit Zähler > 5 % der Anschlussleistung bzw. > 20 kW; dazu Korrelation r und Verhältnis je Stunde des Tages und je Monat | Abweichung \|a − 1\| > 5 % und r > 0,98 | Befund „Live-Wert systematisch um Faktor a verschoben – Skalierungs-/Wandlerfaktor im Live-Messweg prüfen“ |
| LG-2 | **Zeitversatz:** Kreuzkorrelation ±4 Intervalle | Maximum nicht bei 0 | Hinweis „Zeitversatz n × 15 min“ |
| LG-3 | **Fester Aufteilungsschlüssel:** Anteil Tranche/Zähler je Intervall (Zähler > 20 kW); Standardabweichung | σ < 0,1 Prozentpunkte | Hinweis „Tranche wird nicht gemessen, sondern fest mit x % aufgeteilt“; Vergleich mit kWp-Anteil (kWp Anlage / kWp gesamt, falls bekannt), rückgerechnete Gesamt-kWp = kWp Anlage / Anteil |
| LG-4 | **Kann die Anlage die Abweichung verursachen?** max(Live − Zähler) und Summe (Live − Zähler) in kWh gegen die AC-Leistung der geprüften Anlage | max Abweichung > AC-Leistung der Anlage | Ergebnis „Die geprüfte Anlage kann die Abweichung nicht verursachen“ (sonst „nicht ausgeschlossen“) |
| LG-5 | **Wandlerfaktor:** Angaben Monteur: Spannungswandler (z. B. 10000/100 V), Stromwandler (z. B. 150/5 A) → C = Produkt; Vergleich mit Zählerschild-Konstante und mit Angaben im Schaltbild | Abweichung > 1 % | Befund „Wandlerangaben widersprüchlich (Schaltbild/Steuerbox prüfen)“ |
| LG-6 | **Momentanwert-Abgleich:** Leistung aus Schutzgerät/Zählerdisplay (Monteur, mit Uhrzeit) gegen Summe der WR-Leistungen der geprüften Anlage zur selben Zeit | – | Kennzahl tatsächlicher Anteil der Anlage vs. Aufteilungsschlüssel (Anlage bekommt mehr/weniger zugeteilt als erzeugt) |

### Erwartung Referenzfall A (`referenzfall-a-lastgang.csv`, Tranche der geprüften Anlage = `tranche_b_kw`, 246,89 kWp, ≈ 240 kW AC)
- LG-1: a ≈ 1,56 (1,55–1,57), b ≈ −3,5 kW, r > 0,99 → Befund Faktor-Verschiebung.
- LG-2: kein Zeitversatz.
- LG-3: Anteil 16,14 % (σ < 0,01 Pp) → fester Schlüssel; rückgerechnet ≈ 1.530 kWp gesamt (≈ 1.283 kWp übrige Anlage).
- LG-4: max(Live − Zähler) ≈ 606 kW > 240 kW → „kann die Abweichung nicht verursachen“.
- LG-5 (Angaben Monteur): Zählerschild 10000/100 V, 150/5 A, C = 3000; Schaltbild Stromwandler 100/1 A → Befund widersprüchlich.
- LG-6 (Angaben Monteur, 02.12.2026 12:55): Schutzgerät 10,1–10,2 kV, 27/28/27 A, cos φ ≈ 1 → ≈ 480 kW; WR-Summe der Anlage ≈ 59 kW → 12 % statt 16,14 %.

## Ertragssoll und Wert
| Nr | Regel | Vorgabe |
|---|---|---|
| EW-1 | **Ertragssoll/Jahr** = kWp × spezifischer Ertrag Standort (PVGIS über vorhandenen Leistungscheck, sonst Eingabe) × (1 − 0,5 %/a × Alter) | Alterung 0,5 %/a als Maschinenfeld; Bandbreite ±5 % |
| EW-2 | **Ertrag Ist-Zustand** = Ertragssoll × Leistungsanteil aus Diagnose (in Betrieb) × Anteil kWp am Netz | Kennzahl, als Schätzung gekennzeichnet |
| EW-3 | **EEG-Vergütung:** Tabelle IBN-Jahr/-Monat × Anlagenart (Gebäude/Lärmschutz, Freifläche) × Leistungsstufen; Mischsatz anteilig nach kWp-Stufen. Ende = 31.12. des Jahres IBN + 20 | Tabelle als Datei im Regelwerk mit Quelle; Carport: beide Varianten ausgeben, Hinweis „Einstufung laut EEG-Abrechnung prüfen“ |
| EW-4 | **Ertragswert** = Barwert der Überschüsse bis EEG-Ende: Erlös − Betriebskosten (15 €/kWp/a + 0,4 ct/kWh Direktvermarktung), Zins 6 % | Maschinenfelder; ohne Pacht, Steuern, Restwert; als Schätzung |

### Erwartung Referenzfall A (IBN 2011, 246,89 kWp, Standort Westsachsen ≈ 900–1.000 kWh/kWp)
- EW-3: Gebäude-Mischsatz 26,63 ct/kWh (28,74 bis 30 kW, 27,33 bis 100 kW, 25,86 bis 1 MW), Freifläche 21,11 ct; Ende 31.12.2031.
- EW-1: ≈ 195–220 MWh/a; EW-4 instandgesetzt: Gebäude ≈ 198–225 T€, Freifläche ≈ 153–175 T€ (Bewertung ab 2027, 5 Jahre).
- EW-2/EW-4 heutiger Zustand (Leistung 66–80 %): Gebäude ≈ 125–177 T€, Freifläche ≈ 96–137 T€.
