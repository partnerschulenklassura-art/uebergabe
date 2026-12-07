---
status: erledigt
vorschau_url:
commits: dd21366a
---
## Umgesetzt
D5 war schon fertig (da7732ff). Auf Zweig `diagnose` (Worktree `.wt-diagnose`) sind jetzt D6 und D10 fertig, in einem Commit. Nichts ist ausgeliefert. Die gezielten Tests sind grün: Diagnose und Stromfreiheit 70 von 70, Regelwerk und Hygiene 319 von 319.

- **D6 Katalog** `lib/regelwerk/diagnose-ursachen.js`: die geschlossene Liste mit Ursachen, Maßnahmen und Hinweisen. Die Texte stehen wörtlich so wie in `REGELN-DIAGNOSE.md`. Ein Code, der nicht in der Liste steht, bricht mit Fehler ab.
- **D6 Urteil** `public/js/db/diagnose/urteil.js`, aufgerufen über `lib/diagnose/urteil.js`:
  - Die Regeln DG-7 bis DG-13 sind umgesetzt.
  - `diagnose(fall)` rechnet Auslese und Urteil in einem Lauf.
  - Alle Schwellen stehen als neue Einträge `diagnose_*` in den Maschinenfeldern. Es gibt keinen Eintrag mit dem Wert 0,5, die Gegenprobe S-1 bleibt also grün.
  - Für jeden WR und jeden Eingang gibt es Ursachen, Maßnahmen (nach Fehlbetrag in kW sortiert) und Hinweise. Dazu kommen eine Maßnahmenliste für die ganze Anlage und der Fehlbetrag je Ursache ohne Doppelzählung.
  - Jede Zahl trägt `herkunft: 'berechnet'` und `aus[]`.
- **D10** `tests/diagnose-referenzfall-a.test.js`: ein kompletter Durchlauf Belegung → Auslese → Urteil. Jeder Punkt aus „Erwartung Referenzfall A“ ist eine eigene Prüfung, 27 Tests.

**Ausgabe Referenzfall A** (Referenz 402,4 W/kWp, Median U/Modul 31,0 V; Σ P 59,2 kW von 89,5 kW Soll, also 66 %)

| WR | Klasse | Anteil | E1 / E2 | Ursachen | Maßnahmen (Fehlbetrag kW) | Hinweise | Riso |
|---|---|---|---|---|---|---|---|
| 1.1 | stark eingeschränkt | 35 % | 32 / 38 | U-WR | M-KREUZ 2,3 | – | 20 i. O. |
| 1.2 | stark eingeschränkt | 46 % | 43 / 49 | U-WR | M-KREUZ 1,9 | – | 20 i. O. |
| 2.1 | stark eingeschränkt | 26 % | 19 / 34 | U-WR | M-KREUZ 2,8 | – | 20 i. O. |
| 2.2 | eingeschränkt | 52 % | 71 / 40 | U-STRANG-SCHWACH E2 | M-SICHERUNG E2 1,7 | – | 20 i. O. |
| 3.1 | stark eingeschränkt | 21 % | 20 / 22 | U-WR | M-KREUZ 2,8 | – | 20 i. O. |
| 3.2 | in Ordnung | 91 % | 121 / 61 | U-BYPASS E2 (≈4 Module) | M-MODUL E2 0,7 | Belegung weicht ab E1 (82 %) | 20 i. O. |
| 4.1 | stark eingeschränkt | 43 % | 37 / 50 | U-WR, U-BYPASS E1 (≈5 Module) | M-MODUL E1 1,1; M-KREUZ 0,9; M-ABLESUNG E2 | Ablesung E2 (DG-1) | 20 i. O. |
| 4.2 | in Ordnung | 95 % | 79 / 111 | – | M-ABLESUNG E2 | Ablesung E2 (DG-1) | 17,9 i. O. |
| 5.1 | eingeschränkt | 79 % | 61 / 96 | – | – | keine Ursache aus der Liste | 4,3 i. O. |
| 5.2 | stark eingeschränkt | 33 % | 13 / 51 | U-STRANG-OFFEN E1, U-ISO E1 | M-SICHERUNG E1 2,4; M-ISO E1 2,4 | – | 2,2 i. O. |
| 5.3 | in Ordnung | 92 % | 102 / 83 | – | – | – | 5,7 i. O. |
| 5.4 | nicht bewertbar (DG-12) | – | – | – | – | – | – |
| 5.5 | in Ordnung | 111 % | 110 / 111 | – | – | – | 10,6 i. O. |
| 6.1 | stark eingeschränkt | 20 % | 20 / 20 | U-WR | M-KREUZ 3,2; M-ABLESUNG E1 | Ablesung E1 (DG-1, DG-3) | 9 i. O. |
| 6.2 | eingeschränkt | 61 % | 25 / 97 | U-STRANG-OFFEN E1, U-ISO E1 | M-SICHERUNG E1 2,1; M-ISO E1 2,1; M-ABLESUNG E2 | Ablesung E2 (DG-1, DG-2) | 3,7 i. O. |
| 6.3 | in Ordnung | 100 % | 103 / 98 | – | M-ABLESUNG E2 | Ablesung E2 (DG-1, DG-2) | 5,9 i. O. |
| 6.4 | in Ordnung | 91 % | 94 / 89 | – | – | niedrigster Riso der Anlage | 2,1 i. O. |
| 6.5 | in Ordnung | 98 % | 96 / 99 | – | – | – | 11,5 i. O. |
| 7.1 | stark eingeschränkt | 24 % | 25 / 24 | U-WR | M-KREUZ 3,1; M-ABLESUNG E1 | Ablesung E1 (DG-1, DG-2) | 7,4 i. O. |
| 7.2 | stark eingeschränkt | 49,5 % | 82 / 32 | U-STRANG-SCHWACH E2 | M-SICHERUNG E2 1,8; M-ABLESUNG E1, E2 | Ablesung E1, E2 (DG-1) | 8,5 i. O. |
| 7.3 | Wechselrichter fehlt | – | – | WR-fehlt | M-WR-ERSATZ 4,1 | – | – |
| 7.4 | in Ordnung | 101 % | 99 / 102 | – | – | – | 16,6 i. O. |

**Für die ganze Anlage:**
- Hinweis Positionsmuster: 6 von 7 Reihen (86 %).
- M-REINIGUNG, weil Verschmutzung „stark“ erfasst ist.
- Fehlbetrag je Ursache: U-WR 17,1 kW, U-STRANG-OFFEN 4,5 kW, WR-fehlt 4,1 kW, U-STRANG-SCHWACH 3,5 kW, U-BYPASS 1,8 kW.
- Reihenfolge der Maßnahmen: 7.3 M-WR-ERSATZ → 6.1, 7.1, 3.1, 2.1 M-KREUZ → 5.2 E1 M-SICHERUNG + M-ISO → 1.1 M-KREUZ → 6.2 E1 M-SICHERUNG + M-ISO → 1.2 M-KREUZ → 7.2 E2 und 2.2 E2 M-SICHERUNG → 4.1 E1 M-MODUL → 4.1 M-KREUZ → 3.2 E2 M-MODUL → Ablesungen → Reinigung.

**Nachtrag 03.12. (Nebel):** Bei 5.4 ist das Leistungsurteil nicht bewertbar (DG-0), der Riso von 6,19 MΩ ist in Ordnung.

**Abweichungen:** Alle Erwartungen sind erfüllt. Bei 7.2 liegt der Anteil bei 49,50 % statt 49,6 %, weil die Referenz ungerundet 402,41 ist. Die Klasse ändert sich dadurch nicht.

**Festlegungen von mir** (nicht in den Fachregeln vorgegeben):
1. **DG-10 nur ohne Ablesehinweis:** Ein Eingang mit Hinweis aus DG-1/2/3 bekommt bei DG-10 `nicht_bewertbar` („erst erneut ablesen“). Ohne diese Regel würde 6.1 E1 (68 V) als „etwa 19 Module ohne Beitrag“ gemeldet.
2. **Fehlbetrag bei U-WR:** U-WR bekommt nur den Rest des WR, wenn ein Eingang schon eine eigene Ursache hat. Bei 4.1 steht deshalb M-MODUL (1,1 kW) vor M-KREUZ (0,9 kW).
3. **Fehlbetrag bei U-ISO:** M-ISO hat denselben Fehlbetrag wie M-SICHERUNG, U-ISO wird in der Summe je Ursache aber nicht mitgezählt.
4. **M-ABLESUNG** erscheint nur einmal je Eingang, auch wenn mehrere Plausibilitätsregeln anschlagen.

## Offen für Andre
- Nichts.

## Fragen an Claude Desktop
1. Für U-STRANG-SCHWACH gibt `REGELN-DIAGNOSE.md` keinen Text vor. Ich habe „Ein Strang von mehreren ohne Beitrag (Strangsicherung, Stecker)“ eingesetzt. Bitte bestätigen oder einen Text vorgeben.
2. Zwei Hinweise habe ich ergänzt, die nicht in der Vorgabe stehen:
   - H-OHNE-URSACHE: ein WR mit Befund, für den keine Regel greift (hier 5.1 mit E1 61 %; laut Anlage ist E1 evtl. zeitweise verschattet).
   - H-RISO-NIEDRIGSTER als Hinweis-Code.
   Sollen beide so in die geschlossene Liste?
3. Ist die Reihenfolge bei 4.1 so richtig (M-MODUL vor M-KREUZ)? Oder soll die Maßnahme für den ganzen WR immer vor den Maßnahmen für einzelne Eingänge stehen?
4. Im Browser wird das Urteil den Katalog aus `lib/regelwerk` als Parameter brauchen. Wie er dorthin kommt (eigene Route oder als Datei unter `public/`), soll das mit der Maske in einem späteren Schritt entschieden werden?
