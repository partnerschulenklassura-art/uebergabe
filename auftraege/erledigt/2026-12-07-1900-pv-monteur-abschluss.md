---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-12-07-1817-pv-monteur-vollauf-abschnitt-7
---
# Was soll passieren
Abschluss vor dem Ausrollen. Gesamtlimit 30 min, Rückmeldung spätestens nach 25 min. Nichts ausliefern, kein PM2, keine .env. Shell: keine Verkettung, kein `cd`.

1. **SK-8:** Katalogtexte bekommen eine Kurzfassung ≤ 140 Zeichen für Tafel/Hinweise (`kurz`), der volle Wortlaut aus den Fachregeln bleibt als `text` erhalten und wird im PDF-Anhang und aufgeklappt in der Tafel gezeigt. Die Ratsche bleibt bei 40. Vorschläge:
   - M-KREUZ: „Display, Begrenzung und Fehlerspeicher prüfen, mit gleichem WR vergleichen, dann Kreuztausch der Strangstecker.“
   - M-AC-ADER: „WR des UV abschalten, Zuleitung freischalten, Klemmen auf Lx sichten, Durchgang und Isolation je Ader messen.“
   - DG-9-Herkunft: kürzen auf das Wesentliche (≤ 140).
   In `.wt-diagnose` committen, `release-2026-12-07-diagnose` nachziehen.
2. **Zeitlimit-Belege:** `skala-sichtbar-chromium`, `stil-schnappschuss-chromium`, `w5-12-fenster-chromium`, `w6-3-c12-w234`, `w6-3-c5-spur` einzeln, nacheinander, je Limit 600 s auf `release-2026-11-27-iws` (Worktree `.wt-release-probe`) laufen lassen, so viele wie in die Zeit passen. Ergebnis: Altlast belegt / nicht belegt.
3. Altlasten `dateigrenzen` und `gate-delta-nr196-server` **nicht** in diesem Release beheben (eigener späterer Auftrag).

# Abnahmekriterien
- SK-8 grün, gezielte Diagnose-Tests grün, Release-Zweig nachgezogen, Belege für die Zeitlimit-Dateien.
