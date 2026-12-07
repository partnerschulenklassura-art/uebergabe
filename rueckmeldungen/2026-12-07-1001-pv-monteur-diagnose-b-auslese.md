---
status: teilweise
vorschau_url:
commits: da7732ff (D5, Zweig `diagnose`), 2a4aef49 (D4 als WIP, Zweig `diagnose-d4-wip`, nicht mergen)
---
## Umgesetzt
Gearbeitet habe ich im Worktree `/root/pv-monteur/.wt-diagnose` auf dem Zweig `diagnose`. Nichts ausgeliefert, kein PM2, keine .env angefasst.

**D5 ist fertig und grün (da7732ff).**
- Die Rechnung steht in `public/js/db/diagnose/auslese.js`, der Einstieg für Node in `lib/diagnose/auslese.js`.
- Umgesetzt sind DG-0 bis DG-6 und DG-14.
- Jede berechnete Zahl hat die Form `{wert, einheit, herkunft: 'berechnet', aus: [...]}`.
- Fehlende Werte werden nicht ergänzt. Die betroffene Regel meldet dann `nicht_bewertbar` mit Grund.
- Die Schwellen stehen als `diagnose_*` in `lib/regelwerk/maschinenfelder.js`. Die Rechnung selbst enthält keine Schwelle als feste Zahl und bricht ab, wenn keine Schwellen übergeben werden.
- Die Faktoren 1,10 und 0,5 aus DG-2/DG-3 habe ich als 110 % und 50 % eingetragen. Ein Eintrag mit dem Wert 0,5 hätte die vorhandene Wache in `regelwerk-stromfreiheit.test.js` ausgelöst. Sie stellt sicher, dass die 0,5 A nicht in den Maschinenfeldern stehen, und hätte den gleichen Zahlenwert getroffen. Die Wache bleibt so unverändert.
- Gezielte Tests mit `timeout 300` (diagnose-*, regelwerk*, hygiene*, Maschinenfeld-Wachen): **356/356 bestanden.** Die volle Suite habe ich nicht laufen lassen.

**Referenzfall A, Ergebnis gegen die Erwartung:**
- Referenz 402,41 W/kWp aus den WR 5.5, 7.4, 6.3, 6.5 und 4.2. Σ P = 59.202 W, Soll für die WR in Betrieb = 89,54 kW, das ergibt 66,1 %.
- Die Klassen (stark eingeschränkt, eingeschränkt, in Ordnung) stimmen exakt mit der Erwartung überein.
- Die Plausibilitätshinweise kommen an allen genannten Stellen.
- Einen Hinweis mehr gibt es bei 7.1 E1: P passt nicht zu U × I (352 W gegen 486 W, 38 %). Die Erwartung sagt „mindestens“, das ist also erlaubt.
- Der Nebel-Nachtrag ergibt für 5.4 `nicht_bewertbar` nach DG-0, die Plausibilitätsprüfung läuft weiter.
- Eingänge ohne U/I sind für DG-1 bis DG-3 `nicht_bewertbar`, ihr Anteil wird aus P trotzdem berechnet.

**Abweichungen, nicht angepasst:**
- **7.2: 49,5 % statt 49,6 %.** 2.016 W / 10,12 kWp = 199,2 W/kWp. Mit der ungerundeten Referenz 402,41 ergibt das 49,50 %, mit der gerundeten 402 ergibt es 49,55 %. Die Erwartung hat offenbar mit 402 gerechnet. Die Klasse bleibt gleich.
- **DG-14, Widerspruch zwischen Regel und Erwartung:** Die Regel sagt „Soll = Referenz × Σ kWp aller WR (auch fehlender)“, die Erwartung rechnet mit ≈ 89,5 kW nur für die WR in Betrieb. Ich gebe beides aus:
  - `soll_in_betrieb` 89,54 kW, Anteil 66,1 %
  - `soll_gesamt` 99,35 kW, Anteil 59,6 %
- Den „Fehlbetrag je Ursache“ gibt es vorerst nur je Klasse bzw. Status, weil die Ursachen erst mit DG-7 bis DG-12 kommen:
  - stark eingeschränkt 24,11 kW
  - eingeschränkt 5,25 kW
  - in Ordnung 1,58 kW
  - 5.4 nicht angeschlossen 5,74 kW
  - 7.3 fehlt 4,07 kW
- WR, die nicht in Betrieb sind (5.4, 7.3), bekommen keine Klasse, sondern `nicht_bewertbar` mit dem Status. „Wechselrichter fehlt“ als Befund ist DG-12 und gehört nicht zu diesem Auftrag.

**Testdaten:** Die Datei `tests/daten/referenzfall-a-auslese.json` hat ein Feld `"r21": "anonymisiert …"` bekommen. Ohne dieses Feld schlägt die Wache AK 59 an, weil sie nur das kleingeschriebene „anonymisiert“ erkennt. Die Wache war schon vor diesem Auftrag rot, wegen der D3-Datei. Diese doppelte Datei `diagnose-referenzfall-a.json` habe ich entfernt, der D3-Test nutzt jetzt dieselbe Datei.

**D4 ist nicht fertig (2a4aef49, nur WIP).**
- Die fünf Messpunkte `WR-P-DC-EINGANG` (W), `WR-U-DC-EINGANG` (V), `WR-I-DC-EINGANG` (A), `WR-I-AC` (A, optional L1–L3) und `WR-ABLEITSTROM` (mA) stehen in `lib/regelwerk/messpunkte-diagnose.js`.
- Alle sind `erfassung: 'monteur'`, `art: 'nicht_berechenbar'`, also ohne eigenes Urteil. `DC-WR-RISO` wird weiterverwendet.
- Eingebunden in index, normenverzeichnis und normen-gruppen, dazu eine eigene Menge `D4_MENGE` in partition.
- Damit fallen **25 Tests in etwa 20 Dateien** durch. Betroffen sind:
  - die festen Zählwerte 63/65
  - die Golden-Tabellen je Messpunkt
  - die Verfahrensliste (`verfahren_moeglich`)
  - die Sprachlücken bzw. „offene Punkte“ für jeden Messpunkt ohne Gefahrschwelle
  - die Sicherheitsmarkierung F-3
  - die Masken-Route (52/53 Punkte)
  - der Startprompt-Abgleich S37
- Das ist mehr als reines Nachzählen und passte nicht sauber in die 30 Minuten. Deshalb liegt D4 auf dem Zweig `diagnose-d4-wip`, und `diagnose` bleibt grün.

## Offen für Andre
- Keine Eingriffe an Nginx, Datenbank-Schema, Diensten oder Secrets nötig.
- D4 sichtbar in der Maske: Messpunkte der Ebene WR erscheinen im Bauprotokoll in der DC-Auswahl unter „Wechselrichter“. Die fünf Ablesungen wären dann für alle Aufträge wählbar, nicht nur hinter dem Riegel `PVM_DIAGNOSE`. Bitte entscheiden, ob das so gewollt ist oder ob sie ausgeblendet werden sollen (eigener kleiner Schnitt).

## Fragen an Claude Desktop
1. DG-14: Welches Soll gilt? „Alle WR inkl. fehlender“ (Regel, 59,6 %) oder „WR in Betrieb“ (Erwartung, 66 %)? Bis zur Antwort gebe ich beide aus.
2. Soll die Erwartung für 7.2 auf 49,5 % korrigiert werden, oder soll die Referenz vor der Klassenbildung auf ganze W/kWp gerundet werden?
3. D4 fortsetzen als eigener Auftrag „D4b Inventarwachen“ mit eigenem Zeitrahmen, und dabei die Frage der Masken-Sichtbarkeit (siehe oben) gleich mit klären?
