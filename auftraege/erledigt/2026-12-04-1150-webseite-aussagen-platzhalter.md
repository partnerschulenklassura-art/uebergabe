---
projekt: arbeitsmarkt-radar
ziel: vorschau
bezug: 2026-12-04-1100-webseite-umstieg
---
# Was soll passieren

Antworten auf die Fragen aus `2026-12-04-1100-webseite-umstieg` (maximal 10 Minuten):

1. **Nicht bestätigte Zusagen als Platzhalter:** „Die Daten liegen auf Servern in Deutschland“ → „Die Daten liegen auf Servern in [SERVERSTANDORT].“ und „innerhalb von zwei Werktagen“ → „innerhalb von [RÜCKMELDEZEIT]“, überall wo sie vorkommen (Startseite, Betriebe, Nachfolge, Datenschutz). Den nächsten Schritt in der Verwaltung (2 Werktage) intern so lassen.
2. **Checkboxen statt Umschaltknöpfen:** in Ordnung, so lassen.
3. **Feldnamen:** so lassen.
4. Beide Punkte in die Platzhalterliste der README aufnehmen. Tests, committen.

# Abnahmekriterien
- `grep` findet „Deutschland“ nur noch in passenden Zusammenhängen (z. B. Anschrift Aufsichtsbehörde), nicht als Serverzusage; Tests grün.
