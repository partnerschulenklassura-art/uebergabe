---
projekt: arbeitsmarkt-radar
ziel: vorschau
bezug: 2026-12-04-0015-radar-betriebsverzeichnis-fortsetzen
---
# Was soll passieren

Kleine Anpassung, maximal 15 Minuten, ohne neuen Overpass-Abruf (vorhandene `data/betriebe.json` neu einordnen):

1. Feld **`ki-assistenz` eng fassen:** nur noch Steuerberater (`office=tax_advisor`), Buchhaltung (`office=accountant`), Versicherungen (`office=insurance`), Hausverwaltungen (`office=property_management` bzw. Namensbegriffe „Hausverwaltung“, „Immobilienverwaltung“), Kanzleien und Notare (`office=lawyer|notary`). Allgemeine Firmenbüros (`office=company`) fallen raus, außer sie sind über eine andere Regel einem Feld zugeordnet.
2. **Hinweis zur Erfassungsdichte** im Bericht: Ein Satz unter der Tabelle, dass OSM je Kreis unterschiedlich dicht erfasst ist und die Zahlen eine Untergrenze sind.
3. Tests anpassen, Bericht (HTML/PDF) und `aktuell.json` neu erzeugen, committen.

# Abnahmekriterien
- Neue Zahlen `ki-assistenz` je Kreis in der Rückmeldung.
- Tests grün, kein Dienst, kein Cron.
