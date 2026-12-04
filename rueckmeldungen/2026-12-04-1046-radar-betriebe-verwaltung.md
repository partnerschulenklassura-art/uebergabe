---
status: erledigt
vorschau_url:
commits: 066e57f, 56c59fe
---
## Umgesetzt
Die Betriebe-Verwaltung ist fertig. `npm test` läuft grün (60 Tests, davon 11 neu). `npm start` habe ich kurz gestartet, die Seiten und Schnittstellen abgerufen und den Dienst wieder beendet. Die Oberfläche selbst habe ich **nicht im Browser angeklickt**, weil hier kein Browser zur Verfügung steht. Geprüft sind nur die Syntax und die Abrufe von HTML, JS und CSS.

- **Datenmodell** (`src/verwaltung/modell.js`):
  - Jeder Betrieb stammt entweder aus dem Verzeichnis (OSM-ID, Start mit Status `ausgewählt`) oder ist von Hand angelegt (Start mit Status `neu`).
  - Gespeichert werden alle Felder aus dem Auftrag, dazu ein Statusverlauf.
  - Erlaubte Statuswechsel: einen Schritt vor oder beliebig zurück, `kein-interesse` jederzeit. Sprünge wie `neu` → `partner` werden abgelehnt.
  - Beim Kontakt eintragen kann man den Status gleich mit ändern.
  - Bei den fälligen Schritten zählt der nächste Schritt aus dem jüngsten Kontakt.
- **Löschregel:**
  - Standardfrist ist 24 Monate nach dem letzten Kontakt. Jeder neue Kontakt verlängert sie, ein von Hand gesetztes Datum bleibt fest.
  - `npm run aufraeumen` löscht fällige Ansprechpartner; mit `-- --probe` zeigt es nur an. Der Kontaktverlauf bleibt erhalten, die Ausgabe enthält keine Namen.
- **Speicherung:** `data/verwaltung/betriebe.json`, nur für den Eigentümer lesbar (0600). Die Datei ist **git-ignoriert**, weil sie Personendaten enthält. Geschrieben wird atomar.
- **Schnittstellen:**
  - `/api/verwaltung/...`: GET, POST und PATCH für Betriebe, Kontakte, Ansprechpartner (auch DELETE), fällige Schritte, Gesamt-CSV und Serienbrief-CSV.
  - Die Gesamt-CSV enthält keine Ansprechpartner. Zellen, die als Formel gelesen würden, werden entschärft.
  - Der Serienbrief enthält alle Betriebe mit Status `ausgewählt` mit Name und Anschrift. Fehlt etwas an der Anschrift, steht in der Zeile der Hinweis „Anschrift unvollständig“.
  - Kein E-Mail-Versand eingebaut.
- **Zugangsschutz:** Token `VERWALTUNG_TOKEN` (mindestens 16 Zeichen, Beispiel in `.env.beispiel`). Ohne gesetztes Token ist die Verwaltung gesperrt. Der Dienst hört weiterhin nur auf 127.0.0.1.
- **Abweichung vom Auftrag:** Das Token ist auch **zum Lesen** nötig, nicht nur zum Schreiben, weil die Antworten Personendaten enthalten.
- **Oberfläche** `/verwaltung` in derselben Optik wie der Wochenbericht:
  - Liste mit Filter nach Feld, Kreis, Status und Suchtext, dazu eine Detailansicht.
  - Betrieb aus dem Verzeichnis auswählen oder von Hand anlegen.
  - Kontakte und Ansprechpartner eintragen.
  - Liste der fälligen Schritte und Knöpfe für die beiden CSV-Exporte.
- **Doku:** Kurzanleitung in der README, Datenschutz-Entwurf in `docs/datenschutz-betriebe.md`.
- Kein dauerhafter Dienst, kein Cron, keine Änderung an Nginx, keine Geheimnisse im Repo.

## Offen für Andre
- `VERWALTUNG_TOKEN` in `.env` setzen, z. B. erzeugt mit `node -e "console.log(require('crypto').randomBytes(24).toString('hex'))"`.
- `npm run aufraeumen` läuft nicht automatisch. Bei Bedarf monatlich per Cron oder n8n einplanen.
- Wenn die Verwaltung über die Domain erreichbar sein soll: Der Nginx-Vorschlag (`docs/nginx-radar.conf.vorschlag`) erlaubt nur GET und HEAD. Für `/api/verwaltung/` müssten zusätzlich POST, PATCH und DELETE erlaubt werden, und `client_max_body_size 16k` muss für JSON-Anfragen bis 100 kB angehoben werden. Bis dahin funktioniert die Verwaltung nur lokal.
- `docs/datenschutz-betriebe.md` prüfen: Verantwortlichen eintragen, Informationspflicht nach Art. 14 DSGVO klären.
- Sicherungen des Servers enthalten die Verwaltungsdatei mit. Die Aufbewahrungsfrist der Sicherungen sollte zur Löschfrist passen.
- Die Oberfläche einmal im Browser durchklicken, weil das hier nicht möglich war.

## Fragen an Claude Desktop
- Sollen die Statusregeln strenger oder lockerer sein? Zum Beispiel könnte der Status nach einem eingetragenen Brief automatisch auf `angeschrieben` springen; im Moment wählt man ihn beim Kontakt von Hand.
- Soll der Serienbrief eine Zeile „z. Hd. Ansprechpartner“ bekommen? Im Moment enthält er bewusst nur Betriebsname und Anschrift.
