---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-12-07-1000-pv-monteur-diagnose-a-belegung
---
# Was soll passieren
Weiter auf Zweig `diagnose`: **D4 + D5.** Gesamtlimit 30 min, Rückmeldung spätestens nach 22 min, nach jedem grünen Teil committen. Gezielte Tests mit `timeout 300`. Nichts ausliefern, kein PM2, keine .env. Ist der Zweig `diagnose` nicht vorhanden (Auftrag …1000… gescheitert), zuerst nur D1–D3 fertigstellen und das melden.

- D4 Messpunkte Display-Auslese (ohne eigenes Urteil, `erfassung: 'monteur'`): `WR-P-DC-EINGANG` (W), `WR-U-DC-EINGANG` (V), `WR-I-DC-EINGANG` (A) je Eingang; `WR-I-AC` (A, je WR, optional L1–L3); `WR-ABLEITSTROM` (mA); vorhandenes `DC-WR-RISO` weiterverwenden. Inventarwachen nachziehen und begründen.
- D5 reine Rechnung `public/js/db/diagnose/auslese.js` + `lib/diagnose/auslese.js` nach `projekte/pv-monteur/diagnose/REGELN-DIAGNOSE.md`, Regeln **DG-0 bis DG-6 und DG-14** (Wetter-Gate, Plausibilität, spezifische Leistung, Referenz = Median der besten 25 %, Klassen, Anteil je Eingang, Summe). Jede Zahl mit `herkunft: 'berechnet'` und `aus: [...]`. Schwellen in `regelwerk/maschinenfelder.js`. Fehlende Werte nie ergänzen.
- Test `tests/diagnose-auslese.test.js` mit `tests/daten/referenzfall-a-auslese.json`: Referenz 402 W/kWp (±1), Σ P 59.202 W, Klassen exakt wie in „Erwartung Referenzfall A“, Plausibilitätshinweise wie dort, Nebel-Nachtrag → `nicht_bewertbar`.

# Abnahmekriterien
- Tests grün, Commits genannt. Abweichungen von der Erwartung nicht „passend machen“, sondern in der Rückmeldung mit Zahl begründen.
