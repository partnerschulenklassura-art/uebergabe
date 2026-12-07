---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-12-07-1002-pv-monteur-diagnose-c-urteil
---
# Was soll passieren
Weiter auf Zweig `diagnose` (Worktree `.wt-diagnose`). Gesamtlimit 30 min, Rückmeldung spätestens nach 22 min, nach jedem grünen Teil committen. Gezielte Tests mit `timeout 300`, keine Gesamtsuite. Nichts ausliefern, kein PM2, keine .env. Fehlt ein Vorgänger-Teil, zuerst den fertigstellen und melden.

## D7 + D8 + Belegungsmaske
- D7 Server-Hülle in der Neubewertung, Serverfeld `diagnose` am Vorgang (Prüfanlass `fehlersuche`), Eingänge: Display-Messpunkte des Vorgangs + `wr_belegung` + Moduldatenblatt + Witterung/Einstrahlung des Vorgangs. Nur bei offenem Schalter.
- Belegungsmaske an der Anlagenakte: Tabelle je WR (Bezeichnung, Reihe, Position, Typ, kWp) mit Eingängen (Stränge, Module je Strang, optional Wp); Summenhinweise aus D3 live anzeigen.
- D8 Anzeige `public/js/panels/bauprotokoll/diagnose-tafel.js`, nur lesen, Kopf „Berechnet aus Messwerten des Monteurs“: Referenz, Summe/Soll, Tabelle je WR (Klasse als Ampel, Anteil, E1/E2, Ursachen, Maßnahmen), Anlagen-Maßnahmenliste in Reihenfolge, Hinweise (Positionsmuster, Ablesung, Reinigung).
- Test: Server-Durchlauf mit dem Referenzfall als Vorgang ergibt dieselbe Ausgabe wie `tests/diagnose-referenzfall-a.test.js`.

# Abnahmekriterien
- Tests grün. In der Rückmeldung die URL/Route, unter der man die Tafel auf einer Vorschau-Instanz mit Testdaten sehen kann (falls ohne Eingriff an Nginx/PM2 möglich: lokale Testinstanz mit Attrappen-Datenpfad, sonst nur Beschreibung).
