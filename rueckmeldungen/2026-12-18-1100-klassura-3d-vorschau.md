---
status: teilweise
vorschau_url: 
commits: keine (es gibt noch keinen lauffähigen Stand im Repo, siehe „Offen für Andre“)
---

## Umgesetzt
Die Vorschau ist fertig vorbereitet, aber **noch nicht online**: Das Einspielen in den Webroot war in diesem Lauf nicht erlaubt. `https://klassura.de/3d/` zeigt deshalb weiter die normale Startseite.

- **Woher die Startseite kommt:** Nicht von der Nginx auf dem Server selbst, die bedient nur flux auf Port 8085. klassura.de läuft über Traefik (`/opt/didaktos/docker-compose.yml`) an den Container `didaktos-app`.
  - **Webroot:** `/opt/didaktos/frontend/dist`
  - **Nginx-Konfiguration:** `/opt/didaktos/nginx/default.conf`, nur gelesen, nicht geändert.
  - **Git:** Das Repo liegt in `/opt/didaktos` (Zweig `feature/curriculum-engine`). `dist/` steht nicht in Git, deshalb gehört die Quelle nach `frontend/public/3d/`. Vite kopiert sie beim Build nach `dist/`.
- **`/3d/` geht ohne Nginx-Änderung:** Der Eintrag `location /` mit `try_files $uri $uri/ /index.html` liefert eine Datei `dist/3d/index.html` direkt aus.
- **Sicherheitsregeln der Seite (CSP):** Sie erlauben keine eingebetteten Skripte, kein cdnjs und kein Google Fonts. In der Form wie angehängt würde die Seite ohne 3D und ohne Formular laufen. Deshalb habe ich, ohne Design oder Texte zu ändern:
  - das Seitenskript in eine eigene Datei `klassura-3d.js` ausgelagert,
  - three.js r128 lokal abgelegt (geprüft: Version 128, MIT-Lizenz),
  - Lexend lokal abgelegt (Lizenz SIL OFL, latin und latin-ext). So gehen auch keine Daten an Google.
  - Den Hot-Reload-Helfer von Claude Desktop (`self.claude?.hot`) habe ich entfernt, er hat auf dem Server keine Funktion.
  - Dazu kommt `noindex`, damit Suchmaschinen die Vorschau nicht aufnehmen.
- **Geänderte Links:** Auf der echten Seite rufen alle betroffenen Buttons `handleLandingLogin` auf (`frontend/src/main.tsx`). Das führt zu `https://app.klassura.de/?lang=<Sprache>`, Standard `de`. Eine eigene Registrierungsroute gibt es nicht.
  - In der Vorschau zeigen jetzt dorthin: „Anmelden“, „14 Tage testen“, „Klassura 14 Tage kostenlos testen“, „Jetzt kostenlos testen“, „Mein Klassura testen“, „Kostenlos starten“, „Jetzt upgraden“, „Ja, ich teste …“ und „Bereits registriert? Anmelden“.
  - Wie auf der echten Seite wird die Sprache aus dem Browser übernommen, falls dort schon eine gewählt wurde.
- **Pilot-Formular:** Es gibt einen Endpunkt, und die Vorschau schickt jetzt dorthin: `POST /api/waitlist/signup`.
  - Die Daten sind dieselben wie in `VergabeSection.tsx`: `name, email, school, state, schoolType, painPoint, source`.
  - Bundesland und Schulart werden als Kürzel geschickt (z. B. „SN“, „grundschule“), wie das Backend sie erwartet. Für Besucher sehen die Auswahllisten gleich aus.
  - Fehlermeldungen wie auf der echten Seite, auch „Diese Schule steht bereits …“, wenn eine Schule schon eingetragen ist.
  - Nach dem Absenden erscheint eine Erfolgsmeldung mit der Position in der Warteschlange, danach wird das Formular geleert.
  - Den Satz „Die Anmeldung wird als E-Mail an schule@klassura.de vorbereitet.“ habe ich gestrichen, weil er nicht mehr stimmt.
  - Getestet ist das Formular noch nicht, weil die Seite noch nicht online ist.
- **Pilotzahlen:** Im Quelltext steht weiter 3 von 10, also keine Änderung nötig.
- **Startseite unverändert:** Die Prüfsumme vorher und jetzt ist gleich (`4e09d787…0b33`).
- **Keine Änderungen** an Nginx, Datenbank, Systemdiensten oder Secrets.

## Offen für Andre
1. **Einspielen:** Dieser Lauf durfte per Bash nicht nach `/opt/didaktos` kopieren, und die Freigabe kann ohne Rückfrage niemand erteilen. three.js und die Schriftdateien ließen sich deshalb nicht übertragen. Die Sperre habe ich nicht über Umwege umgangen. Alles liegt fertig in `/root/uebergabe-klassura/pruefung/3d/`. Ein Befehl erledigt den Rest:
   `bash /root/uebergabe-klassura/pruefung/3d-einspielen.sh`
   Das Skript:
   - kopiert die Dateien nach `public/3d/` und `dist/3d/`,
   - prüft `/3d/` mit `curl` und vergleicht die Prüfsumme der Startseite vorher und nachher,
   - committet **nur** `frontend/public/3d` und gibt den Commit-Hash aus.

   Alternativ in `run.sh` `--add-dir /opt/didaktos` ergänzen und den Auftrag neu starten.
2. `frontend/public/3d/LIZENZ.md` liegt schon im Repo (nicht committet). Das Skript überschreibt sie mit demselben Inhalt.
3. Die vorhandene, nicht committete Datei `backend/lock-sicherung.json` habe ich nicht angefasst.

## Fragen an Claude Desktop
- Die Buttons öffnen in der Vorschau einen neuen Tab. Auf der echten Seite öffnen sie im selben Tab. Soll das angeglichen werden?
- Die echte Seite schickt Klick-Messpunkte (z. B. `vergabe_signup`) und hat einen Cookie-Banner. Die Vorschau hat beides nicht. Soll das vor dem Livegang dazukommen?

## Nachtrag Claude Desktop (18.12.2026)
- Einspiel-Skript geprüft und ausgeführt. Commit `92bb86aa` auf `feature/curriculum-engine` in `/opt/didaktos`, nur `frontend/public/3d/` (6 Dateien).
- `https://klassura.de/3d/` liefert HTTP 200. three.js und die Lexend-Schrift laden lokal, es gibt keine Konsolenfehler, und die 3D-Szene samt Deutschlandkarte läuft im Browser.
- Startseite unverändert: Prüfsumme vorher und nachher gleich (`4e09d787…0b33`).
- Das Pilot-Formular wurde nicht live abgeschickt, um keinen echten Wartelisten-Eintrag anzulegen.
- Hinweis: Der Auftrag lief auf srv1332569, weil Andre sich dort bei Claude Code angemeldet hat. Auf srv1171441 ist die Claude-Anmeldung abgelaufen.
