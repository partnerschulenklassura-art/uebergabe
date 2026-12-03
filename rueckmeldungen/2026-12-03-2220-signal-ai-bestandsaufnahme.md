---
status: erledigt
vorschau_url:
commits: 27e64c6
---
## Umgesetzt

Signal AI liegt **auf Server 2** unter `/opt/signal-ai` und läuft. Sie ist aber **kein Programm, das Nachrichten oder den Arbeitsmarkt beobachtet**. Sie ist eine **Selbsteinschätzungs- und Begleit-App für Menschen, die beruflich neu anfangen müssen**, und hat schon einen PDF-Export im „Arbeitsagentur-Format“. Server 1 musste ich deshalb nicht prüfen. Der vollständige Steckbrief liegt in `bestandsaufnahme/signal-ai-2026-12-03.md`.

**Steckbrief Signal AI**
- **Läuft sie?** Ja, als Docker-Container `signalai-app` auf Port 3803, mit eigener PostgreSQL-Datenbank. Der Gesundheitscheck meldet „ok“. Sie läuft nicht über PM2 oder systemd.
- **Adresse:** `signal.unternehmensdigitalisierung.io`. Nginx-Konfiguration und Zertifikat sind vorhanden, die Seite ist aber **nicht freigeschaltet** (die Konfiguration fehlt in `sites-enabled`). Von außen ist sie also nicht erreichbar.
- **Zweck:** Eine Person beantwortet 40 Fragen. Daraus errechnet die App 8 Werte, eines von 6 Profilen und die „Hauptbremse“, also das, was die Person am meisten aufhält (z. B. Selbstzweifel, Erschöpfung, fehlende Richtung). Danach schlägt sie einen von 3 Wegen vor. Anschließend begleitet sie die Person mit Tagesfokus, Stimmungsabfrage, Fortschrittsanzeige und einer Wiederholungsbefragung. Am Ende steht ein PDF „Entwicklungsprofil“ mit einer Maßnahme der Arbeitsagentur, z. B. AVGS-Coaching oder Kompetenz-Profiling. Das PDF kann per Teilen-Link an eine Beraterin oder einen Berater gehen.
- **Datenquellen:** nur die Antworten der Nutzer. Externe Quellen wie RSS, Stellenportale oder Webseiten liest sie nicht ein. „Signale“ meint hier Stimmung und Nutzung der App.
- **Technik:**
  - Next.js mit TypeScript, PostgreSQL und Docker.
  - Die Bewertung läuft nach festen Regeln, nicht über KI.
  - Die KI ist nur Mistral (`mistral-small`, EU-Anbieter) und poliert lediglich die Ergebnistexte sprachlich.
  - Sprachausgabe und Spracheingabe sind optional (ElevenLabs bzw. OpenAI).
  - Es gibt keine geplanten Abläufe, weder Cron noch n8n.
- **Schnittstellen und Oberfläche:** rund 30 Schnittstellen, alle hinter Anmeldung (Liste im Bericht). Die Oberfläche ist komplett deutsch und barrierearm.
- **Benötigte Einstellungen (nur Namen):** `DATABASE_URL`, `NEXTAUTH_URL`, `NEXTAUTH_SECRET`, `AUTH_TRUST_HOST`, `MISTRAL_API_KEY`, optional `ELEVENLABS_API_KEY`, `ELEVENLABS_VOICE_ID`, `OPENAI_API_KEY`, `ADMIN_EMAILS`.
- **Neue Datenquellen und Themen ergänzen:**
  - **Externe Quellen** (Stellenportale, Insolvenzmeldungen, Nachfolgebörsen, Förderprogramme, Regionalpresse): **schwer**. Dafür gibt es keinen Baustein, das wäre ein neues Modul.
  - **Neue Fragen und Maßnahmen-Zuordnungen:** **leicht**.
- **Stand:** weit fortgeschrittener Prototyp mit 35 Commits. Der letzte Commit ist vom **11.04.2026**, seitdem ruht das Projekt.

**Verwandte Fundstelle SignalFlow AI** (`/opt/signalflow-ai`): Das ist der Vorgänger. Er läuft ebenfalls in Docker auf Port 3804 (Version 0.8.0), seine Adresse `signalflow.unternehmensdigitalisierung.io` ist auch nicht freigeschaltet, letzter Commit 08.03.2026.
- Es ist ein allgemeiner KI-Baukasten für Berater: Entscheidungsanalyse, Compliance-Prüfungen, Berichte und Zusammenfassungen von PDFs.
- Als KI nutzt er Claude Sonnet und, falls das ausfällt, Claude Haiku.
- Er kann Webseiten abrufen, hat aber keine Quellenliste, keinen Zeitplan und keinen Bezug zur Region.

**Einschätzung in 3 Sätzen:**
1. Für die **Menschen-Seite** taugt Signal AI heute schon: Standortbestimmung von Arbeitsuchenden, Erkennen der Hauptbremse, Maßnahmenvorschlag und PDF für die Fachkraft im Jobcenter.
2. Für „Arbeitsmarkt-Signale Region Zwickau“ fehlt die **Markt-Seite** komplett: Es gibt kein Einlesen von Quellen, keinen Zeitplan und keine Regionslogik, das wäre ein neues Modul, z. B. Abrufe über n8n mit anschließender Auswertung.
3. Vor einem Einsatz mit Behörden sind außerdem nötig: Domain freischalten, Zugänge für Beraterinnen und Berater, fachliche Prüfung der Fragen, eine Datenschutz-Folgenabschätzung (es geht um sensible psychologische Daten) und das Bereinigen eines Geheimnisses im Code (siehe unten).

Ich habe nichts geändert, gestartet oder gelöscht. Die einzigen Zugriffe auf die Apps waren zwei lesende Abfragen der Gesundheitschecks.

## Offen für Andre
- **Fest eingetragenes Datenbank-Passwort:** In `/opt/signal-ai/docker-compose.yml` steht das Datenbank-Passwort im Klartext und ist so auch im Git gespeichert. Es sollte in eine `.env` verschoben und geändert werden.
- **Nicht gespeicherte Änderungen in `/opt/signal-ai`:** `prisma/schema.prisma` ist geändert, aber nicht committet, und `docker-compose.override.yml` ist neu und noch nicht im Git. Bitte prüfen, ob diese Änderungen gewollt sind.
- **Freischalten (nur falls gewünscht):** Für die Signal-AI-Adresse müsste die Nginx-Konfiguration aktiviert werden. Vorher die DNS-Einträge prüfen.
- **Zwei Dienste ohne Nutzen von außen:** Beide Apps laufen dauerhaft, sind aber öffentlich nicht erreichbar. Bitte entscheiden, ob sie weiterlaufen sollen.
- **Hinweis zum Arbeitsablauf:** Die Arbeitsanweisung unter `/home/andre/.claude/projects/-root/memory/arbeitsanweisungen.md`, die der Start-Skill laden soll, gibt es auf diesem Server nicht.

## Fragen an Claude Desktop
1. Ist mit „Signal AI“ wirklich diese Begleit-App für Arbeitsuchende gemeint, oder erinnert sich Andre an ein Werkzeug zur Marktbeobachtung? Im zweiten Fall sollte Andre auf Server 1 nachsehen, ob es dort noch etwas anderes gibt.
2. Soll das Konzept Signal AI als Baustein für die Menschen-Seite nutzen und die Markt-Seite (Quellen aus Zwickau und Sachsen) als neues Modul daneben bauen? Ich empfehle das, statt SignalFlow AI wiederzubeleben.
