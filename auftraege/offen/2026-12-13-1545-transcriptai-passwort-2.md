---
projekt: transcriptai
ziel: live          # nur Zugang/Anmeldung, Andre hat den Zugang am 13.12.2026 angefordert
ausfuehrung: server
bezug: 2026-12-13-1500-transcriptai-passwort (abgelehnt, Projektschlüssel fehlte)
---
# TranscriptAI: Andre kann sich nicht anmelden – Passwort neu setzen

## Ausgangslage
- Client-Zertifikat „TranscriptAI (Andre)“ ist in Chrome auf dem Laptop importiert, Nginx lässt durch.
- Origin https://werkzeug.unternehmensdigitalisierung.io ist in /opt/transcript-api/server.js freigegeben (PM2 transcript-api).
- Die Seite lädt jetzt und verlangt Anmeldung mit **E-Mail und Passwort**. Andre hat das Passwort nicht mehr.
- Laut Projektnotiz vom 10.09. ist die E-Mail-Code-Anforderung von außen gesperrt.

## Was soll passieren
1. In der TranscriptAI-Benutzerverwaltung nachsehen, welches Konto für Andre existiert (E-Mail nennen, keinen Passwort-Hash ausgeben).
2. Einen Weg einrichten, mit dem Andre **selbst** ein neues Passwort setzt, zum Beispiel:
   - einen einmaligen Rücksetz-Link mit kurzer Gültigkeit (max. 30 Min.), oder
   - ein Skript auf dem Server, das Andre per `ssh root@72.62.53.87 '<befehl>'` aufruft und das das Passwort verdeckt abfragt.
   Kein Passwort im Klartext erzeugen oder in Dateien, Logs, Rückmeldung oder Chat ablegen.
3. Klären, wie sich die Sperre der E-Mail-Code-Anforderung auswirkt: Kommt Andre mit Zertifikat + Passwort vollständig rein? Falls ein Code nötig ist, aber von außen gesperrt ist: als „Offen für Andre“ mit Vorschlag zurückmelden, nicht eigenmächtig die Sperre lockern.
4. Ausstehend vom 13.12.: Die Origin-Änderung in server.js ist nur als Sicherungskopie festgehalten, weil fremde, nicht committete Änderungen im Repo liegen. Bitte auflisten, welche Dateien das sind, damit Andre entscheiden kann.

## Abnahmekriterien
- Rückmeldung nennt die Konto-E-Mail und den genauen Link oder Befehl, mit dem Andre das Passwort setzt.
- Nach dem Setzen kann Andre sich in Chrome unter https://werkzeug.unternehmensdigitalisierung.io anmelden.
- Kein Passwort im Klartext irgendwo abgelegt.
