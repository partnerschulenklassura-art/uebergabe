---
projekt: transcriptai
ziel: live          # Andre ist angemeldet, die App funktioniert aber nicht; reiner Fehlerfix am Zugang
bezug: 2026-12-13-1545-transcriptai-passwort-2
---
# TranscriptAI: Frontend ruft die falsche API-Adresse auf (401 trotz Anmeldung)

## Ausgangslage
- Andre ist unter https://werkzeug.unternehmensdigitalisierung.io angemeldet (Zertifikat + Login-Link, Cookie ta_session).
- Die Chrome-Konsole zeigt aber:
  - `unternehmensdigitalisierung.io/transcript-api/api/archive` → 401
  - `.../api/cookies`, `.../api/settings`, `.../api/transcript/spC0cwrco5Y?lang=en` → 401
  - eine weitere Ressource → 404
  - `app.js:408 Error: Nicht angemeldet at loadYouTube (app.js:384) at loadUrl (app.js:322)`
- Ursache vermutlich: `public/app.js:35` → `const BACKEND_URL = 'https://unternehmensdigitalisierung.io/transcript-api';`
  Die Seite fragt damit den alten Host ab, dort gilt das Sitzungs-Cookie des Werkzeug-Hosts nicht.

## Was soll passieren
1. BACKEND_URL so ändern, dass die App die API auf dem eigenen Host aufruft (gleicher Origin, z. B. relativ bzw. `location.origin`), damit Cookie und mTLS greifen.
2. Alle weiteren fest eingetragenen Verweise auf `unternehmensdigitalisierung.io/transcript-api` in public/ und lib/ prüfen und angleichen.
3. Die 404-Ressource in der Konsole finden und beheben oder benennen.
4. Klären, ob der alte Pfad `unternehmensdigitalisierung.io/transcript-api` noch öffentlich ohne Zertifikat erreichbar ist. Falls ja: als „Offen für Andre“ melden (Nginx nicht selbst ändern), denn das würde den Zertifikatsschutz umgehen.
5. Committen und PM2 transcript-api neu starten bzw. statische Dateien ausliefern.

## Abnahmekriterien
- Auf https://werkzeug.unternehmensdigitalisierung.io laden Archiv, Einstellungen und ein YouTube-Transkript ohne 401.
- Keine Aufrufe mehr an unternehmensdigitalisierung.io/transcript-api aus dem Frontend.
- Rückmeldung nennt, ob Andre einfach neu laden (Strg+Umschalt+R) kann.
