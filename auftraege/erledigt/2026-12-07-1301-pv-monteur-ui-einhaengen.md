---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-12-07-1204-pv-monteur-lastgang-speicher
---
# Was soll passieren
Weiter auf Zweig `diagnose` (Worktree `.wt-diagnose`). Gesamtlimit 30 min, Rückmeldung spätestens nach 22 min, nach jedem grünen Teil committen. Gezielte Tests mit `timeout 300`. Nichts ausliefern, kein PM2, keine .env. Shell: keine verketteten Befehle, kein `cd`; `git -C`, absolute Pfade, `node --test <datei>`.

Tafel ins Bauprotokoll, Belegungsmaske in die Anlagenakte, Eingabefelder (WR-Status, Lastgang-Angaben, AC-Zuleitung-Messreihe, Verschattung) in den Vorgang einhängen – alles nur bei offenem `PVM_DIAGNOSE`. Lastgang-Import (Vorschau/Übernahme, CSV) und Auslese-CSV-Import als Knopf in der Oberfläche. Lokale Testinstanz auf eigenem Port mit Attrappen-Datenpfad und Referenzfall A starten (ohne PM2/Nginx), HTML-Abzug bzw. Screenshot der Tafel unter `ausgabe/`.

# Abnahmekriterien
- Tests grün; Pfade der Abzüge; Klickweg in der Rückmeldung beschrieben (Monteur: Auslese erfassen → Tafel; Leitung: Lastgang importieren).
