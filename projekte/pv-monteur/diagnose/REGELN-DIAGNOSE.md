# Fachregeln Ertragsdiagnose (Display-Auslese) – Vorgabe Claude Desktop, 07.12.2026

Grundsatz R1: Eingang sind nur Werte des Monteurs. Jede berechnete Zahl trägt `herkunft: 'berechnet'` und `aus: [messwert_id…]`. Fehlende Werte bleiben leer und werden nie ergänzt; wo eine Regel einen fehlenden Wert bräuchte, lautet das Urteil `nicht_bewertbar`. Ursachen und Maßnahmen nur aus der geschlossenen Liste unten. Alle Schwellen in `regelwerk/maschinenfelder.js`.

## Eingangsgrößen
- je WR: `kwp`, `reihe`, `position_in_reihe`, `typ`, Status (in Betrieb / nicht angeschlossen / nicht vorhanden), AC-Strom, Riso, Ableitstrom
- je MPP-Eingang: `straenge`, `module_je_strang`, P (W), U (V), I (A) vom Display
- Modul: `modul_uoc_stc`, `modul_vmpp` (neu, Datenblatt), Modulleistung je WR = kWp / Modulanzahl des WR
- Messung: Datum, Uhrzeit, Witterung, Einstrahlung (optional)

## Regeln
| Nr | Regel | Schwelle (Vorgabe) | Urteil / Text |
|---|---|---|---|
| DG-0 | **Wetter-Gate:** Witterung enthält „Nebel“, „bedeckt“, „Regen“, „Schnee“ oder Einstrahlung < 200 W/m² | – | alle Leistungsurteile `nicht_bewertbar` („Einstrahlung zu gering für Leistungsvergleich“); Riso/Plausibilität laufen weiter |
| DG-1 | **Plausibilität P ≈ U × I** je Eingang (nur wenn alle drei vorhanden) | Abweichung > 20 % von P | Hinweis „Ablesung prüfen: P passt nicht zu U × I“; P bleibt führend |
| DG-2 | **U über Leerlaufspannung:** U > `module_je_strang` × Uoc × 1,10 | 1,10 | Hinweis „Spannung höher als möglich – Ablese- oder Belegungsfehler“ |
| DG-3 | **U viel zu klein bei Strom:** U < `module_je_strang` × Vmpp × 0,5 und I > 0 | 0,5 | Hinweis „Spannung unplausibel klein – Ablesefehler?“ |
| DG-4 | **Spezifische Leistung je WR** = Σ P der Eingänge / kWp. **Referenz** = Median der besten 25 % (mind. 3) der WR in Betrieb mit vollständiger P-Auslese, gleiche Messung | – | Kennzahl W/kWp und Anteil an Referenz |
| DG-5 | **Klasse je WR** | ≥ 80 % `in_ordnung`; 50–80 % `befund` „eingeschränkt“; < 50 % `befund` „stark eingeschränkt“ | |
| DG-6 | **Anteil je Eingang** = P / (straenge × module × Modulleistung) / Referenz | – | Kennzahl |
| DG-7 | **Eingangspaar gleich gemindert:** beide Eingänge < 60 % und Differenz ≤ 20 Prozentpunkte | 60 % / 20 Pp | Ursache U-WR „Begrenzung oder Fehler am Wechselrichter (Leistungsbegrenzung, Derating, Gerätefehler) – oder gleichartige Modulschädigung beider Eingänge“; Maßnahme M-KREUZ |
| DG-8 | **Eingang fast ohne Strom:** Eingang < 30 % und anderer Eingang ≥ 45 % | 30 / 45 % | Ursache U-STRANG-OFFEN „Strang ohne Verbindung (Strangsicherung, Stecker)“; Maßnahme M-SICHERUNG; wenn Riso des WR < 5 MΩ zusätzlich U-ISO „Isolationsfehler möglich“ und M-ISO |
| DG-9 | **Ein Strang von zwei schwach:** Eingang mit ≥ 2 Strängen 30–60 %, anderer Eingang ≥ 70 % | – | Ursache U-STRANG-SCHWACH; Maßnahme M-SICHERUNG |
| DG-10 | **Spannung je Modul zu niedrig:** U / `module_je_strang` < 85 % des Medians U/Modul aller unauffälligen Eingänge (Anteil ≥ 80 %, DG-1/2/3 ohne Hinweis) | 0,85 | wenn Eingang < 80 %: Ursache U-BYPASS „Module ohne Beitrag (Bypassdiode, Modul)“, Anzahl = rund((U_soll − U)/U_modul), Maßnahme M-MODUL; wenn Eingang ≥ 80 %: Hinweis „Belegung weicht vom Plan ab“ |
| DG-11 | **Positionsmuster:** ≥ 4 Reihen mit ≥ 2 WR; der WR an Position 1 ist in ≥ 75 % der Reihen der schwächste der Reihe | 75 % | Hinweis „Auffällig: jeweils erster Wechselrichter der Reihe schwach – gemeinsame Ursache prüfen (Einstellung, Bauart, Verkabelung)“ |
| DG-12 | **WR ohne Werte:** Status nicht vorhanden → `befund` „Wechselrichter fehlt“; nicht angeschlossen → `nicht_bewertbar` | – | |
| DG-13 | **Riso** (vorhandene Regel `DC-WR-RISO`) | ≥ 1 MΩ i. O., < 1 befund, < 0,1 gefahr | zusätzlich Kennzeichnung „niedrigster Wert der Anlage“ |
| DG-14 | **Summe:** Σ P aller WR, Soll = Referenz × Σ kWp aller WR (auch fehlender), Anteil, Fehlbetrag kW je Ursache | – | Kennzahlen |

## Maßnahmen (geschlossene Liste)
- **M-KREUZ:** Display prüfen (Leistungsbegrenzung, Derating, Fehlerspeicher), Einstellungen mit gut laufendem WR gleicher Bauart vergleichen, PMU/RS485-Begrenzung prüfen; dann Kreuztausch der Strangstecker mit Nachbar-WR gleicher Bauart (DC-Trenner aus). Schwäche wandert mit → Module/Leitungen; bleibt → Wechselrichter (Einstellung oder Tausch).
- **M-SICHERUNG:** WR freischalten, Strangsicherungen auf Durchgang, MC4-Stecker sichten, defekte Sicherung gleichen Typs ersetzen.
- **M-ISO:** vor dem Wiederzuschalten Strang mit Installationstester auf Isolation messen.
- **M-MODUL:** bei Sonne Leerlaufspannung je Modul messen; Module mit ⅓ oder ⅔ weniger Spannung → Bypassdiode/Anschlussdose/Modul tauschen.
- **M-WR-ERSATZ:** fehlenden WR gleichwertig ersetzen (Leistung, MPP-Eingänge, Belegung).
- **M-REINIGUNG** (Hinweis, wenn Verschmutzung „stark“ erfasst): Reinigung, danach Wiederholungsmessung.
- **M-ABLESUNG:** Wert am Display erneut ablesen (bei DG-1/2/3).

## Erwartung Referenzfall A (`referenzfall-a-auslese.json`) – Abnahmetest D10
- Referenz 402 W/kWp (Median 5.5, 7.4, 6.3, 6.5, 4.2); Σ P 59,2 kW, Soll ≈ 89,5 kW (WR in Betrieb) → 66 %.
- Stark eingeschränkt: 1.1 (35 %), 1.2 (46 %), 2.1 (26 %), 3.1 (21 %), 4.1 (43 %), 5.2 (33 %), 6.1 (20 %), 7.1 (24 %), 7.2 (50 % gerundet, 49,6 %).
- Eingeschränkt: 2.2 (52 %), 5.1 (79 %), 6.2 (61 %).
- In Ordnung: 3.2, 4.2, 5.3, 5.5, 6.3, 6.4, 6.5, 7.4.
- DG-7 (M-KREUZ): 1.1, 1.2, 2.1, 3.1, 4.1, 6.1, 7.1.
- DG-8: 5.2 E1, 6.2 E1 (beide Riso < 5 MΩ → auch M-ISO).
- DG-9: 2.2 E2, 7.2 E2.
- DG-10 (Median U/Modul ≈ 31,0 V): 4.1 E1 Module ohne Beitrag (≈ 5 Module, 75 %); 3.2 E1 Hinweis „Belegung weicht ab“ (82 %, Eingang 121 %); 3.2 E2 Module ohne Beitrag (≈ 4, 79 %, Eingang 61 %).
- DG-1/2/3: Hinweise mindestens bei 6.1 E1 (68 V), 6.2 E2, 6.3 E2, 7.1 E1 (U > Uoc), 4.1 E2, 4.2 E2, 7.2 E1/E2 (P ≠ U×I).
- DG-11: Hinweis Positionsmuster (6 von 7 Reihen).
- DG-12: 7.3 „Wechselrichter fehlt“; 5.4 `nicht_bewertbar` am 02.12.
- Nachtrag 03.12. (Nebel): 5.4 Leistungsurteil `nicht_bewertbar` (DG-0), Riso 6,19 MΩ i. O.
- Riso: alle ≥ 1 MΩ i. O.; niedrigste 6.4 (2,1), 5.2 (2,2), 6.2 (3,7).
- Kein Wert in der Ausgabe darf erfunden sein: 5.1 E2, 5.3 E1, 5.5 E1 ohne U/I → DG-1/2/3/10 für diese Eingänge `nicht_bewertbar`, Leistungsanteil aus P aber berechnet.
