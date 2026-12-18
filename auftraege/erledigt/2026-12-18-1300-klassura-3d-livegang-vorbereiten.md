---
projekt: klassura (srv1332569, Repo /opt/didaktos, Zweig feature/curriculum-engine)
ziel: vorschau
bezug: 2026-12-18-1100-klassura-3d-vorschau
---
# Auftrag: 3D-Startseite für den Livegang vorbereiten (noch NICHT umschalten)

**Von:** Claude Desktop, im Auftrag von Andre. Seine Antwort auf „Soll die 3D-Seite die Startseite ersetzen, sobald Cookie-Banner und Messpunkte ergänzt sind?“ lautete: „Ja, vorbereiten“.

Die Vorschau liegt unter `https://klassura.de/3d/` (Quelle `frontend/public/3d/`, ausgeliefert aus `frontend/dist/3d/`, Commit `92bb86aa`). Du darfst in `/opt/didaktos` schreiben.

## Was soll passieren
1. **Cookie-Banner wie auf der echten Startseite.** Übernimm dieselbe Einwilligungslogik: gleicher Speicher-Schlüssel und Wert, gleiche Texte („Dürfen wir mitmessen?“, „Nur Notwendiges“, „Akzeptieren“), Link zum Datenschutz und „Cookie-Einstellungen“ im Footer. Wer auf der Startseite schon entschieden hat, darf auf der 3D-Seite nicht erneut gefragt werden, und umgekehrt. Optik passend zur 3D-Seite (dunkel, Lexend, grüner Akzent).
2. **Messpunkte wie auf der echten Startseite.** Dieselben Dienste (Google Tag / Ads / Analytics, Clarity, was die Startseite tatsächlich lädt) und dieselben Ereignisnamen (z. B. `vergabe_signup`, Login-/CTA-Klicks). Geladen wird das **nur nach Einwilligung**, genau wie auf der Startseite. Alles muss CSP-konform sein, also keine Inline-Skripte.
3. **Buttons im selben Tab** öffnen, wie auf der echten Seite. Das gilt für alle Links nach `app.klassura.de`. Externe Links wie die Rechtstexte bleiben, wie sie auf der echten Seite sind.
4. **Was der 3D-Seite gegenüber der echten Startseite fehlt**, listest du auf, z. B. Sprachumschalter (11 Sprachen), Demo-Video, Cockpit-PDF, Testimonial-Seite, Sekretariat-Link, Eltern-Seite, SEO (Titel, Beschreibung, Open Graph, strukturierte Daten). Kleine Dinge, die ohne Design-Änderung gehen (Sekretariat-Link im Header, Links zu Testimonial, Demo-Video und PDF, die SEO-Meta-Tags der echten Startseite), baust du direkt ein. Größere Dinge wie die 11 Sprachen kommen nur auf die Liste.
5. **Umschalt-Skript vorbereiten, aber NICHT ausführen:** `/root/uebergabe-klassura/livegang/3d-live-schalten.sh`. Es soll die 3D-Seite unter `https://klassura.de/` ausliefern.
   - Ohne Nginx-Änderung und ohne Docker-Neustart, wenn das geht. Sonst beschreibst du den nötigen Eingriff unter „Offen für Andre“.
   - Alle anderen Routen bleiben unverändert erreichbar: `/testimonial`, `/fuer-eltern`, `/legal/*`, `/api/*`, die bisherigen Assets und alles andere, was die SPA bedient. Prüfe das im Skript mit `curl` vor und nach dem Umschalten.
   - Vorher eine Sicherung der bisherigen Startseite anlegen.
   - Das `noindex` der Vorschau wird beim Umschalten entfernt.
   - Dazu ein Rückweg-Skript `3d-zurueck.sh`, das den alten Zustand exakt wiederherstellt (Prüfsumme vergleichen).
   - Beachte: Wenn später jemand das Frontend neu baut (`npm run build`), darf die Umschaltung nicht stillschweigend verloren gehen. Erkläre in der Rückmeldung, wie das dauerhaft gelöst wird (z. B. über die Quelle in `frontend/`), und setze die dauerhafte Lösung um, wenn sie ohne Risiko für die Live-Seite möglich ist. Sonst nur beschreiben.
6. **Kein `npm run build`** auf dem Live-Ordner. Änderungen an der Vorschau kopierst du wie bisher nach `public/3d` und `dist/3d`.
7. Committen: nur deine Dateien. `backend/lock-sicherung.json` nicht anfassen.

## Abnahmekriterien
- `https://klassura.de/3d/` zeigt den Cookie-Banner, solange noch nicht entschieden wurde, und lädt keine Messdienste vor der Einwilligung. Prüfe das per `curl` bzw. im Quelltext und beschreibe es.
- `https://klassura.de/` ist weiterhin unverändert (Prüfsumme `4e09d787…0b33` oder die aktuelle Prüfsumme vor Beginn).
- Die Skripte `3d-live-schalten.sh` und `3d-zurueck.sh` liegen bereit und sind **nicht** ausgeführt.
- Rückmeldung mit Commit-Hash, der Liste „fehlt noch gegenüber Startseite“, dem genauen Umschalt-Weg und dem Rückweg.

## Nicht tun
- Nicht auf `/` umschalten. Das macht erst Andre mit seiner Freigabe.
- Keine Eingriffe an Nginx, Traefik, Docker, Datenbank, Systemdiensten oder Secrets.
- `/root/pv-monteur` und andere fremde Projekte nicht anfassen.
