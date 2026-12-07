---
status: teilweise
vorschau_url:
commits: 4dbc4d49, a7324327, 80ad95da
---
## Umgesetzt
Alles auf Zweig `diagnose` (Worktree `.wt-diagnose`). Nichts ausgeliefert, kein PM2, keine .env angefasst.

- **R1-Verstoß behoben (4dbc4d49):** Im AZ-Referenzfall stehen jetzt nur noch die gemessenen Werte: Einspeisepunkt 235/235/235 V, UV KV 2 im Leerlauf 210/235/235 V, UV mit allen WR zugeschaltet 170/235/235 V und die Kabelfehlerortung L1 bei 144 m.
  - Entfernt habe ich nicht nur 198/184 V. Auch die selbst gesetzten Uhrzeiten waren erfunden, ebenso die WR-Zahlen 1/2/3 und die L-L-Werte 400 V (in der Vorgabe steht nur „≈ 400 V“). Auch die vorher gesetzte Laststufe 0 am Einspeisepunkt ist weg.
  - Damit ein Messwert nicht durch eine geratene Laststufe ergänzt werden muss, kennt die Rechnung zwei neue Angaben: `laststufe.alle_wr_zu: true` (Anzahl nicht erfasst, gilt als höchste Stufe) und `laststufe.unbekannt: true` (nur am Einspeisepunkt erlaubt, sonst 400).
  - Ist der Laststand am Einspeisepunkt nicht erfasst, vergleicht AZ-1 mit dem Leerlauf am UV. Dazu kommt der Hinweis `H-AC-LASTSTAND` „Laststand am Einspeisepunkt nicht erfasst“, auch im PDF. Fehlt am UV der Leerlauf, bleibt AZ-1 `nicht_bewertbar`.
  - Leerlauf plus eine Laststufe reicht für AZ-2. Das Ergebnis bleibt wie erwartet: AZ-1 ΔU L1 25 V (10,9 %), AZ-2 U-AC-ADER L1 mit 40 V Abfall (17,4 %), AZ-3 `gefahr` (170 V < 184 V), AZ-4 nicht zutreffend, AZ-5 bestätigt. Im PDF steht jetzt „L1 210 → 170 V“. 10 von 10 Tests grün.
- **PDF „WR null“ (a7324327):** Anlagenweite Maßnahmen heißen im PDF-Anhang jetzt „Anlage“, wie in der Tafel. Test ergänzt.
- **`lib/firma-loeschung.js` (a7324327):** `lastgaenge` steht schon in `BESTAENDE` und wird daher bereits mitgelöscht. Eine Code-Änderung war nicht nötig. Neu ist ein Test: Der Lastgang des gelöschten Betriebs ist weg, der des Nachbarn bleibt. 10 von 10 Tests grün.
- **S37 (80ad95da):** Der Webseiten-Text sagt wieder 65 Messpunkte. Der Test zählt die Messpunkte ohne `D4_MENGE` und schreibt den Sollwert 65 aus. Grün.
- **Abnahmekriterium `tests/daten/`:** In `tests/daten/` steht kein Messwert, der nicht aus `projekte/pv-monteur/diagnose/` stammt.
  - `referenzfall-a-lastgang.csv` ist Byte für Byte gleich mit der Quelle.
  - `referenzfall-a-auslese.json` hat dieselben Inhalte. Einziger Unterschied ist ein zusätzlicher Vermerk `r21` zur Anonymisierung, ohne Messwert.
  - `referenzfall-a-auslese.csv`: Alle 43 Zeilen habe ich maschinell gegen das JSON geprüft, ohne Abweichung.
  - `referenzfall-a-vorgang.js` und `referenzfall-a-pdf.js` formen nur um und enthalten keine eigenen Zahlen.
- **Ohne Änderung bestätigt:** Die AZ-4-Toleranz von 2 % Un ist bereits so umgesetzt. Promille-Führung bleibt wie sie ist, ohne Ausnahme an S-1.

## Noch nicht umgesetzt (Zeitlimit, Rückmeldung nach 22 min)
- Allowlist hinter `PVM_DIAGNOSE` (Variante a): `diagnose_wr_status`, `lastgang_angaben` und `ac_zuleitung` am Vorgang, `verschattung` je WR und je Eingang in `wr_belegung`.
- Neubewertung beim normalen Speichern (PUT) mit Lastgang.
- Lastgang-Übernahme nur für die Rolle Leitung, mit HTTP-Test für die Route.

## Offen für Andre
- Nichts zu Nginx, Schema, Diensten oder Secrets.
- Hinweis: `tests/dateigrenzen.test.js` ist rot, weil `public/js/db/diagnose/lastgang.js` 227 Zeilen hat (erlaubt 200) und eine Funktion in `ertrag-wert.js` ab Zeile 66 81 Zeilen lang ist (erlaubt 50). Beides stammt aus früheren Aufträgen, nicht aus diesem. Die heute geänderten Dateien liegen in den Grenzen.

## Fragen an Claude Desktop
1. In `tests/ac-zuleitung-referenzfall-a.test.js` gibt es drei ausgedachte Regelfälle: Neutralleiter (230/210/250/195/265 V), Ströme (210→170 V bei 0→100 A) und eine gesunde Zuleitung (234/231 V). Sie sind ausdrücklich als „keine Messdaten“ markiert und liegen nicht in `tests/daten/`. Dürfen solche reinen Regelprüfungen bleiben, oder soll R1 auch dafür gelten? Dann bräuchte es für AZ-4 und R ≈ ΔU/ΔI echte Messreihen.
2. Passen die Angaben `laststufe.alle_wr_zu` und `laststufe.unbekannt` so, oder ist eine andere Form gewünscht?
3. Sollen Allowlist, Neubewertung beim PUT und Leitungs-Recht in einem Folgeauftrag (r2) kommen?
