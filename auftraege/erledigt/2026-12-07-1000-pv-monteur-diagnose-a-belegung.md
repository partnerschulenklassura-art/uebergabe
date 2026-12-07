---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-12-07-0945-pv-monteur-fehlersuche-bestandsaufnahme
---
# Was soll passieren
Bau des Moduls „Ertragsdiagnose“ nach deinem Paketplan. **Dieser Auftrag: D1 + D2 + D3.** Gesamtlimit 30 min, Rückmeldung spätestens nach 22 min; nach jedem grünen Teil committen. Gezielte Tests mit `timeout 300`, keine Gesamtsuite. Nichts ausliefern, kein PM2, keine .env.

## Antworten auf deine Fragen
1. Begehungsdaten: `projekte/pv-monteur/diagnose/referenzfall-a-auslese.json` im Übergabe-Repo (anonymisiert, „Referenzfall A“). Fachregeln und erwartete Ergebnisse: `projekte/pv-monteur/diagnose/REGELN-DIAGNOSE.md`. Nach `tests/daten/` kopieren; keine Kunden- oder Ortsnamen in Tests oder Commits.
2. Display-Auslese als eigener Vorgang mit Prüfanlass `fehlersuche` und neuen Messpunkten (dein Vorschlag D4).
3. Diagnose als getrennter Anhang „Berechnete Kennzahlen (Ertragsdiagnose)“ ohne Wirkung auf das Gesamtergebnis des Protokolls.
4. `PVM_DIAGNOSE` setzt nur `PVM_ANLAGENDATEN` voraus, nicht `PVM_FEHLERSUCHE`.
5. Lastgänge: späteres eigenes Paket (L1–L3), nicht jetzt.
6. Kein Ausrollen. Zweig `diagnose` von `release-2026-11-27-iws` (Live-Stand) abzweigen und `modulanzahl` hineinmergen (kwp/modul_wp je Teilfläche). Gibt es Konflikte, die länger als 5 min dauern: ohne `modulanzahl` weiterarbeiten und das in der Rückmeldung nennen. `steinpleis-import` nicht mergen.
Die neuen JSON-Felder (`wr_belegung`, Messpunkte, Serverfeld `diagnose`) sind für den Zweig freigegeben; live geht erst nach Andres Freigabe.

## D1–D3
- D1 `lib/diagnose-riegel.js` (`PVM_DIAGNOSE`, nur mit `PVM_ANLAGENDATEN`), Schalterstand im Browser.
- D2 `wr_belegung[]` an der Anlage: `{wr_instanz_id, wr_bezeichnung, reihe, position_in_reihe, typ, kwp, eingaenge:[{eingang_nr, straenge, module_je_strang, modul_wp}], teilflaeche}`; Zusammenhang mit `positionen[]` prüfen. Zusätzlich am Moduldatenblatt `modul_vmpp` (V, optional).
- D3 reine Rechnung Belegung (`public/js/db/diagnose/belegung.js` + `lib/diagnose/belegung.js`): kWp je Eingang und je WR, Modulleistung je WR = kWp/Modulanzahl, Summe gegen `leistung_kwp` (Abweichung > 0,5 % → Hinweis).
- Test D3 mit dem Referenzfall: Σ kWp aller 22 WR = 246,89; WR 5.2: 62 Module, ≈ 230 Wp; WR 1.1: 38 Module, ≈ 235 Wp.

# Abnahmekriterien
- Zweig `diagnose` mit D1–D3, Tests grün, Commit-Hashes in der Rückmeldung.
- Kurze Liste, was für D4/D5 vorbereitet ist.
