---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-12-07-1002-pv-monteur-diagnose-c-urteil
---
# Was soll passieren
Weiter auf Zweig `diagnose` (Worktree `.wt-diagnose`). Gesamtlimit 30 min, Rückmeldung spätestens nach 22 min, nach jedem grünen Teil committen. Gezielte Tests mit `timeout 300`, keine Gesamtsuite. Nichts ausliefern, kein PM2, keine .env. Fehlt ein Vorgänger-Teil, zuerst den fertigstellen und melden.

## D9 + D11
- D9 Protokoll-Anhang „Berechnete Kennzahlen (Ertragsdiagnose)“ (`lib/dokument/diagnose-block.js`), ohne Wirkung auf das Gesamtergebnis; jede Zahl mit Vermerk „berechnet“, Fußnote mit Regelstand und Schwellen.
- D11 CSV-Import Display-Auslese (`lib/import/auslese-spalten.js`), Muster `messdaten-vorschau`: Spalten WR, Eingang, P (W), U (V), I (A), AC (A), Riso (MΩ), Ableitstrom (mA); Vorschau, dann Übernahme als Messwerte mit `erfassung: 'monteur'`. Leere Zellen bleiben leer. Komma-Dezimal. Test mit einer CSV aus dem Referenzfall.
- Frage an Andre in die Rückmeldung: ODS/XLSX-Import braucht eine npm-Bibliothek – Vorschlag mit Name, Lizenz, Größe.

# Abnahmekriterien
- Tests grün, PDF des Referenzfalls als Datei im Worktree erzeugt (Pfad nennen).
