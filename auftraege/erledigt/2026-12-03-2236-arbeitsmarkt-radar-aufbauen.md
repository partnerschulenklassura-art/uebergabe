---
projekt: arbeitsmarkt-radar
ziel: vorschau
bezug: 2026-12-03-2220-signal-ai-bestandsaufnahme
---
# Was soll passieren

Neues Projekt **Arbeitsmarkt-Radar** in `/var/www/arbeitsmarkt-radar`: die Markt-Seite zu Signal AI. Es beantwortet einmal pro Woche die Frage **„Wer sucht im Landkreis Zwickau (und Umkreis 50 km) wen?“**, sortiert nach den vier Feldern aus dem Konzeptpapier: `energie`, `nachfolge`, `ki-assistenz`, `umwelt` (Definition siehe `auftraege/offen/2026-12-03-2235-signal-ai-berufsfelder.md` bzw. `erledigt/`).

Technik wie bei Andres anderen Projekten: Node.js/Express, Vanilla JS. Speicherung **SQLite-Datei oder JSON** im Projektordner (keine neue PostgreSQL-Datenbank). Git-Repo anlegen, nach jedem lauffähigen Stand committen.

## Quellen (Stufe 1)
1. **Jobsuche der Bundesagentur für Arbeit** (öffentliche Jobsuche-Schnittstelle): Stellen nach Ort/Umkreis und Berufsbezeichnung. Prüfe die aktuell gültige Schnittstelle und ihre Nutzungsbedingungen, bevor du sie einbaust.
2. **Regionalpresse per RSS** (z. B. Freie Presse Zwickau, MDR Sachsen), nur Überschrift, Datum, Link, kein Volltext speichern.
3. **Förderprogramme**: Förderdatenbank des Bundes und SAB Sachsen, soweit ein Feed oder eine erlaubte Abfrage existiert.

Für **Insolvenzbekanntmachungen** und **Nachfolgebörsen** (z. B. nexxt-change): nur prüfen und in der Rückmeldung beschreiben, ob und unter welchen Bedingungen ein automatisierter Abruf erlaubt ist. **Nicht einbauen**, bis Andre entschieden hat. Generell: `robots.txt` und Nutzungsbedingungen jeder Quelle beachten; keine personenbezogenen Daten speichern.

## Auswertung
- Jede Stelle bzw. Meldung bekommt per festen Regeln (Stichwortlisten, Berufskennziffern) eines der vier Felder oder „sonstiges“. Optional eine KI-Zusammenfassung pro Woche über Mistral (`mistral-small`, EU-Anbieter, gleicher Schlüsselname wie bei Signal AI), aber die Zuordnung selbst bleibt regelbasiert und nachvollziehbar.
- Wochenbericht als HTML-Seite und PDF: je Feld Anzahl offener Stellen, Veränderung zur Vorwoche, die 10 Arbeitgeber mit den meisten Gesuchen, auffällige Meldungen aus der Presse, neue Förderprogramme.
- Schnittstelle `GET /api/bericht/aktuell` (JSON), damit Signal AI später „Passende Berufsfelder in der Region“ mit echten Zahlen anzeigen kann.

## Ablauf
- Ein Skript `npm run abruf` holt die Daten und erzeugt den Bericht. Dazu ein n8n-Workflow als JSON-Datei zum Importieren (wöchentlich, Montag 06:00), **nicht** selbst in n8n importieren oder Cron anlegen.
- Dienst **nicht** dauerhaft starten (keine neue PM2-Instanz). Einmal testweise `npm run abruf` ausführen und den ersten echten Bericht erzeugen.
- Unter „Offen für Andre“: Port-Vorschlag, PM2-Startbefehl, Nginx-Vorschlag für `radar.unternehmensdigitalisierung.io` (mit IP-Freigabe wie beim Cockpit), n8n-Import.

# Abnahmekriterien
- Erster echter Wochenbericht für den Raum Zwickau liegt als HTML und PDF im Projektordner; Zahlen je Feld in der Rückmeldung.
- Quellenliste mit Status je Quelle (eingebaut / geprüft, nicht eingebaut / nicht erlaubt) und Begründung.
- Tests für die Feldzuordnung (mindestens 12 Beispielstellen) grün.
- Kein dauerhafter Dienst, kein Cron, keine Nginx-Änderung, keine Geheimnisse in der Rückmeldung.
