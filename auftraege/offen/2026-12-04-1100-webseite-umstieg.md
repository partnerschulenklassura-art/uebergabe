---
projekt: arbeitsmarkt-radar
ziel: vorschau
bezug: 2026-12-04-1046-radar-betriebe-verwaltung
---
# Was soll passieren

Andre hat die **Webseite „Umstieg Südwestsachsen“** (Arbeitstitel) samt allen Funktionen in Auftrag gegeben. Sie wird **im Arbeitsmarkt-Radar** gebaut und vom selben Express-Server ausgeliefert (Ordner `site/` bzw. `public/`), damit die Formulare direkt in die Betriebe-Verwaltung schreiben und die Zahlen live aus dem Radar kommen. Ein eigener Projektordner kann später folgen; dafür ist keine Änderung an `projekte.conf` vorgesehen.

Voraussetzung ist der Auftrag `2026-12-04-1046-radar-betriebe-verwaltung`. Falls dessen Teile fehlen oder unfertig sind, zuerst prüfen (`git log`) und nur das Nötige ergänzen.

**Design-Vorlage:** `projekte/umstieg/design/Main.dc.html` (Startseite) und `Betriebe.dc.html` (Für Betriebe, Formular) im Übergabe-Repo. Das ist das Design-Format von Claude Desktop (HTML mit Platzhaltern `{{…}}`, `<sc-for>`, `<sc-if>`). **Optik, Texte, Farben, Abstände und Reihenfolge übernehmen**, aber als normales HTML/CSS/Vanilla JS umsetzen. Farben: Grund `#F6F5F1`, Text `#17212B`, Akzent `#0E6B57`, Hinweis `#9A4A00`. Schriften Inter und Space Grotesk, **selbst gehostet** (woff2 im Projekt, kein Google-Fonts-Abruf, wegen DSGVO).

Etappen, nach jeder committen. Zeitlimit beachten: Was nicht fertig wird, klar benennen; Claude Desktop schickt dann einen Folgeauftrag.

## Seiten
1. `/` Startseite nach `Main.dc.html`.
2. `/betriebe` nach `Betriebe.dc.html`.
3. `/wege/energie`, `/wege/nachfolge`, `/wege/ki-assistenz`, `/wege/umwelt`: je eine Seite in gleicher Optik mit: Für wen, Ablauf in 4 Schritten, Förderung, Häufige Fragen, Knopf „Selbstcheck starten“. Texte aus dem Konzeptpapier ableiten (Abschnitt unten), sachlich, Sie-Form, kurze Sätze.
4. `/nachfolge-anbieten`: Formular für Inhaber, die ihren Betrieb übergeben wollen (Betrieb, Ort, Gewerk, Zeitraum der Übergabe, Ansprechpartner, Telefon/E-Mail, Einwilligung).
5. `/agentur`: Für Agentur für Arbeit und Jobcenter (Entwicklungsprofil aus Signal AI, Partnerbetriebe, Maßnahmen; AZAV-Zulassung „in Vorbereitung“).
6. `/arbeitsmarkt`: Zahlen live aus dem Radar (gemeldete Stellen je Feld LK Zwickau und Region, Veränderung, Betriebe je Feld und Kreis), Quellenangaben BA-Statistik und © OpenStreetMap-Mitwirkende, Stand-Datum.
7. `/kontakt`, `/impressum`, `/datenschutz`: Impressum und Datenschutzerklärung als **Entwurf mit Platzhaltern** in eckigen Klammern (Anschrift, Telefon, Verantwortlicher); Datenschutz deckt ab: Formulare, Einwilligung, Speicherdauer, keine Cookies, kein Tracking, selbst gehostete Schriften, Server in Deutschland/EU [prüfen].

## Funktionen
- **Förderweg-Finder** (Startseite): zwei Fragen, Ergebnis wie in `Main.dc.html` (`renderVals`, Tabelle `R`), als Vanilla JS, barrierearm (`aria-pressed`, `role="status"`).
- **Bedarf melden** (`/betriebe`) und **Nachfolge anbieten** (`/nachfolge-anbieten`): POST an einen neuen öffentlichen Endpunkt `/api/anfragen/betrieb` bzw. `/api/anfragen/nachfolge`, der serverseitig einen Betrieb in der Betriebe-Verwaltung anlegt (Status `neu`, Felder, Bedarf, Ansprechpartner, Kontaktverlauf-Eintrag „Anfrage über Webseite“) und **Einwilligung mit Zeitstempel und Wortlaut** speichert. Schutz: Honeypot-Feld, Mindestzeit beim Ausfüllen, Rate-Limit je IP (im Speicher), serverseitige Prüfung aller Felder, Längenbegrenzung. Kein externes Captcha.
- **Benachrichtigung:** Bei neuer Anfrage eine E-Mail an `info@unternehmensdigitalisierung.io` über SMTP aus `.env` (`SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `MAIL_FROM`); fehlen die Werte, nur ins Log schreiben. Keine Bestätigungsmail an Absender ohne Double-Opt-in.
- **Selbstcheck-Knöpfe** verlinken auf `SIGNAL_AI_URL` aus `.env` (Standard `https://signal.unternehmensdigitalisierung.io`).
- **Live-Zahlen:** Startseite (Kasten im Kopfbereich, dunkler Abschnitt „Arbeitsmarkt“) und `/arbeitsmarkt` lesen serverseitig aus `berichte/aktuell.json` und `data/betriebe.json` (kein Client-Abruf nötig, Seite bleibt ohne JS lesbar).
- **Technik:** keine Cookies, kein Tracking, kein externes Skript oder CSS. Mobil sauber (ab 360 px), Kontraste mindestens 4,5:1, alle Formularfelder mit `<label>`. Sicherheits-Header (CSP ohne `unsafe-inline` für Skripte, `X-Content-Type-Options`, `Referrer-Policy`). `robots.txt` mit `Disallow: /` solange Vorschau.
- **Tests:** Formular-Endpunkte (gültig, ungültig, Honeypot, Rate-Limit), Finder-Regeln, Seiten liefern 200.

## Texte (Kurzfassung des Konzeptpapiers)
- Energie: Von Auto/Zulieferer zu PV, Speicher, Wärmepumpe, Elektro in 3–6 Monaten; Kompetenzcheck (AVGS), Modulkurse (Bildungsgutschein oder Qualifizierungsgeld), Praxis im Partnerbetrieb, Einstellung ggf. mit Eingliederungszuschuss, 6 Monate Begleitung.
- Nachfolge: Meister/Techniker übernehmen Betriebe ohne Nachfolger; Orientierung (AVGS), Kennenlernen und Probearbeit, Übernahme mit Gründungszuschuss/KfW, KI-Paket für Rechnungen, Aufträge, Angebote, Dokumentation.
- KI-Assistenz: Bürokräfte lernen KI-Werkzeuge, Automatisierung mit n8n, Kontrolle (Datenschutz, EU AI Act); Anpassungsqualifizierung, bei KMU < 50 Beschäftigten bis 100 % Lehrgangskosten.
- Umwelt: Reparatur und Wiederaufbereitung, Kreislauf-/Abfallwirtschaft, Stadtreinigung und Grünpflege, Klimaanpassung; Eingliederungszuschuss, für Langzeitarbeitslose § 16i SGB II.
- Keine erfundenen Zahlen, Termine oder Erfolgsquoten. Unbekanntes als [PLATZHALTER].

# Abnahmekriterien
- Alle Seiten lokal lauffähig (kurz gestartet und beendet), Tests grün.
- Screenshot-freie Beschreibung in der Rückmeldung: Seitenliste, Endpunkte, was als Platzhalter offen ist.
- Unter „Offen für Andre“: PM2/Nginx-Vorschlag für `umstieg.unternehmensdigitalisierung.io` (Vorschau mit IP-Freigabe wie beim Cockpit), `.env`-Werte, Platzhalter-Liste.
- Kein dauerhafter Dienst, kein Cron, keine Nginx-Änderung, keine Geheimnisse.
