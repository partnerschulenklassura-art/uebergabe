---
projekt: arbeitsmarkt-radar
ziel: vorschau
bezug: 2026-12-03-2236-arbeitsmarkt-radar-aufbauen
---
# Was soll passieren

Das Arbeitsmarkt-Radar bekommt ein **Betriebsverzeichnis**: Welche Betriebe gibt es im Landkreis Zwickau und im Umkreis von 50 km in den vier Feldern? Daraus wählen wir später die Partnerbetriebe für die Konzepte mit der Arbeitsagentur aus. Die Verwaltung der Betriebe (Kontakte, Verlauf) soll danach in Company Brain laufen. Deshalb hier nur **Verzeichnis und Export**, keine Kontaktverwaltung.

## Quellen
1. **OpenStreetMap über Overpass** (ODbL, Quellenangabe „© OpenStreetMap-Mitwirkende“ in Bericht und Export). Passende Tags je Feld, zum Beispiel:
   - `energie`: `craft=electrician|hvac|plumber|roofer|photovoltaic|heating_engineer`, `shop=energy` u. ä.
   - `umwelt`: `craft=gardener`, Entsorger und Wertstoffhöfe (`amenity=recycling` mit `recycling_type=centre`, `landuse`/`industrial=waste…`, `office=company` mit passendem Namen), Reparaturbetriebe (`craft=electronics_repair`, `shop=bicycle` mit Werkstatt, `repair=*`), Reinigung (`craft=cleaning`)
   - `nachfolge`: alle Handwerksbetriebe (`craft=*`) als Grundmenge, Kennzeichnung erst später
   - `ki-assistenz`: Bürobetriebe mit Verwaltung (`office=accountant|tax_advisor|company|insurance|logistics`) als Zielbetriebe für Konzept C
   Prüfe die tatsächlich verwendeten Tags in der Region per Overpass und passe die Liste an; Ergebnis der Prüfung in die Rückmeldung.
2. Abruf höflich: eine gebündelte Abfrage pro Feld, Pausen, Nutzungsrichtlinie des Overpass-Servers beachten.

## Speichern und Ausgeben
- Je Betrieb: OSM-ID, Name, Feld(er), Branche/Tag, Adresse, Ort, PLZ, Kreis, Koordinaten, Website und Telefon **nur wenn in OSM eingetragen**. Keine Inhaber- oder Personennamen, keine E-Mail-Adressen sammeln, nichts von Websites abrufen.
- Schnittstellen `GET /api/betriebe?feld=…&kreis=…` (JSON) und `GET /api/betriebe.csv` für den Import in Company Brain.
- Im Wochenbericht ein Abschnitt „Betriebe in der Region“: Anzahl je Feld und Kreis, Karte nicht nötig.
- `npm run betriebe` aktualisiert das Verzeichnis (monatlich reicht), einmal echt ausführen.
- Tests für die Feldzuordnung der Tags.

## Hinweis für später (nicht umsetzen)
Werbliche E-Mails an Betriebe ohne vorherige Einwilligung sind nach § 7 UWG unzulässig. Die Ansprache läuft deshalb per Brief, über den Arbeitgeber-Service, Kammern und Innungen. Das Verzeichnis dient zur Auswahl, nicht zum Massenversand.

# Abnahmekriterien
- Erstes Verzeichnis liegt vor; Anzahl Betriebe je Feld und Kreis in der Rückmeldung.
- Tag-Liste je Feld mit Begründung.
- Kein dauerhafter Dienst, kein Cron, keine Personendaten, Quellenangabe OSM drin.
