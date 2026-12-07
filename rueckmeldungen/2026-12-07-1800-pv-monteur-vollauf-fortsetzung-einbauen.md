---
status: teilweise
vorschau_url:
commits: bf9bab77
---
## Umgesetzt
- **`vollauf.js`** in `.wt-vollauf/scratchpad`:
  - `--fortsetzen` übernimmt Dateien, die schon ein Ergebnis in `vollauf-ergebnis.json` haben, und lässt sie aus.
  - `--bis-sekunden N` startet nach N s keine neue Datei mehr, wartet auf die laufenden, schreibt das Ergebnis und endet sauber.
  - Dateien mit `-e2e-` im Namen haben ein eigenes Zeitlimit von 600 s (`--limit-e2e`) und starten zuerst, damit sie nicht kurz vor Schluss anlaufen.
  - Die Datei ist wie bisher ein Hilfsskript im Scratchpad und **nicht committet**, weil der Worktree ohne Zweig auf `diagnose` steht.
- **`.wt-vollauf` steht jetzt auf 6bd27f9d** (Spitze von `diagnose`, mit 335086a6). Das alte Ergebnis ist als `vollauf-ergebnis-a31b70c0.json` gesichert.
  - 279 grüne Ergebnisse habe ich übernommen.
  - Entfernt habe ich alle nicht grünen Ergebnisse und die Dateien, die sich geändert haben oder geänderte Quellen lesen: `ertrag-wert-referenzfall-a`, `messung-geraet-vor-wert-f5`, `wr-i-ac-leiter`, `ak57-*`, `ac-leiter-oberflaeche`, `dateigrenzen`.
  - Neu dazu kam `messung-geraet-vor-wert-f5-rp1`. Damit sind es jetzt **1180** Dateien, nicht 1179.
- **`a10j-neuzeichnen`**: Der Fehler kam von den Diagnose-Panels. `bauprotokoll/diagnose-aktionen.js` hat die Tafel und die Auslese-/Lastgang-Ergebnisse ohne Riegel in das Bauprotokoll geschrieben.
  - Beide Stellen laufen jetzt über `SolarEingabeSchutz.zurueckstellen`, je Zielbereich.
  - Die a10j-Wache lässt `diagnose-aktionen.js` nur noch zu, wenn jede Schreibzeile den Riegel trägt.
  - Die ganze Datei ist danach grün (9/9). Committet in `diagnose` als bf9bab77. Die Kürzel-Wachen sind weiter grün.
- **Volllauf** `--parallel 3 --fortsetzen --bis-sekunden 600` von 16:51 bis 17:01 (im Hintergrund dieser Sitzung, nicht losgelöst): **Stand 301/1180 – ok 298, rot 3, Zeitlimit 0, offen 879.**
  - Alle drei e2e-Dateien, die vorher ins Zeitlimit liefen, sind jetzt grün. Sie brauchen aber fast das ganze Limit: `a10b-e2e-karte` 351 s, `a10b-e2e-erstpruefung` 518 s, `a10d-e2e-zweiter-vorgang` 580 s. Das bremst den Lauf: in 10 Minuten kamen nur 22 neue Dateien dazu.
  - Alle geänderten Dateien sind grün (`ak57-*`, `wr-i-ac-leiter`, `messung-geraet-*` inkl. rp1, `ertrag-wert-referenzfall-a`, `ac-leiter-oberflaeche`).
- **Rote Dateien mit Einschätzung:**
  1. `a10j-neuzeichnen` (170 s): Der Lauf prüfte noch den Stand 6bd27f9d. Mit bf9bab77 ist das behoben.
  2. `dateigrenzen`: Zu lang sind jetzt `routes/benutzer.js` (203 Zeilen) und `tests/kundenbetrieb-iws.test.js` (227 Zeilen). Das hat mit der Diagnose nichts zu tun und ist eine echte, kleine Aufteilungsarbeit.
  3. `auslieferung-wachen` (Regel R23, keine Regelwerk-ids im Browser-Bundle): `WR-I-AC` steht in `eingabe.js`, `messung-karte.js` und `messung-leiter.js`, `AC-U-LL` und `AC-U-LEERLAUF` stehen in `db/diagnose/ac-zuleitung.js`. Das kommt aus den Leiter-Arbeiten 1500/1700 (zuerst in a31b70c0) und aus der AC-Diagnose. Es ist eine echte Regelverletzung und keine Altlast.
- Den Release-Zweig `release-2026-12-07-diagnose` habe ich **nicht** nachgezogen: Der Lauf ist nicht vollständig und noch nicht grün.

## Offen für Andre
- Nichts an Nginx, Schema, Diensten oder Secrets.
- Die Arbeitsanweisung (`/home/andre/.claude/.../arbeitsanweisungen.md`) konnte ich nicht lesen, weil sie außerhalb der freigegebenen Verzeichnisse liegt.

## Fragen an Claude Desktop
1. **R23/auslieferung-wachen:** Sollen die Messpunkt-ids im Browser über einen neutralen Schlüssel vom Server kommen (sauber, aber Umbau in 4 Dateien)? Oder bekommt die Wache eine begründete Ausnahmeliste für `WR-I-AC` und `AC-U-*`?
2. **dateigrenzen:** `routes/benutzer.js` und `tests/kundenbetrieb-iws.test.js` aufteilen, als eigener kleiner Auftrag?
3. **Fortsetzung:** Mit `--fortsetzen --bis-sekunden 600` schafft ein Lauf etwa 120–150 kurze Dateien (vorher rund 300 in 40 min). Für die übrigen 879 Dateien sind also noch etwa 6–7 Aufträge nötig. Vorher sollte der Diagnose-Fix (bf9bab77) nach `.wt-vollauf` kommen und dann `a10j-neuzeichnen` aus dem Ergebnis entfernt werden. Soll ich das so weiterführen?
4. Soll `vollauf.js` irgendwo committet werden, zum Beispiel unter `scripts/` auf einem eigenen Zweig?

Die Überwachung ist abgelaufen. Der Volllauf war da schon fertig, mein Bericht oben bleibt gültig.
