---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-12-07-2102-pv-monteur-release-gesamt
---
# Was soll passieren
Zweig `altlasten-2026-12` (Worktree `.wt-altlasten`, Stand nach `a12b3428`). Gesamtlimit 30 min, Rückmeldung spätestens nach 27 min. Nichts ausliefern, kein PM2, keine .env. Shell: keine Verkettung, kein `cd`. Vorgabe Andre: alles funktionstüchtig.

Diese Dateien **einzeln und nacheinander, nie gleichzeitig**, je `timeout 320`, Dauer messen: `skala-sichtbar-rechner-chromium`, `skala-sichtbar-chromium`, `w6-3-c5-spur`, `dateigrenzen`, `gate-delta-nr196-server`, die Diagnose-Referenzfälle (`diagnose-referenzfall-a`, `-teil2`, `ac-zuleitung-referenzfall-a`, `ertrag-wert-referenzfall-a`, `lastgang-referenzfall-a`), `vorzustand-inventar`, `weg-zu-ende`, `saetze-klient`, `schritt-assistent`.
Ist eine rot oder ≥ 300 s: Ursache beheben (Fehler) bzw. weiter teilen/beschleunigen ohne Prüfinhalt zu verlieren, dann diese Datei erneut einzeln laufen lassen, committen.
Falls aus 2200/2201 Dateien ohne Ergebnis oder rot blieben: diese zuerst. **Wenn danach alle Dateien aus 2200, 2201 und 2202 einzeln grün und < 300 s belegt sind:** Fast-Forward `git -C /root/pv-monteur fetch . altlasten-2026-12:release-2026-12-07-diagnose` ausführen (nur Zweig verschieben, kein Ausrollen) und in der Rückmeldung den Ausroll-Befehl und die Freigabeliste nennen. Sonst nicht verschieben und den Rest benennen.

# Abnahmekriterien
- Tabelle Datei / Ergebnis / Dauer (einzeln gemessen), Commits.
