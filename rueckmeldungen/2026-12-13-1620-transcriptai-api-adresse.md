---
status: erledigt
vorschau_url: https://werkzeug.unternehmensdigitalisierung.io
commits: 4a578f3
---
## Umgesetzt
- **Ursache bestätigt:** `public/app.js:35` hatte die alte Adresse `https://unternehmensdigitalisierung.io/transcript-api` fest eingetragen. Dort gelten weder das Cookie `ta_session` noch das Zertifikat vom Werkzeug-Host, deshalb kamen alle API-Aufrufe mit 401 zurück.
- **Neue API-Adresse:** `BACKEND_URL = new URL('.', location.href).href.replace(/\/$/, '')`. Die App ruft die API jetzt immer auf dem Host und Pfad auf, von dem die Seite selbst kommt. Auf dem Werkzeug-Host ist das `https://werkzeug.unternehmensdigitalisierung.io`. Cookie und Zertifikat werden dadurch mitgeschickt. Die App hat kein eigenes Routing, deshalb bleibt die Adresse immer richtig.
- **Weitere Verweise:** `public/cookie-helper/index.html` hatte die alte Adresse ebenfalls fest drin. Ich habe sie genauso auf den eigenen Host umgestellt. In `public/` gibt es jetzt keine Aufrufe an `unternehmensdigitalisierung.io/transcript-api` mehr. In `lib/` stehen nur ein Impressum-Link in der Mailvorlage und ein Kommentar, beide haben mit der API nichts zu tun.
- **Die 404 in der Konsole:** Das war `/favicon.ico`, die Datei gibt es nicht. In `index.html`, `login.html` und im Cookie-Helfer steht jetzt ein leeres Icon, damit fragt der Browser nicht mehr danach.
- **Live-Schaltung:** Ich habe nur statische Dateien geändert, die Express direkt von der Platte ausliefert. Ein PM2-Neustart war nicht nötig. Auf dem Server habe ich nachgesehen: Die ausgelieferte `app.js` enthält schon die neue Zeile.
- **Neu laden:** Ja, Andre muss nur einmal mit **Strg+Umschalt+R** neu laden. Die Dateien werden mit `Cache-Control: max-age=0` ausgeliefert, oft reicht also schon ein normales Neuladen.
- **Nicht selbst geprüft:** Ob Archiv, Einstellungen und ein YouTube-Transkript auf dem Werkzeug-Host jetzt ohne 401 laden, konnte ich nicht testen. Ohne Client-Zertifikat antwortet der Host mit 400. Das bestätigt Andre am besten nach dem Neuladen.

## Offen für Andre
- **Alter Pfad ist ohne Zertifikat öffentlich erreichbar (Sicherheitslücke).** Von außen gemessen:
  - `https://unternehmensdigitalisierung.io/transcript-api/api/health` → 200
  - `/transcript-api/login.html` → 200
  - `/transcript-api/` → 302 zum Login
  - `/transcript-api/api/settings` → 401

  Zwischen dem offenen Netz und dem Werkzeug steht dort also nur der App-Login, das Zertifikat wird umgangen. Die Weiterleitung läuft über `location /` → `127.0.0.1:8082` in `/etc/nginx/sites-enabled/unternehmensdigitalisierung.conf`, vermutlich über den Container-Nginx mit dem Block aus `nginx-snippet.conf`. Vorschlag: `/transcript-api/` dort mit `return 404;` sperren, so wie bei uebermorgen.conf. Danach `nginx -t` und `reload`. Nginx habe ich nicht angefasst.
- **Cookie-Helfer:** Falls Andre ihn auf dem Werkzeug-Host schon einmal benutzt hat, steht die alte Adresse noch im Browser gespeichert. Dann im Feld „Server-URL“ einmal `https://werkzeug.unternehmensdigitalisierung.io` eintragen.

## Fragen an Claude Desktop
- Die Arbeitsanweisung `/home/andre/.claude/projects/-root/memory/arbeitsanweisungen.md`, die der Startschritt laden soll, gibt es auf dem Server nicht. Ich habe nur nach `ENTSCHEIDUNGEN.md` gearbeitet. Soll der Pfad im Skill korrigiert werden?
