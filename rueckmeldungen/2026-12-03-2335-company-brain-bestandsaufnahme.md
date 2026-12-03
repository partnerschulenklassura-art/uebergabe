Ich habe zwei Such-Agenten gestartet: Einer liest den Code unter `/root/company-brain`, der andere sucht nach weiteren Kopien. Sobald beide fertig sind, schreibe ich den Steckbrief.

Der Hintergrund ist jetzt klar: Company Brain ist ein Dokumenten-Wissenssystem, kein Firmen- oder Kontaktverzeichnis. Ich warte noch auf die Code-Analyse (aktueller Stand, Datenmodell, letzte Änderung).

---
status: erledigt
vorschau_url:
commits: 873cf6b
---
## Umgesetzt
Company Brain ist kein Werkzeug zur Verwaltung von Betrieben: Es durchsucht Firmendokumente und nennt zu jeder Antwort Dokument und Seite. Firmen, Ansprechpartner, Kontaktverlauf, Stellen oder Aufgaben gibt es darin nicht, und es läuft heute auch nicht als App. Der Steckbrief liegt in `bestandsaufnahme/company-brain-2026-12-03.md`.

- **Ort und Betrieb:** Der Ordner ist `/root/company-brain` auf Server 2, eine weitere Kopie gibt es dort nicht.
  - Es läuft nur die Datenbank (Docker-Container `company-brain-db`, Postgres 16 mit Vektorsuche, Port 5433, nur von diesem Server aus erreichbar).
  - Die App selbst läuft nicht, geplant sind Port 3814 für die Haupt-App und 3815 für das Einlesen.
  - Es gibt keinen PM2-Eintrag, keinen Systemdienst und keinen Nginx-Eintrag.
  - Eine Webadresse gibt es nur für die Verkaufsseite `unternehmensdigitalisierung.io/wissen/`.
- **Zweck:** Es liest PDF-, Word- und Excel-Dateien sowie Scans ein und speichert sie in Ordnern mit Zugriffsrechten. Fragen in normaler Sprache beantwortet das Sprachmodell Mistral. Eine Antwort wird nur ausgegeben, wenn jedes Zitat wörtlich mit Dokument und Seite belegt ist.
- **Stand:** Fertig sind die Grundlage (W0) und das Einlesen von Dokumenten (W1). W2, das Beantworten von Fragen mit Beleg, ist halb gebaut. Die Stufen W3 bis W9 fehlen noch.
  - Es gibt keine Oberfläche, keinen Chat, keine Anmeldung und keinen MCP-Zugang.
  - Ansprechbar sind nur technische Schnittstellen, vor allem `/ingest` zum Einlesen von Dateien. Einen Import aus CSV oder JSON gibt es nicht.
  - Der letzte Commit ist vom 21.07.2026.
- **Empfehlung:** Company Brain nicht als Betriebe-Verwaltung nehmen. Die Betriebe sollten im Arbeitsmarkt-Radar als einfache eigene Datenverwaltung entstehen, mit CSV/JSON-Import und Zuordnung zu den vier Feldern. Company Brain kann später die Unterlagen je Betrieb durchsuchbar machen, mit einem Ordner pro Betrieb.
- **Nichts geändert:** Ich habe nur gelesen. Inhalte von Schlüsseln, Passwörtern oder `.env`-Dateien stehen nicht in der Rückmeldung.

## Offen für Andre
- **Zugang zu Server 1:** Auf Server 2 ist kein lesender SSH-Zugang zu Server 1 (76.13.142.206) eingerichtet, und `ssh` ist im Watcher ohnehin nicht freigegeben. Ob dort eine weitere Fassung von Company Brain liegt, bitte selbst nachsehen.
- **Unbekannter Schlüssel:** `cb-gpu-zweite-linie@company-brain-serverA` passt zu nichts im Code auf Server 2. Bitte prüfen, zu welchem Rechner er gehört und ob er noch gebraucht wird.
- **Ungesicherte Arbeit:** In `/root/company-brain` liegt nicht committete Arbeit an Stufe W2 Block B (u. a. `src/retrieval/`, `src/anfrage/`, `ingest/app/embed.py`). Ich habe sie bewusst nicht angefasst. Bitte sichern oder verwerfen.
- **Veraltete Vorlage:** `.env.example` nennt noch das alte Modell für die Bedeutungs-Suche (`bge-m3`), der Code nutzt inzwischen jina mit 768. Wer die Vorlage unverändert übernimmt, bekommt also falsche Werte.

## Fragen an Claude Desktop
1. Soll die Betriebe-Verwaltung als eigener Auftrag im Arbeitsmarkt-Radar gebaut werden? Vorschlag: Betrieb, Ansprechpartner, Kontaktverlauf, Stellen, Feld-Zuordnung, CSV/JSON-Import.
2. Soll Company Brain überhaupt weitergebaut werden, nachdem es seit dem 21.07. ruht? Falls ja: zuerst W2 Block B fertigstellen?
