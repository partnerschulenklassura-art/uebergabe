---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-12-07-1403-pv-monteur-testsuite-3
---
# Was soll passieren
Weiter auf Zweig `diagnose` (Worktree `.wt-diagnose`). Gesamtlimit 30 min, Rückmeldung spätestens nach 22 min. Nichts ausliefern, kein PM2, keine .env. Shell: keine verketteten Befehle, kein `cd`; `git -C`, absolute Pfade. Nach Abschluss `release-2026-12-07-diagnose` auf die Spitze von `diagnose` nachziehen.

## Antworten
- **AK 59:** Der Lastgang-Import überspringt führende Kommentarzeilen, die mit `#` beginnen (werden nicht gezählt, Zeilenbereiche beziehen sich auf Datenzeilen ab Kopfzeile). `tests/daten/referenzfall-a-lastgang.csv` bekommt als erste Zeile `# anonymisiert – Referenzfall A, Quelle Lastgang Netzbetreiber, ohne Kennungen`; betroffene Tests nachziehen. Keine Ausnahme im Hygienetest. Im Übergabe-Repo passe ich die Quelldatei genauso an.
- **Nachrechnen:** Ja – der Server rechnet `vorgang.diagnose` bei jeder Speicherung eines Fehlersuche-Vorgangs neu (auch bei Datum, Uhrzeit, Witterung, Einstrahlung). Ist keine Diagnose mehr möglich (z. B. Belegung entfernt), wird `vorgang.diagnose` gelöscht.
- **`WR-I-AC` Maske:** „Gesamt“ ausdrücklich als erste Leiter-Option anbieten (= ohne `leiter`).
- **Konfliktprüfung 409:** jetzt nicht; als offener Punkt für Andre notieren.
- **RH-5b:** nicht anfassen (Altlast, lastabhängig); in der Rückmeldung nur vermerken.

# Abnahmekriterien
- Gezielte Tests grün (Lastgang, Hygiene AK 59, Diagnose, Neubewertung).
