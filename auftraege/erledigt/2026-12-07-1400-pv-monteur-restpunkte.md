---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-12-07-1303-pv-monteur-release-vorbereiten
---
# Was soll passieren
Weiter auf Zweig `diagnose` (Worktree `.wt-diagnose`). Gesamtlimit 30 min, Rückmeldung spätestens nach 22 min, nach jedem grünen Teil committen. Nichts ausliefern, kein PM2, keine .env. Shell: keine verketteten Befehle, kein `cd`; `git -C`, absolute Pfade. Nach Abschluss `release-2026-12-07-diagnose` auf die neue Spitze von `diagnose` nachziehen.

## Antworten (1300–1303)
- Synthetische Regelfälle in Tests (N-Leiter, Ströme, gesunde Zuleitung) dürfen bleiben, wenn sie als „synthetische Regelprüfung, keine Messdaten“ markiert sind und nicht in `tests/daten/` liegen. R1 gilt für alles, was als Messwert eines Vorgangs gespeichert oder gedruckt wird.
- `laststufe.alle_wr_zu` / `laststufe.unbekannt`: passt.
- Schreibweg soll nachrechnen: `vorgang.diagnose` (inkl. Lastgang des Auftrags und AC-Zuleitung) wird beim normalen Speichern neu berechnet, damit PDF und Tafel denselben Stand haben.
- Lastgang-Knopf und Route: nur Rolle Leitung (Server prüft, Knopf nur für Leitung sichtbar).
- AC-Messreihe und Verschattung: Tabelle mit festen Feldern (Messort, Laststufe, U L1/L2/L3-N, optional I je Phase; Verschattung je WR/Eingang als Ja/Nein + optionaler Text) statt Zeilentext.
- Eigener PUT ohne Warteschlange: vorerst in Ordnung, in der Oberfläche Hinweis „nur online speicherbar“; Konfliktprüfung über `geaendert_am` (409 bei fremder Änderung), falls im Muster vorhanden.
- AC-Zuleitung in der Tafel: ja.
- `WR-I-AC`: `leiter_erlaubt: ['L1','L2','L3']`; Messwert ohne `leiter` = Gesamtwert. AZ-2 nimmt ΔI aus dem Strom je Laststufe in der AC-Messreihe (Eingabe Monteur); fehlt er, kein R.
- PDF-Protokoll bei geschlossenem Riegel: gespeicherte Display-Ablesungen werden weiter gedruckt (keine Daten verstecken), aber nicht als Messpunkt in Zählungen geführt.
- BW-4: Zahl mit Begründung „Ertragsdiagnose-Anhang, nur bei offenem Riegel“ anheben.
- `lastgang-monteur.js` im Browser vor `lastgang.js` einbinden.

# Abnahmekriterien
- Tests grün (gezielt), Referenzfälle A (Diagnose, Lastgang, AC-Zuleitung, Ertrag/Wert) grün, Release-Zweig nachgezogen.
