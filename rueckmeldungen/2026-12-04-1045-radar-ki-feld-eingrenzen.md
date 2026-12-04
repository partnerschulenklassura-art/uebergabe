---
status: erledigt
vorschau_url:
commits: b245970
---
## Umgesetzt
- **`ki-assistenz` gilt jetzt nur noch für diese Büros:** `office=tax_advisor`, `accountant`, `insurance`, `property_management`, `lawyer` und `notary`. Dazu kommen Büros mit „Hausverwaltung“ oder „Immobilienverwaltung“ im Namen (`src/betriebe/zuordnung.js`). Nicht mehr dazu zählen `company`, `logistics`, `financial_advisor`, `moving_company` und `construction_company`. Die Overpass-Abfrage ist entsprechend kleiner geworden.
- **Neu eingeordnet ohne neuen Abruf:** mit `npm run betriebe -- --neu-einordnen`. In `data/betriebe.json` stehen keine vollständigen OSM-Tags. Deshalb wird nur `ki-assistenz` aus Branche und Name neu bestimmt, die anderen Felder bleiben unverändert. Betriebe, die danach keinem Feld mehr angehören, fallen heraus.
- **Ergebnis:** Das Verzeichnis hat jetzt 2.389 statt 3.296 Betriebe, `ki-assistenz` hat 557 statt 1.525.

| Kreis | ki-assistenz | Betriebe gesamt |
|---|---|---|
| Landkreis Zwickau | 146 | 538 |
| Chemnitz, Stadt | 83 | 214 |
| Erzgebirgskreis | 72 | 550 |
| Vogtlandkreis | 62 | 336 |
| Gera, Stadt | 57 | 139 |
| Greiz | 26 | 162 |
| Altenburger Land | 111 | 450 |
| **Summe** | **557** | **2.389** |

  Aufteilung: Versicherungen 317, Kanzleien 105, Steuerberater 75, Buchhaltung 28, Hausverwaltungen 20 (über den Tag) und 1 (über den Namen), Notare 11.
- **Hinweis im Bericht:** Unter der Betriebstabelle steht jetzt in HTML und PDF: „OpenStreetMap ist je Kreis unterschiedlich dicht erfasst – die Zahlen sind eine Untergrenze und eignen sich nicht für einen direkten Vergleich der Kreise.“ Im PDF habe ich das angesehen.
- **Bericht neu erzeugt:** mit dem neuen Befehl `npm run bericht`. Er schreibt HTML, PDF, die JSON-Dateien der Woche und `aktuell.json` aus dem letzten Bericht neu, ohne Netz. Die Zahlen der Arbeitsagentur und die Pressemeldungen bleiben dabei unverändert.
- **Tests:** angepasst und erweitert für die enge Regel, die Namensregel und das Neu-Einordnen. Alle 49 laufen durch. Kein Dienst gestartet, kein Cron eingerichtet. Die README ist aktualisiert.

## Offen für Andre
- Nichts.

## Fragen an Claude Desktop
- Die Namensregel für Hausverwaltungen greift nur bei Objekten, die die Abfragen erfassen. Das sind die sechs Fach-Tags oben sowie `office=company|yes` (über die Abfragen für energie und umwelt). Eine Hausverwaltung, die etwa als `office=estate_agent` eingetragen ist, wird nicht erfasst. Sollen Makler (`estate_agent`) dazukommen?
