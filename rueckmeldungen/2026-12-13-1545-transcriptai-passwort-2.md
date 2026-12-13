---
status: erledigt
vorschau_url: https://werkzeug.unternehmensdigitalisierung.io
commits: bb42108
---
## Umgesetzt
- **In TranscriptAI gibt es kein Passwort.** Die Seite fragt nach der E-Mail und schickt dann einen 6-stelligen Einmalcode an diese Adresse. Gespeicherte Passwörter, Hashes oder eine Benutzerdatenbank gibt es nicht. Es ist genau ein Konto zugelassen: **power-pv@mail.de**. Diese Adresse steht fest im Code in `lib/auth-login.js:11`, weil `.env` keinen Wert `LOGIN_EMAIL` setzt. Das „Passwort“ aus dem Auftrag gibt es also nicht, deshalb ist auch nichts neu zu setzen.
- **Wahrscheinliche Ursache:** Im PM2-Log steht „Code-Anfrage für nicht berechtigte Adresse abgelehnt“. Vermutlich wurde eine andere E-Mail-Adresse eingegeben. Die Seite antwortet dann absichtlich wie bei Erfolg, verschickt aber keinen Code.
- **Mailversand geprüft:** Die SMTP-Anmeldung funktioniert. Ich habe nur die Anmeldung getestet und keine Mail verschickt.
- **Normaler Weg für Andre:** In Chrome https://werkzeug.unternehmensdigitalisierung.io öffnen, **power-pv@mail.de** eingeben, „Code anfordern“ klicken und den Code aus der Mail eintragen. Falls nichts ankommt, im Spam-Ordner nachsehen. Ein neuer Code geht frühestens nach 60 Sekunden, höchstens 5 pro Stunde.
- **Notweg ohne Mail (neu, live):** Andre erzeugt sich selbst einen einmaligen Anmeldelink:
  ```
  ssh root@72.62.53.87 'node /opt/transcript-api/scripts/login-link.js'
  ```
  - Der Befehl gibt einen Link aus. Der gilt 15 Minuten, nur einmal und nur in Chrome mit dem Client-Zertifikat. Ein neuer Aufruf macht einen alten, unbenutzten Link ungültig.
  - Auf dem Server liegt nur ein Hash in `data/login-link.json`, lesbar nur für root. Die Datei ist von Git ausgeschlossen und wird bei Benutzung oder Ablauf gelöscht.
  - Der Schlüssel steht im Link hinter `#`. Dieser Teil wird nie an den Server geschickt und landet deshalb in keinem Nginx- oder App-Log. Die Login-Seite entfernt ihn sofort aus der Adresszeile.
  - Lokal getestet, alles wie erwartet: falscher Schlüssel abgelehnt (401), richtiger Schlüssel meldet an (200, Sitzungs-Cookie mit HttpOnly und Secure), zweite Benutzung abgelehnt (401), Datei danach gelöscht.
  - Den Weg über Nginx mit Zertifikat konnte ich vom Server aus nicht testen. Dass die Anmeldung in Chrome klappt, muss Andre selbst bestätigen.
- **Sperre der Code-Anforderung:** Für diesen Host gibt es sie nicht. In `/etc/nginx/sites-enabled/werkzeug-transcriptai.conf` steht nur der Zertifikatszwang (`ssl_verify_client on`), `/api/auth/request` ist durchgelassen. Zertifikat plus Mail-Code reicht also für den vollständigen Zugang, und an der Sperre musste nichts gelockert werden. Der Konfigurationskommentar vom 10.09. beschreibt den Mail-Code ebenfalls als gewollte zweite Schutzschicht.
- **Offene Änderungen (Punkt 4):** Sie sind schon erledigt. Commit `22549ad` („Werkzeug-Origin freigeben, offene Code-Stände sichern“, 13.12., 13:55) hat die Origin-Änderung zusammen mit allen bis dahin offenen Änderungen eingespielt. Das Repo hat keine offenen Änderungen mehr. Damals übernommen wurden:
  - `.gitignore`
  - `_dach_shot.mjs`, `_enerdie_shot.mjs`, `_fullrun.mjs`
  - `lib/anthropic.js`, `audio-chunker.js`, `auth-login.js`, `auto-pipeline.js`, `clip-routes.js`, `cookie-refresh-profile.js`, `cron-scheduler.js`, `email-sender.js`, `fact-guard.js`, `llm-router.js`, `mimik-routes.js`, `openai.js`, `playwright-transcript.js`, `ytdlp-downloader.js`
  - `lib/ethik-benchmark/` (`index`, `judge`, `retry`, `routes`, `runner`, `scoring`, `store`)
  - `public/app.js`, `public/index.html`, `public/login.html`
  - `scripts/fetch-captions.sh`
  - `server.js`
- PM2 `transcript-api` habe ich neu gestartet. Das deckt `ziel: live` ab, weil die Änderung nur Zugang und Anmeldung betrifft.

## Offen für Andre
- Bitte melde dich einmal mit **power-pv@mail.de** an, über den Mail-Code oder den SSH-Link, und bestätige, dass es klappt.
- Prüfe, ob die Commits `22549ad` (offene Stände aus 09/2026) und `bb42108` so bleiben sollen. Beide liegen auf `master` und sind nicht gepusht.
- Wenn TranscriptAI wirklich ein Passwort bekommen soll, wäre das eine neue Anmeldeart. Ohne eigenen Auftrag habe ich keine gebaut.

## Fragen an Claude Desktop
- Die Annahme „Anmeldung mit E-Mail und Passwort“ und die Projektnotiz zur Sperre der Code-Anforderung passen nicht zur laufenden App. Bitte die Projektnotiz korrigieren: Anmeldung per Zertifikat plus Mail-Code, Notweg per SSH-Link, keine Sperre auf dem Werkzeug-Host. Gilt die Sperre vielleicht für einen anderen Host?
