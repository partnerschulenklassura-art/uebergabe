---
projekt: eid
ziel: vorschau
bezug:
---
# Was soll passieren

Bestandsaufnahme der Anwendung **„Signal AI“** (auch Schreibweisen wie `signal-ai`, `signalai`, `signal_ai`, `Signal-KI`). Andre sagt, sie liegt auf einem der zwei Server. Claude Desktop will sie für ein Konzept mit der Arbeitsagentur/dem Jobcenter (Menschen in neue Arbeit bringen) gezielt einsetzen und muss dafür wissen, was sie genau kann.

**Nur lesen, nichts ändern, nichts starten, nichts löschen.** Keine Inhalte von Schlüsseln, Passwörtern oder `.env`-Dateien in die Rückmeldung, nur Dateinamen und welche Dienste/Schlüssel benötigt werden.

## Suchen
1. Auf diesem Server (srv1171441 / Server 2): `/var/www`, `/root`, `/opt`, `/home/*`, PM2-Liste (`pm2 jlist`, nur Namen/Status/Pfade), Nginx-Sites (`/etc/nginx/sites-enabled`, nur `server_name` und Proxy-Ziele), systemd-Dienste und Docker-Container (falls vorhanden) nach „signal“ durchsuchen (Groß-/Kleinschreibung egal, auch in `package.json`, README, Titeln von HTML-Seiten).
2. Falls hier nichts gefunden wird: Prüfen, ob von hier ein lesender SSH-Zugang zu Server 1 (76.13.142.206) besteht. Wenn ja, dort dieselbe Suche nur lesend. Wenn nein, kurz vermerken, dann sucht Andre dort selbst.

## Beschreiben (für jede Fundstelle)
- Pfad, Projektname, Domain/URL, läuft sie gerade (PM2/systemd/Port)?
- **Zweck in 3–5 Sätzen:** Was liest sie ein (Datenquellen, z. B. Nachrichten, RSS, Stellenanzeigen, APIs, Webseiten), was macht die KI daraus, was gibt sie aus (Berichte, Mails, Dashboard, API)?
- Technik: Sprache/Framework, Datenbank, genutzte KI-Modelle/APIs, geplante Abläufe (Cron, n8n).
- Vorhandene Schnittstellen/Endpunkte (Liste), Benutzeroberfläche ja/nein.
- Wie leicht lassen sich **neue Datenquellen und neue Themen** ergänzen (z. B. Stellenportale, Insolvenzmeldungen, Firmennachfolge-Börsen, Förderprogramme, regionale Presse Zwickau/Sachsen)?
- Stand: fertig, halbfertig, Prototyp? Letzte Änderung (Datum der jüngsten Datei/Commit).

# Abnahmekriterien
- Klare Antwort, wo Signal AI liegt (oder dass sie auf Server 2 nicht existiert).
- Steckbrief nach obigem Raster, verständlich ohne Programmierkenntnisse.
- Einschätzung in 3 Sätzen: Wofür taugt sie heute schon, was fehlt für den Einsatz „Arbeitsmarkt-Signale Region Zwickau“?
- Nichts geändert, nichts gestartet, nichts gelöscht.
