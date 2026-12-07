---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-12-07-1001-pv-monteur-diagnose-b-auslese
---
# Was soll passieren
Weiter auf Zweig `diagnose`: **D6 + D10 (Rechenteil).** Gesamtlimit 30 min, Rückmeldung spätestens nach 22 min, nach jedem grünen Teil committen. Gezielte Tests mit `timeout 300`. Nichts ausliefern. Fehlt D5, zuerst D5 fertigstellen und melden.

- D6 `lib/regelwerk/diagnose-ursachen.js` (geschlossene Liste: U-WR, U-STRANG-OFFEN, U-STRANG-SCHWACH, U-ISO, U-BYPASS, WR-fehlt, Hinweise; Maßnahmen M-KREUZ, M-SICHERUNG, M-ISO, M-MODUL, M-WR-ERSATZ, M-REINIGUNG, M-ABLESUNG – Texte aus `REGELN-DIAGNOSE.md`) und `public/js/db/diagnose/urteil.js` mit den Regeln **DG-7 bis DG-13**. Ergebnis je WR/Eingang: Ursachen, Maßnahmen (sortiert nach Fehlbetrag kW), Hinweise; dazu eine Maßnahmenliste für die ganze Anlage in Reihenfolge des Fehlbetrags.
- D10 `tests/diagnose-steinpleis.test.js` → bitte als `tests/diagnose-referenzfall-a.test.js`: kompletter Durchlauf Belegung → Auslese → Urteil mit dem Referenzfall; alle Punkte aus „Erwartung Referenzfall A“ als einzelne Prüfungen.

# Abnahmekriterien
- Alle Erwartungen aus `REGELN-DIAGNOSE.md` grün oder je Abweichung mit Zahl begründet.
- In der Rückmeldung die vollständige Ausgabe (WR, Klasse, Ursachen, Maßnahmen) des Referenzfalls als Tabelle – daran prüft Claude Desktop, ob PV-Monteur die Fehler selbstständig findet.
