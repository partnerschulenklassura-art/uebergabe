---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-12-07-1501-pv-monteur-vollauf-starten
---
# Was soll passieren
Weiter auf Zweig `diagnose` (Worktree `.wt-diagnose`). Gesamtlimit 30 min, Rückmeldung spätestens nach 22 min. Nichts ausliefern, kein PM2, keine .env. Shell: keine verketteten Befehle, kein `cd`. Den laufenden Volllauf (PID 3947087) **nicht** beenden und den Worktree-Stand währenddessen nicht ändern: Fixes zuerst in einem zweiten Worktree `.wt-diagnose-fix` (Zweig `diagnose`) bauen und erst nach Ende des Volllaufs nach `diagnose` bringen; ist der Volllauf schon fertig, direkt in `.wt-diagnose`.

1. **Stand Volllauf:** `scratchpad/vollauf-ergebnis.json` bzw. `vollauf-fertig.txt` auswerten: Zähler, alle roten/Zeitlimit-Dateien mit Einschätzung (durch `diagnose` oder Altlast – Altlast belegen durch Lauf derselben Datei auf `release-2026-11-27-iws`, falls Zeit).
2. **Durch `diagnose` rot – beheben:**
   - `ak57-kuerzel-begriffe` BK-2: die 17 Diagnose-/Belegungsdateien einordnen.
   - `ak57-kuerzel-wache`: Kürzel in `lib/regelwerk/eeg-verguetung.js` auflösen.
   - `dateigrenzen`: `tests/messung-geraet-vor-wert-f5.test.js` (204, durch 37f8544e) aufteilen. `routes/benutzer.js` und `tests/kundenbetrieb-iws.test.js` bleiben Altlast.
   - weitere rote Dateien aus dem Volllauf, die eindeutig von `diagnose` kommen.
3. `WR-I-AC`: Knopf „Gesamt“ in der Leiterzeile ergänzen.
4. Release-Zweig auf die Spitze nachziehen (nur wenn der Volllauf beendet ist).

# Abnahmekriterien
- Tabelle: Dateien gesamt / ok / rot / Zeitlimit; jede nicht grüne Datei mit Einschätzung und Status (behoben / Altlast / offen).
- Ist der Volllauf noch nicht fertig: Fortschritt (n/1179) und bisherige roten Dateien.
