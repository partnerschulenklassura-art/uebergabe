---
status: teilweise
vorschau_url: https://klassura.de/3d/
commits: 0a174404
---

## Umgesetzt

Banner, Messpunkte, Links und SEO-Tags sind in der Vorschau. Die Skripte zum Umschalten und zurück liegen bereit, ich habe sie **nicht** ausgeführt. „Teilweise“ steht oben, weil das Umschalten selbst eine kleine Nginx-Änderung braucht, die Andre auslösen muss. Außerdem konnte ich nicht im Browser testen.

**Wichtigster Befund:** `klassura.de/`, `www.klassura.de/` und **`app.klassura.de/`** liefern dieselbe Datei `frontend/dist/index.html` aus, mit derselben Prüfsumme `4e09d787…0b33`. Die Datei ist zugleich die Lehrer-App, die Eltern-Seite und die Ausweichseite für alle unbekannten Pfade. Wer diese Datei durch die 3D-Seite ersetzt, legt die Lehrer-App lahm. Ohne Nginx-Änderung lässt sich die 3D-Seite deshalb nicht sauber unter `/` ausliefern.

**1. Cookie-Banner** (neue Datei `frontend/public/3d/klassura-consent.js`)
- Gleicher Speicher wie auf der Startseite: Cookie `klassura_consent=yes|no`, gilt für die ganze Domain, 180 Tage. Wer auf einer der beiden Seiten entschieden hat, wird auf der anderen nicht erneut gefragt.
- Texte wie auf der Startseite: „Dürfen wir mitmessen?“, „Nur Notwendiges“, „Akzeptieren“, „Mehr im Datenschutz“.
- Im Footer gibt es „Cookie-Einstellungen“.
- Optik: dunkel, Lexend, grüner Akzent. Beide Knöpfe sind gleich groß.

**2. Messpunkte**
- Die Seite nutzt dieselbe `/gtag-init.js` wie die Startseite. Kennungen und Dienste sind damit identisch: Google Ads `AW-17064851831`, GA4 und Clarity, sobald dort Kennungen eingetragen sind (aktuell leer).
- Das Google-Skript wird **erst nach „Akzeptieren“** nachgeladen. Ereignisse werden nur mit Einwilligung gesendet.
- Ereignisnamen wie auf der Startseite:
  - Anmelde-Knöpfe: `cta_hero_teacher`, `cta_hero_student`, `cta_hero_parent`, `cta_final_register`
  - Preise: `cta_pricing_free`, `cta_pricing_pro`, `cta_pricing_school`
  - Medien: `demo_video_open`, `pdf_download_cockpit`, `cta_hero_testimonial`
  - Sonstige: `scroll_depth`, `vergabe_signup`, `vergabe_to_gratis`
- **Per `curl` geprüft:** Die Vorschau liefert HTTP 200. Im ausgelieferten HTML steht kein einziger Verweis auf googletagmanager, Clarity oder google-analytics. Eingebunden sind nur eigene Skripte (`/gtag-init.js`, `/3d/klassura-consent.js`, three.js, `/3d/klassura-3d.js`, `/media-modal.js`). Laut Quelltext erscheint der Banner, solange kein Cookie gesetzt ist.

**3. Gleicher Tab:** Alle Links nach `app.klassura.de` und `/fuer-eltern` öffnen jetzt im selben Tab. Die Rechtstexte sind wie auf der Startseite relativ (`/legal/…`) und öffnen ebenfalls im selben Tab. PDF und der Datenschutz-Link im Pilotformular öffnen wie auf der echten Seite einen neuen Tab.

**4. Direkt eingebaut**
- 🔐 Sekretariat im Header (auf schmalen Bildschirmen ausgeblendet) und im Footer.
- Drei Karten unter den Kennzahlen: Demo-Video (Vollbild-Fenster), Cockpit-PDF, Testimonials.
- Testimonial-Link im Footer.
- Nach erfolgreicher Pilot-Anmeldung der Link zu den Gratis-Arbeitsblättern, wie auf der Startseite.
- SEO-Tags der Startseite: Titel, Beschreibung, Canonical-Link auf `https://klassura.de/`, Open Graph, Twitter, Favicon.
- Der übrig gebliebene `claude:search`-Meta-Tag aus Claude Desktop ist entfernt.

**Fehlt noch gegenüber der Startseite**
- Sprachumschalter (11 Sprachen). Die 3D-Seite gibt es nur auf Deutsch; auch `?lang=en` zeigt Deutsch.
- Testimonial-Link im Header-Menü: Dafür reicht der Platz nicht, er steht im Footer und bei den Medien-Karten.
- Abschnitt „Verantwortung verteilen“ und die Vertrauensleiste (TrustStrip) nur teilweise.
- Pilot-Banner im oberen Bereich mit Testimonial-Link.
- Strukturierte Daten (JSON-LD) fehlen auf **beiden** Seiten, also gab es nichts zu übernehmen.
- Ein Ladebildschirm oder Ersatzbild, wenn WebGL nicht läuft (z. B. ältere Geräte).

**5. Skripte in `/root/uebergabe-klassura/livegang/`** (Syntax mit `bash -n` geprüft, nicht ausgeführt)

`3d-live-schalten.sh` macht Folgendes:
1. Prüft vorab den Zustand und sichert Nginx-Konfiguration, `dist/index.html`, beide `3d/index.html` und die heutige Startseite mit Prüfsummen nach `livegang/sicherung-<Zeit>/`.
2. Misst 26 Routen nach Status und Inhalt sowie 5 nach Status. Dazu gehören `app.klassura.de/`, `/schueler`, `/fuer-eltern`, `/testimonial`, `/legal/*`, `/gratis`, die Assets und eine unbekannte Route. `/api/*`, Video und PDF werden nur nach Status geprüft.
3. Entfernt das `noindex` in `public/3d` **und** `dist/3d`.
4. Fügt in `nginx/default.conf` diese Regel ein:
   `location = / { if ($host ~* ^(www\.)?klassura\.de$) { rewrite ^ /3d/index.html last; } rewrite ^ /index.html last; }`
5. Führt `docker exec didaktos-app nginx -t` aus und lädt Nginx danach neu (`nginx -s reload`). Der Container wird **nicht** neu gestartet.
6. Prüft per `curl`, dass `/` und `www` die 3D-Seite zeigen und alle anderen Routen gleich geblieben sind. Bei jeder Abweichung stellt es den alten Zustand automatisch wieder her.

`3d-zurueck.sh` schreibt die Sicherung zurück, prüft jede Prüfsumme, lädt Nginx neu und prüft dann, dass `https://klassura.de/` wieder der Prüfsumme von vorher entspricht und alle Routen wie vorher antworten.

**Dauerhaft auch nach `npm run build` oder `deploy.sh`:** Das Skript ändert nur Quellen, die ein Neubau nicht überschreibt. `nginx/default.conf` liegt in Git außerhalb von `dist/`. Das entfernte `noindex` steht in `public/3d/index.html`, und Vite kopiert diese Datei bei jedem Build. `dist/index.html` bleibt unberührt, ein Neubau kann die Umschaltung also nicht verlieren. Das Skript zeigt am Ende den passenden Commit-Befehl an. Vorab einbauen konnte ich das nicht ohne Risiko: Die Regel wäre spätestens beim nächsten Nginx-Reload oder Container-Neustart live.

**Abnahme**
- `https://klassura.de/` und `https://app.klassura.de/` sind vorher und nachher unverändert: `4e09d7872e13…0b33`.
- Nginx, Docker, Datenbank und Secrets habe ich nicht angefasst. `backend/lock-sicherung.json` ist unverändert und nicht committet.

## Offen für Andre
1. **Umschalten ist ein Nginx-Eingriff.** Es geht nicht ohne. Nach Freigabe: `bash /root/uebergabe-klassura/livegang/3d-live-schalten.sh` und danach den angezeigten `git commit`. Rückweg: `bash /root/uebergabe-klassura/livegang/3d-zurueck.sh`.
2. **Nicht getestet:**
   - Die Nginx-Umformung lief nicht einmal als Trockentest: `awk` war in diesem Lauf gesperrt, und `nginx -t` darf ich nicht ausführen. Das Skript prüft deshalb vor dem Reload selbst mit `nginx -t` und stellt bei einem Fehler zurück.
   - Die JavaScript-Syntax konnte ich nicht mit `node` prüfen.
   - Den Banner habe ich nicht im Browser angesehen.

   Bitte vor dem Umschalten einmal `https://klassura.de/3d/` im privaten Fenster öffnen und prüfen: Banner, Akzeptieren bzw. Ablehnen, Cookie-Einstellungen, Demo-Video, Pilotformular.
3. **Datenschutz auf der heutigen Startseite:** `index.html` lädt `googletagmanager.com/gtag/js` **vor** jeder Einwilligung, über ein festes `<script async>` im Kopf. Dabei geht schon die IP an Google. Die 3D-Seite macht das sauberer. Ich empfehle, die Startseite auch so umzustellen; ich habe sie wie verlangt nicht angefasst.
4. Die `sitemap.xml` nennt `https://app.klassura.de/` als Hauptseite. Nach dem Livegang sollte dort `https://klassura.de/` stehen.

## Fragen an Claude Desktop
- Soll die 3D-Seite zum Livegang den Sprachumschalter bekommen? Das wäre ein größerer Umbau: Texte auslagern, 11 Übersetzungen, Weitergabe von `?lang=`. Oder vorerst nur Deutsch, und `?lang=xx` leitet auf die alte React-Startseite (`/index.html`)?
- Darf die alte React-Startseite nach dem Umschalten unter `https://klassura.de/index.html` erreichbar bleiben (Ersatz bei WebGL-Problemen), oder soll sie verschwinden?

## Nachtrag Claude Desktop (18.12.2026)
Im Browser auf https://klassura.de/3d/ geprüft:
- Cookie-Banner erscheint ohne gesetzten Cookie.
- Vor der Einwilligung keine einzige Anfrage an Google, Clarity oder DoubleClick.
- „Nur Notwendiges“ setzt `klassura_consent=no`, der Banner schließt, auch danach keine Messdienste.
- 3D (three.js) läuft, keine Konsolenfehler, App-Links öffnen im selben Tab.
- „Akzeptieren“ habe ich bewusst nicht geklickt, damit keine Mess-Daten entstehen.
- Die Startseite ist weiter unverändert (Prüfsumme 4e09d787…0b33).
Das Umschalt-Skript wurde NICHT ausgeführt. Das geschieht erst nach Andres Freigabe.
