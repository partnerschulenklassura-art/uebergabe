Ich warte auf die Ereignisse des Abrufs.

Energie fertig (555 Objekte). Weiter warten auf Umwelt, Nachfolge, KI-Assistenz.

Overpass ist ausgelastet, das Skript versucht es automatisch erneut. Weiter warten.

Umwelt ist durch (728 Objekte, 33 neue Betriebe). Jetzt kommen Nachfolge und KI-Assistenz.

Nachfolge fertig (350 Objekte, alle schon über Energie/Umwelt erfasst). Es fehlt noch KI-Assistenz.

Die erste Abfrage für den Umkreis (Energie, 6 Kreise) läuft noch. Ich warte auf das Ergebnis.

Energie im Umkreis ist fertig (2.270 Objekte). Weiter mit Umwelt, Nachfolge und KI-Assistenz.

Umwelt im Umkreis ist fertig (2.892 Objekte, 135 neue Betriebe). Noch Nachfolge und KI-Assistenz.

Der Monitor für Zwickau ist abgelaufen, wird aber nicht mehr gebraucht, weil der Abruf schon fertig ist. Der Monitor für den Umkreis läuft weiter.

Nachfolge ist fertig. Jetzt läuft die letzte Abfrage für den Umkreis (KI-Assistenz).

---
status: erledigt
vorschau_url:
commits: 37100a9, e0f695c, 0ed3441, 7904ee4, 289d21b, ad3b667
---
## Umgesetzt

**Ausgangslage:** Der abgebrochene Lauf hatte eine umgebaute Overpass-Abfrage hinterlassen, die nicht committet war. Die Tests liefen damit grün, deshalb ist sie jetzt als 37100a9 committet. Die alte Abfrage hatte Namensmuster direkt in Overpass. Sie wurde dadurch so langsam, dass sie nach 355 s abbrach. Ins Verzeichnis gespeichert worden war beim abgebrochenen Lauf nichts.

**Neu:**
- `npm run betriebe` holt die Daten jetzt in zwei Durchgängen: erst den Landkreis Zwickau, dann die 6 Kreise im Umkreis. Je Durchgang gibt es eine Abfrage pro Feld, also vier. Nach jedem Durchgang wird gespeichert, ein Abbruch verliert also nichts.
- Einzeln aufrufbar mit `-- --kern` bzw. `-- --umkreis`; die übrigen Kreise bleiben dabei erhalten.
- Wartezeiten und Wiederholungen bei Überlast sind kürzer und über Umgebungsvariablen einstellbar.
- Kreise, die noch nicht abgerufen sind, stehen im Wochenbericht (HTML und PDF) als „noch nicht abgerufen“ statt „0“. `/api/betriebe` liefert zusätzlich `abgerufeneKreise`.
- Zwei neue Tests, insgesamt 46, alle grün. Die README beschreibt den neuen Ablauf.

**Echter Abruf am 03.12.2026, OSM-Stand 23:22 UTC:** Overpass meldete einmal kurz Überlast (502), der automatische zweite Versuch klappte.

| Kreis | energie | umwelt | nachfolge | ki-assistenz | gesamt |
|---|---|---|---|---|---|
| Landkreis Zwickau | 110 | 54 | 345 | 336 | 720 |
| Chemnitz, Stadt | 22 | 27 | 100 | 243 | 371 |
| Erzgebirgskreis | 110 | 47 | 420 | 232 | 703 |
| Vogtlandkreis | 61 | 47 | 230 | 148 | 412 |
| Gera, Stadt | 16 | 18 | 65 | 127 | 205 |
| Greiz | 35 | 22 | 110 | 137 | 260 |
| Altenburger Land | 119 | 45 | 297 | 302 | 625 |
| **Summe** | **473** | **260** | **1567** | **1525** | **3296** |

Ein Betrieb kann in mehreren Feldern zählen, zum Beispiel ein Elektriker in energie und nachfolge. Deshalb ist die Spalte „gesamt“ kleiner als die Summe der Felder.

**Prüfung der Daten:**
- Keine E-Mail-Adressen und keine Personenfelder (`operator`, `owner`, Kontaktpersonen) in `data/betriebe.json`.
- Website und Telefon nur, wenn sie in OSM eingetragen sind. Keine Website wurde abgerufen.
- Die OSM-Quellenangabe steht in JSON, CSV und Bericht.
- Die Filter nach Feld und Kreis sowie die CSV-Ausgabe habe ich lokal getestet.
- Kein Dienst gestartet, kein Cron eingerichtet.

**Tag-Liste je Feld mit Begründung** (vollständig mit Häufigkeiten in der README):
- **energie:** Elektriker, Heizung/Lüftung/Klima, Installateure, Dachdecker, Photovoltaik, Dämmung, Schornsteinfeger, Ofenbauer, dazu passende Läden und Energieversorger.
  - Viele Elektro- und SHK-Firmen stehen in OSM nur als allgemeines Firmenbüro (`office=company`). Sie werden deshalb zusätzlich über eindeutige Begriffe im Namen erkannt, zum Beispiel Solar, Heizung, Sanitär, Elektroinstallation.
  - Heizungsbauer (`craft=heating_engineer`) und Energieläden (`shop=energy`) kommen in der Region nicht vor.
- **umwelt:** Gärtner und Baumpfleger, Reinigung, Elektronikreparatur, Wertstoffhöfe, Schrott- und Recyclingflächen, Wasserversorger, Baumschulen, Fahrradläden mit Werkstatt, Reparaturbetriebe.
  - Entsorger kommen in OSM fast nur als Fläche oder allgemeines Firmenbüro vor. Sie werden deshalb über Begriffe im Namen erkannt, etwa Entsorgung, Recycling, Container, Schrott.
- **nachfolge:** alle Handwerksbetriebe mit Namen als Grundmenge. Ausgenommen sind Imkereien, weil sie meist Hobby oder Landwirtschaft sind. Die Kennzeichnung „Nachfolge gesucht“ kommt später.
- **ki-assistenz:** Bürobetriebe mit viel Verwaltung: Firmenbüros, Versicherungen, Steuerberater, Buchhaltung, Logistik, Kanzleien, Notare, Hausverwaltungen, Finanzberater, Umzugs- und Baufirmen.
  - Bewusst nicht dabei: Behörden, Vereine, Kirchen und Parteien (keine Betriebe) sowie IT- und Werbeagenturen (sie sind Anbieter, nicht Zielgruppe).

**Nicht fertig:** Aus dem Auftrag ist nichts offen. Die Grobabfragen holen zwar mehr Kandidaten als nötig; aussortiert wird danach lokal nach den Regeln oben.

## Offen für Andre
- Es gibt keine Vorschau-URL. Der Lese-Dienst (`npm start`, Port 3160) läuft nicht dauerhaft. Ob er als Dienst mit Nginx-Freigabe laufen soll, entscheidest du.
- Die Daten aus `/api/betriebe` hängen davon ab, dass `npm run betriebe` etwa monatlich von Hand läuft. Der Lauf dauert rund 10 Minuten. Ein Cron ist bewusst nicht eingerichtet.
- Die Entscheidung über eine Betriebe-Verwaltung (Kontakte, Verlauf) liegt bei dir; die CSV ist für einen Import vorbereitet.

## Fragen an Claude Desktop
- Im Feld energie hat Altenburger Land 119 Einträge, die Stadt Chemnitz nur 22. Vermutlich ist das Handwerk in OSM in Altenburger Land einfach dichter eingetragen. Sollen die Zahlen im Bericht einen Hinweis auf die unterschiedliche Erfassungsdichte bekommen, oder reicht der vorhandene Satz „OSM ist nicht vollständig“?
- Das Feld ki-assistenz enthält alle allgemeinen Firmenbüros (1.525 Einträge). Soll es für die Auswahl enger gefasst werden, etwa nur Steuerberater, Buchhaltung, Versicherungen und Hausverwaltungen?

Der Monitor für den Umkreis ist abgelaufen. Der Abruf war da schon fertig, es ist also nichts mehr zu tun. Die Rückmeldung oben bleibt unverändert und gilt so.
