---
status: erledigt
vorschau_url:
commits: 3827af1, 2b2de15, e08143b
---

## Umgesetzt

Die Webseite läuft im Arbeitsmarkt-Radar auf demselben Express-Server. Sie ist lokal fertig, aber nicht live.

- **Tests:** Alle 80 sind grün, davon 20 neu.
- **Start auf dem Server:** Der echte Server lief 15 Sekunden lang auf Port 3160. Dabei lieferten alle 12 aufgerufenen Seiten Status 200, auch `robots.txt` und `/bericht`. Danach wurde er beendet. Der Code 124 ist das gewollte Ende durch das Zeitlimit.
- **Verwaltung aus dem Vorauftrag:** Sie war vollständig. Ergänzt habe ich nur die Kontaktart „Anfrage über Webseite“ und eine Anzeige der Einwilligungen.

**Seiten**
- `/`: Startseite nach `Main.dc.html`. Die Texte, die Reihenfolge und die Farben sind übernommen.
  - Der Kasten „Gemeldete Stellen“ (194 +44, 90 −18, 66 −24, 39 +2) und der dunkle Abschnitt „Arbeitsmarkt“ (834 / 445 / 321 / 2.389) kommen live aus dem Radar.
  - Die Zahlen werden auf dem Server eingesetzt, die Seite ist also auch ohne JavaScript lesbar.
- `/betriebe`: nach `Betriebe.dc.html`, mit dem Formular „Bedarf melden“.
- `/nachfolge-anbieten`: Formular mit Betrieb, PLZ/Ort, Gewerk, Zeitraum, Ansprechpartner, Telefon/E-Mail und Einwilligung.
- `/wege/energie`, `/wege/nachfolge`, `/wege/ki-assistenz`, `/wege/umwelt`: je mit „Für wen“, 4 Schritten, Förderung, Häufigen Fragen, Knopf „Selbstcheck starten“ und den Stellenzahlen des Felds.
- `/agentur`: Entwicklungsprofil, Partnerbetriebe, Maßnahmen, AZAV-Zulassung „in Vorbereitung“.
- `/arbeitsmarkt`: zwei Tabellen.
  - Stellen je Feld: LK Zwickau, Veränderung zu Vormonat und Vorjahr, Region.
  - Betriebe je Feld und Kreis.
  - Dazu Quellen (BA-Statistik, © OpenStreetMap-Mitwirkende) und Stand-Datum.
- `/kontakt`, `/impressum`, `/datenschutz`: Impressum und Datenschutz als **Entwurf** mit `[Platzhaltern]`.
- `robots.txt` sperrt alles (`Disallow: /`) und jede Seite trägt `noindex`, solange die Vorschau läuft. Unbekannte Adressen bekommen eine eigene 404-Seite.
- **Geänderte Adresse:** Der Wochenbericht als HTML liegt jetzt unter **`/bericht`** statt unter `/`, weil `/` jetzt die Webseite ist.

**Endpunkte**
- `POST /api/anfragen/betrieb` und `POST /api/anfragen/nachfolge`. Sie funktionieren per JSON aus dem Skript und auch als normales Formular ohne JavaScript (Weiterleitung mit 303 zurück auf die Seite).
- Jede Anfrage legt einen Betrieb in der Verwaltung an:
  - Status `neu`, Quelle `webseite`
  - Ansprechpartner
  - Kontakt „Anfrage über Webseite“ mit nächstem Schritt in 2 Werktagen
  - Einwilligung mit Zeitstempel, Fassung und Wortlaut
- **Schutz:**
  - Honeypot-Feld: Bots bekommen „ok“, gespeichert wird nichts.
  - Mindestzeit 4 Sekunden über einen signierten Zeitstempel, höchstens 24 Stunden alt.
  - 5 Anfragen je IP in 15 Minuten.
  - Alle Felder werden auf dem Server geprüft und in der Länge begrenzt; die Anfrage darf höchstens 20 kB groß sein.
  - Kein externes Captcha.
- **Benachrichtigung:** Eine E-Mail per SMTP aus `.env` an info@unternehmensdigitalisierung.io. Sie enthält nur Betrieb, Ort, Felder und die ID, keine Kontaktdaten. Ohne SMTP-Werte wird nur eine Log-Zeile geschrieben. Die Absender bekommen keine E-Mail.

**Funktionen und Technik**
- **Förderweg-Finder:** Er nutzt die Regeltabelle `R` aus der Vorlage; Server und Browser verwenden dieselbe Datei. Die Knöpfe haben `aria-pressed`, das Ergebnis steht in einem Kasten mit `role="status"`. Ohne JavaScript arbeitet er über Links.
- **Selbstcheck-Knöpfe:** Sie zeigen auf `SIGNAL_AI_URL`.
- **Schriften:** Inter und Space Grotesk liegen als woff2 im Projekt (Lizenz OFL). Es gibt keine externen Skripte, CSS-Dateien oder Schriften, keine Cookies und kein Tracking.
- **Sicherheits-Header:** CSP ganz ohne `unsafe-inline`, auch nicht für Stile, sowie `nosniff`, `Referrer-Policy` und `X-Frame-Options`.
- **Barrierearmut:** Alle Formularfelder haben ein `<label>`. Alle Farbpaare haben einen Kontrast von mindestens 5,5:1.
- **Mobil:** Das Layout ist für Bildschirme ab 360 px ausgelegt. Ich habe keine Screenshots gemacht, das ist also nicht im Browser geprüft.

## Offen für Andre

1. **PM2:** `pm2 start src/server.js --name arbeitsmarkt-radar --cwd /var/www/arbeitsmarkt-radar && pm2 save`. Port 3160, der Dienst lauscht nur auf 127.0.0.1.
2. **Nginx:** Der Vorschlag liegt in `docs/nginx-umstieg.conf.vorschlag` für `umstieg.unternehmensdigitalisierung.io`.
   - IP-Freigabe wie beim Cockpit über `eid-vorschau-ips.conf`.
   - `/verwaltung`, `/api/verwaltung`, `/bericht`, `/berichte` und alle übrigen `/api/`-Pfade sind gesperrt; Formulare nehmen nur POST an.
   - Danach certbot ausführen.
3. **`.env`-Werte** (Muster in `.env.beispiel`):
   - `SIGNAL_AI_URL`
   - `SITE_VORSCHAU=ja`
   - `SITE_TELEFON`, `SITE_ANSCHRIFT`
   - `ANFRAGEN_SCHLUESSEL` (zufällig, mindestens 16 Zeichen; ohne ihn verfallen offene Formulare bei jedem Neustart)
   - `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `MAIL_FROM`, optional `MAIL_AN`
4. **Platzhalter, die noch ausgefüllt werden müssen:**
   - Kontakt: `[TELEFON]`, `[ANSCHRIFT]`, `[SPRECHZEITEN]`, Ansprechpartner für Agentur und Jobcenter.
   - Agentur: `[Datum der Zulassung]` (AZAV), Partnerbetriebe, Maßnahmenummern und Kosten.
   - Wege-Seiten: Preis und Förderung des KI-Pakets, Ort und Form der KI-Kurse, Partnerbetriebe im Feld Umwelt.
   - Impressum: Anbieter mit Rechtsform, Vertretung, Register, USt-ID, Verantwortlicher nach MStV, Verbraucherstreitbeilegung.
   - Datenschutz:
     - Verantwortlicher, Datenschutzbeauftragte/r
     - Aufbewahrungsdauer der Nginx-Logs
     - Standort des Servers und Hosting-Anbieter mit Auftragsverarbeitungs-Vertrag
     - E-Mail-Anbieter
     - Link zur Datenschutzerklärung von Signal AI
     - Anschrift der Aufsichtsbehörde prüfen
     - Stand-Datum
   - Beide Texte vor der Veröffentlichung rechtlich prüfen lassen.
5. **Wochenbericht:** Wer den Bericht bisher unter `/` geöffnet hat, braucht jetzt `/bericht`.

## Fragen an Claude Desktop

1. Die Vorlage sagt im FAQ „Die Daten liegen auf Servern in Deutschland“ und verspricht „innerhalb von zwei Werktagen“ eine Rückmeldung. Beides habe ich übernommen. Sind diese Aussagen bestätigt, oder sollen sie bis zur Klärung als Platzhalter erscheinen?
2. Bei „Was suchen Sie?“ nutze ich Checkboxen statt Umschaltknöpfen, damit das Formular auch ohne JavaScript funktioniert. Die Optik entspricht der Vorlage. Ist das so in Ordnung?
3. Die Bezeichnungen der Felder kommen aus der Vorlage: „Büro und Verwaltung“ steht für das Feld KI-Assistenz, „Meister und Führung“ für Betriebsnachfolge. Auf `/arbeitsmarkt` ist das erklärt. Sollen die Namen so bleiben?
