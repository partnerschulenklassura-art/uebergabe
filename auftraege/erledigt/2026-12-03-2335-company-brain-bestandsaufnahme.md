---
projekt: eid
ziel: vorschau
bezug: 2026-12-03-2236-arbeitsmarkt-radar-aufbauen
---
# Was soll passieren

Bestandsaufnahme von **„Company Brain“** (auch `company-brain`, `companybrain`, `cb-…`). Andre hat es mit Claude Desktop geschrieben, es liegt laut ihm auf dem Server. In `/root/.ssh/authorized_keys` steht ein Schlüssel `cb-gpu-zweite-linie@company-brain-serverA`, es kann also auch mit Server 1 (76.13.142.206) oder einem weiteren Server zusammenhängen.

Ziel: Company Brain soll für die Konzepte mit der Arbeitsagentur die **Betriebe** verwalten, also Partnerbetriebe in der Region mit Bedarf, Ansprechpartnern, Kontaktverlauf, offenen Stellen und Zuordnung zu den vier Feldern (`energie`, `nachfolge`, `ki-assistenz`, `umwelt`). Dafür muss Claude Desktop wissen, was es heute kann.

**Nur lesen, nichts ändern, nichts starten, nichts löschen.** Keine Inhalte von Schlüsseln, Passwörtern oder `.env`-Dateien in die Rückmeldung.

## Suchen
Wie bei Signal AI: `/var/www`, `/opt`, `/root`, `/home/*`, PM2, systemd, Docker, Nginx-`server_name`. Falls nicht auf Server 2: prüfen, ob ein lesender SSH-Zugang zu Server 1 besteht; wenn nein, kurz vermerken.

## Beschreiben
- Pfad, Adresse, läuft es (Port, Dienst)?
- Zweck in 3–5 Sätzen: Was speichert es, was macht die KI daraus, wie wird es bedient (Oberfläche, Chat, API, MCP)?
- Datenmodell: Gibt es schon Firmen, Kontakte, Notizen, Dokumente, Aufgaben? Wie werden neue Datensätze angelegt (Import CSV/JSON, API)?
- Technik, KI-Modelle, Schnittstellen, letzte Änderung.
- Einschätzung: Kann es die Betriebe aus dem Arbeitsmarkt-Radar übernehmen (Import über eine Schnittstelle), und was fehlt dafür?

# Abnahmekriterien
- Steckbrief, verständlich ohne Programmierkenntnisse.
- Klare Empfehlung in 3 Sätzen: Company Brain als Betriebe-Verwaltung ja/nein, und welche Erweiterung nötig ist.
- Nichts geändert.
