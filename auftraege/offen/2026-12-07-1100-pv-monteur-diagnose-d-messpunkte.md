---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-12-07-1002-pv-monteur-diagnose-c-urteil
---
# Was soll passieren
Weiter auf Zweig `diagnose` (Worktree `.wt-diagnose`). Gesamtlimit 30 min, Rückmeldung spätestens nach 22 min, nach jedem grünen Teil committen. Gezielte Tests mit `timeout 300`, keine Gesamtsuite. Nichts ausliefern, kein PM2, keine .env. Fehlt ein Vorgänger-Teil, zuerst den fertigstellen und melden.

## Antworten auf deine Fragen (A, B, C)
- wr_instanz_id ohne Position: nur Hinweis, keine Ablehnung (so lassen).
- Summen-Schwelle 0,5 % nach `regelwerk/maschinenfelder.js`.
- DG-14: beide Werte ausgeben; Leistungsanteil = `soll_in_betrieb`, Fehlbetrag-Summe = `soll_gesamt`.
- 7.2: Erwartung ist auf 49,5 % korrigiert, Referenz nicht runden.
- U-STRANG-SCHWACH-Text bestätigt. H-OHNE-URSACHE und H-RISO-NIEDRIGSTER in die geschlossene Liste aufnehmen. H-OHNE-URSACHE ergänzen: Ist an der Anlage eine Verschattungsangabe für diesen WR/Eingang erfasst, Text „evtl. Verschattung (Angabe Monteur)“.
- Reihenfolge nach Fehlbetrag ist richtig (4.1: M-MODUL vor M-KREUZ).
- Katalog für den Browser: nach dem Muster `modulanzahl` unter `public/js/db/diagnose/katalog.js`, `lib/regelwerk/diagnose-ursachen.js` lädt ihn.

## Dieser Auftrag: D4b
- D4 vom WIP-Zweig `diagnose-d4-wip` übernehmen und die 25 roten Tests sauber nachziehen (Zählwerte, Golden-Tabellen, Verfahrensliste, Sprachlücken, F-3, Masken-Route, S37) – jede Änderung im Test begründen.
- Die fünf Display-Messpunkte sind **nur bei offenem `PVM_DIAGNOSE`** wählbar und sichtbar; bei geschlossenem Schalter bleiben Maske, Zählwerte und Protokoll exakt wie heute (Test dafür).
- Danach die Katalog-Verschiebung und die Antworten oben umsetzen.

# Abnahmekriterien
- D4 auf `diagnose`, alle gezielten Tests grün, Referenzfall-Test weiter grün.
