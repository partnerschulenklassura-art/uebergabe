Ich warte auf das Ergebnis von `karte-ag-klient` und `w6-3-c5-spur` (je bis 300 s).

`karte-ag-klient` läuft allein grün (251 s, knapp unter dem Limit). Ich warte noch auf `w6-3-c5-spur`.

---
status: teilweise
vorschau_url:
commits: 049b753d
---
## Umgesetzt
- **Der Volllauf war schon fertig, deshalb habe ich keinen neuen Abschnitt gestartet.** Stand 1180/1180 (die Suite zählt jetzt 1180 Dateien statt 1179) auf 6bd27f9d: 1161 ok, 12 rot, 7 Zeitlimit, offen 0. Stattdessen habe ich alle nicht grünen Dateien ausgewertet, auf der Spitze von `diagnose` jeweils einzeln nachgelaufen.
- **Altlast, auf `release-2026-11-27-iws` gleich rot (2 von 3 Belegen):**
  - `gate-delta-nr196-server`: Die Wege `/api/v1/cockpit` und `/api/v1/leistungscheck` fehlen in der Ausnahmeliste.
  - `dateigrenzen`: `routes/benutzer.js` hat 203 Zeilen, `tests/kundenbetrieb-iws.test.js` hat 227 (Grenze 200).
- **Kommt aus `diagnose`, behoben in `.wt-diagnose` (Commit 049b753d):**
  - `auslieferung-wachen`: Regelwerk-ids (`AC-U-LEERLAUF`, `AC-U-LL`, `WR-I-AC`) standen in Kommentaren im ausgelieferten Code (Regel R23). Ich habe sie umformuliert.
  - `weg-zu-ende` (der dritte Beleg, auf dem Release grün): Die zweite Stelle der Zählungen war nicht mitgezogen. Klient-Pfade 68 → 77, alle aus der Diagnose-Oberfläche. Inventar 71 → 75 und 68 → 69, passend zu `vorzustand-inventar`.
  - `w2b-3`: Das dritte Dateifeld ist der CSV-Import der Diagnose. Der Test kennt es jetzt und prüft, dass es nur CSV annimmt, also kein Bildweg ist.
  - `teilflaechen-kwp-maske`: TM-1 erwartete noch den alten Hinweistext. Der neue kommt aus der Modulanzahl-Maske (dc8f57c4, in `diagnose` enthalten). Die Warnung erscheint weiter nur, wenn die Rechnung nicht glatt aufgeht.
  - `saetze-klient` SK-5: Drei neue Meldungen in der Oberfläche enthielten „Server“ oder „bitte“. Neu heißen sie „Die Anfrage wurde abgelehnt.“, „Zuerst eine CSV-Datei wählen.“ und „… Module — prüfen.“
  - Alle geänderten Dateien laufen grün, außerdem `vorzustand-inventar`, `diagnose-oberflaeche` und `modulanzahl`.
- **Rot nur unter Last im Volllauf, einzeln grün:**
  - `heute-sprung` (55 s) und `gate2-w2-fuss-haftet-chromium` (15 s).
  - `a10j-neuzeichnen` (92 s) ist auf der aktuellen Spitze grün, bf9bab77 hat es behoben.
- **Zeitlimit im Volllauf, einzeln grün:** `karte-ag-klient` (251 s, knapp unter dem 300-s-Limit) und `w6-3-c5-spur` (191 s).
- **`release-2026-12-07-diagnose` steht jetzt auf 049b753d** (vorgespult von a31b70c0). Das Online-Kommando, nicht ausgeführt:
  `bash <(git -C /root/pv-monteur show release-2026-12-07-diagnose:scripts/diagnose-online.sh) release-2026-12-07-diagnose`
- Kein PM2, keine .env, nichts ausgeliefert. Neue Hilfsskripte liegen nur unter `scratchpad/` im Haupt-Worktree und sind nicht committet.

## Offen für Andre
- **Noch rot, nicht behoben (unklar, ob aus `diagnose`):**
  - `saetze-klient` SK-8: 43 statt höchstens 40 Hinweise über 140 Zeichen. Die drei neuen sind Fachtexte (Maßnahmen und eine Quellennotiz) in `public/js/db/diagnose/katalog.js`. Kürzen oder in die Satztabelle verschieben ist eine inhaltliche Entscheidung.
  - `schritt-assistent` SA-1/SA-2: Die Wissensbasis hat 595 statt 575 Einträge, das sind die 20 neuen Diagnose-Messpunkte. Sie erscheinen dort auch bei geschlossenem Riegel `PVM_DIAGNOSE`. Den Zählwert habe ich bewusst nicht angepasst, siehe Fragen.
  - `kalt-verdeckt-sichtbar-chromium` M-2 bleibt auch einzeln rot: Nach der Antwort von `karte-handy-stand` wird das sichtbare Panel nicht größer gezeichnet. Ob das Altlast ist, ist nicht belegt, weil die drei Release-Belege aufgebraucht sind. Im Diff Release → `diagnose` hat kein Commit diesen Test oder `karte-handy-stand.js` geändert.
- **Diese 5 Zeitlimit-Dateien sind nicht einzeln nachgelaufen:** `skala-chromium`, `skala-sichtbar-chromium`, `stil-schnappschuss-chromium`, `w5-12-fenster-chromium`, `w6-3-c12-w234`. Je bis zu 5 Minuten hätten das Zeitfenster gesprengt. Die vier nachgelaufenen Zeitlimit-Dateien waren alle grün, das spricht für Last.

## Fragen an Claude Desktop
1. Sollen die Diagnose-Messpunkte in der Wissensbasis (Prüfer-Frage) hinter dem Riegel `PVM_DIAGNOSE` stehen, so wie `/messpunkte` es seit RP1 macht? Wenn nein, ziehe ich SA-1/SA-2 auf 595 nach.
2. SK-8: Sollen die drei langen Katalogtexte der Diagnose in die Satztabelle (Alt/Neu mit Kurzfassung ≤ 140 Zeichen)? Oder soll die Ratsche bewusst auf 43 angehoben werden?
3. Darf der nächste Auftrag `kalt-verdeckt-sichtbar-chromium` und eine Zeitlimit-Datei auf `release-2026-11-27-iws` gegenprüfen, um Altlast sicher festzustellen?
