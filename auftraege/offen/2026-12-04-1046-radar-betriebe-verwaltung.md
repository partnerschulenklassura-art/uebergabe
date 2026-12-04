---
projekt: arbeitsmarkt-radar
ziel: vorschau
bezug: 2026-12-03-2335-company-brain-bestandsaufnahme
---
# Was soll passieren

Andre hat entschieden: Die **Betriebe-Verwaltung** entsteht im Arbeitsmarkt-Radar (nicht in Company Brain). Sie dient dazu, Partnerbetriebe für die Konzepte mit der Arbeitsagentur auszuwählen, anzusprechen und zu betreuen. Klein und robust bauen, Speicherung weiter als JSON-Dateien im Projekt. In Etappen arbeiten und nach jedem lauffähigen Stand committen (Zeitlimit 30 Minuten pro Auftrag; was nicht fertig wird, klar benennen).

## Datenmodell
- **Betrieb:** Verweis auf den Eintrag im Verzeichnis (OSM-ID) oder manuell angelegt; Name, Adresse, Kreis, Feld(er), Website, Telefon; **Status** (`neu`, `ausgewählt`, `angeschrieben`, `gespräch`, `partner`, `kein-interesse`); Bedarf (freier Text + Anzahl gesuchter Personen je Feld); Notizen; Kennzeichen „Nachfolge gesucht“ (ja/nein/unbekannt).
- **Ansprechpartner:** Name, Rolle, Telefon, E-Mail – nur von Hand eingetragen (z. B. nach Gespräch oder vom Betrieb selbst angegeben), nie automatisch gesammelt.
- **Kontaktverlauf:** Datum, Art (Brief, Telefon, Besuch, über Arbeitgeber-Service, über Kammer), Ergebnis, nächster Schritt mit Datum.
- **Datenschutz:** Feld „Löschen nach“ je Ansprechpartner (Standard: 24 Monate nach letztem Kontakt) und ein Skript `npm run aufraeumen`, das fällige Personendaten entfernt. Kurze Datei `docs/datenschutz-betriebe.md` mit Zweck, Rechtsgrundlage (berechtigtes Interesse, B2B) und Löschregel als Entwurf für Andre.

## Bedienung
- Einfache Weboberfläche (Vanilla JS, Deutsch, gleiche Optik wie der Wochenbericht): Liste mit Filter nach Feld, Kreis, Status; Detailansicht; Betrieb aus dem Verzeichnis „auswählen“; Kontakt eintragen; Liste „nächste Schritte fällig“.
- Schnittstellen: `GET/POST/PATCH /api/verwaltung/betriebe`, `POST /api/verwaltung/betriebe/:id/kontakte`, CSV-Export.
- **Serienbrief-Export:** Für alle Betriebe mit Status `ausgewählt` eine CSV mit Name und Anschrift für den Postversand (Absender und Brieftext macht Claude Desktop separat). Kein E-Mail-Versand einbauen (§ 7 UWG).
- Schreibende Schnittstellen nur mit einfachem Zugangsschutz (Token aus `.env`, Schlüsselname `VERWALTUNG_TOKEN`, Beispiel in `.env.beispiel`), dazu weiterhin nur 127.0.0.1.

## Tests
Unit-Tests für Statuswechsel, Kontakt anlegen, Löschregel, Serienbrief-Export.

# Abnahmekriterien
- Lauffähig lokal getestet (`npm start` im Test kurz gestartet und wieder beendet), Tests grün.
- Kurzanleitung in der README.
- Kein dauerhafter Dienst, kein Cron, keine Nginx-Änderung, keine Geheimnisse.
