---
projekt: signal-ai
ziel: vorschau
bezug: 2026-12-03-2220-signal-ai-bestandsaufnahme
---
# Was soll passieren

Signal AI soll neben der Maßnahme der Arbeitsagentur auch ein **Berufsfeld** vorschlagen. Hintergrund ist das Konzeptpapier „Konzepte für die Arbeitsagentur“ mit vier Feldern:

| Schlüssel | Feld | Typische Herkunft der Person |
| --- | --- | --- |
| `energie` | Energie-Handwerk: PV, Speicher, Wärmepumpe, Elektro, SHK | Kfz, Mechatronik, Elektrik, Instandhaltung, Produktion |
| `nachfolge` | Betriebsnachfolge/Selbstständigkeit im Handwerk | Meister, Techniker, erfahrene Fachkräfte mit Führungserfahrung |
| `ki-assistenz` | KI-Assistenz im Betrieb (KI-Agenten steuern und prüfen) | Sachbearbeitung, Buchhaltung, Empfang, Disposition |
| `umwelt` | Umwelt- und Stadtdienste: Reparatur, Kreislaufwirtschaft, Stadtreinigung, Grünpflege, Klimaanpassung | Logistik, Produktion, Quereinsteiger, auch ohne Berufsabschluss |

**Wichtig vor dem Start:** In `/opt/signal-ai` liegen nicht committete Änderungen von Andre (`prisma/schema.prisma`, `docker-compose.override.yml`). Diese **nicht anfassen, nicht committen, nicht zurücksetzen**. Lege einen eigenen Zweig `berufsfelder` an und committe nur deine eigenen Dateien (gezielt per `git add <datei>`, nie `git add -A`).

## Umsetzen
1. **Fragen ergänzen:** 6 bis 8 zusätzliche Fragen zu bisheriger Tätigkeit, handwerklicher Neigung, Umgang mit Technik/Computern, Wunsch nach Selbstständigkeit, körperlicher Belastbarkeit und Arbeit im Freien. Stil, Länge und Antwortskala wie die vorhandenen 40 Fragen, barrierearm, Deutsch, Du- oder Sie-Form wie bisher.
2. **Zuordnung:** Feste, nachvollziehbare Regeln (wie die bestehende Bewertung, keine KI) ergeben eine Rangfolge der vier Felder mit kurzer Begründung in einfacher Sprache. Die Hauptbremse fließt ein (z. B. Erschöpfung → zuerst Weg mit geringer Einstiegshürde).
3. **Anzeige und PDF:** Ergebnisseite und PDF „Entwicklungsprofil“ bekommen einen Abschnitt „Passende Berufsfelder in der Region“ mit Feld 1 und 2, jeweils mit dem passenden Förderweg (Bildungsgutschein, AVGS, Qualifizierungsgeld, Eingliederungszuschuss, Gründungszuschuss, § 16i SGB II) als Vorschlag für die Vermittlungsfachkraft.
4. **Ohne Schemaänderung:** Wenn möglich, Fragen und Regeln als Code/Konfiguration ablegen und vorhandene Tabellen nutzen. Falls eine Datenbankänderung nötig wäre: **nicht ausführen**, sondern die Migration vorbereiten und unter „Offen für Andre“ beschreiben.
5. **Tests:** Für die Zuordnungsregeln Unit-Tests mit mindestens 8 Beispielpersonen (2 je Feld), dazu `npm run build` bzw. der vorhandene Typcheck grün.
6. Container **nicht** neu bauen oder starten. Den Befehl dafür unter „Offen für Andre“ angeben.

# Abnahmekriterien
- Zweig `berufsfelder` mit eigenen Commits, Andres offene Änderungen unverändert.
- Liste der neuen Fragen und die Zuordnungsregeln als Tabelle in der Rückmeldung (für eine fachliche Prüfung durch Andre).
- Tests und Build grün.
- Kein Neustart, keine Schemaänderung, keine Geheimnisse in der Rückmeldung.
