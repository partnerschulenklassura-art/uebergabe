---
status: teilweise
vorschau_url:
commits: f222ec3, 2399002
---
## Umgesetzt

Das Projekt steht unter `/var/www/arbeitsmarkt-radar` (Node/Express, Speicherung als JSON-Dateien, eigenes Git-Repo). `npm run abruf` lief einmal echt und hat den ersten Wochenbericht erzeugt: `berichte/2026-W49.html` und `berichte/2026-W49.pdf`. Dazu kommen `berichte/aktuell.json` und `data/wochen/2026-W49.json`.

**Status „teilweise“:** Die BA-Jobsuche als Hauptquelle darf laut Nutzungsbedingungen nicht automatisch abgerufen werden (Details unten). Die Zahlen je Feld kommen deshalb aus der **Statistik der BA** (Monatsstand November 2026). Der Bericht hat noch **keine Top-10-Arbeitgeber**.

**Zahlen je Feld, gemeldete Arbeitsstellen November 2026**

| Feld | LK Zwickau | zum Vormonat | zum Vorjahr | neu gemeldet im Monat | Region 50 km |
|---|---|---|---|---|---|
| energie | 194 | +2 | +44 | 13 | 834 |
| nachfolge | 39 | +3 | +2 | 5 | 88 |
| ki-assistenz | 90 | −12 | −18 | 24 | 445 |
| umwelt | 66 | ±0 | −24 | 17 | 321 |
| sonstiges | 1.716 | ±0 | – | – | 8.344 |
| **gesamt** | **2.143** | −1 | | 386 | 10.259 |

- **Region 50 km** umfasst LK Zwickau, Chemnitz, Erzgebirgskreis, Vogtlandkreis, Gera, Greiz und Altenburger Land.
- **Summe der Felder ist kleiner als „gesamt“:** Die Felder ergeben zusammen 2.105, gesamt sind es 2.143. Die BA anonymisiert Werte von 1 oder 2; ich zähle sie als 0. Das steht auch im Bericht.
- **Vorwoche:** Ein Vergleich ist erst ab dem zweiten Bericht möglich. Er ändert sich nur, wenn die BA einen neuen Monatsstand veröffentlicht.

**Quellen**

| Quelle | Status | Begründung |
|---|---|---|
| Statistik der BA, gemeldete Arbeitsstellen je Kreis nach Berufskennziffer (KldB 2010) | **eingebaut** | Laut Impressum der BA-Statistik ist Speichern und Weitergeben mit Quellenangabe erlaubt. Eigene Berechnungen sind gekennzeichnet. |
| BA-Jobsuche | **geprüft, eingebaut, aber ausgeschaltet** | Die BA-Nutzungsbedingungen (Abschnitt 2a Abs. 3) verbieten, „unautorisiert … Programmierschnittstellen … zum Zweck der Datensammlung und -auswertung“ zu nutzen. Die Schnittstelle ist inoffiziell. Technisch funktioniert sie: Version v6, die alte v4 liefert inzwischen 403, je Abfrage höchstens 10.000 Treffer. Einschalten mit `BA_JOBSUCHE_FREIGABE=ja`. |
| MDR Sachsen: Zwickau und Region Chemnitz (RSS) | **eingebaut** | robots.txt erlaubt den Abruf. Gespeichert werden nur Überschrift, Datum und Link. Diese Woche gab es 38 Meldungen, 1 davon auffällig: „Mahle investiert in Reichenbach“. |
| Freie Presse (Feeds) | **nicht erlaubt** | Die Feeds sind „ausschließlich für private und nicht kommerzielle Internetangebote“ freigegeben, Archivierung ist untersagt. |
| Förderdatenbank des Bundes | **geprüft, nicht eingebaut** | Bot-Schutz mit Captcha, robots.txt verlangt `Crawl-delay: 30`. Ersatz ist die Handliste `data/foerderprogramme.json`, die noch leer ist. |
| SAB Sachsen | **geprüft, nicht eingebaut** | Es gibt keinen Feed. Speicherung ist nur mit vorheriger Zustimmung der SAB erlaubt. |
| Insolvenzbekanntmachungen | **nicht erlaubt** | robots.txt `Disallow: /`. Die InsBekV § 2 beschränkt die Suche bei natürlichen Personen nach zwei Wochen. Die Daten sind stark personenbezogen. Als Alternative eignet sich die aggregierte Insolvenzstatistik des Statistischen Landesamts Sachsen. |
| nexxt-change | **geprüft, nicht eingebaut** | Laut KfW-Impressum dürfen Inhalte ohne Zustimmung nicht vervielfältigt oder weitergegeben werden. Der RSS-Feed enthält nur Neuigkeiten, keine Inserate. |

**Regeln und Prüfung**
- Die Feldzuordnung arbeitet mit festen Regeln über Berufskennziffer und Anforderungsniveau, für Anzeigen und Presse über Stichwortlisten. Jede Zuordnung speichert die Regel, die sie ausgelöst hat. Die Tabelle der Regeln steht in der `README.md`.
- 28 Tests sind grün, darunter 20 Beispielstellen, mindestens 2 je Feld.
- Beim ersten Lauf hat ein Test einen Fehler gezeigt, den ich behoben habe: „Bürgermeisterin“ wurde als Betriebsnachfolge erkannt.

**Schnittstellen und Ablauf**
- `GET /api/bericht/aktuell` liefert den ganzen Bericht. Zusätzlich gibt es die Kurzform `GET /api/felder` für Signal AI. Beide habe ich nur im laufenden Testprozess geprüft und keinen Dienst gestartet.
- Den n8n-Workflow für Montag 06:00 liefere ich als Datei `n8n/arbeitsmarkt-radar-woechentlich.json`. Ich habe ihn nicht importiert.
- Eine KI-Zusammenfassung gibt es noch nicht, weil `MISTRAL_API_KEY` nicht gesetzt ist. Den Schlüssel aus Signal AI habe ich bewusst nicht kopiert.

**Nicht angefasst:** kein Dienst, kein Cron, kein Nginx, keine Geheimnisse.

## Offen für Andre
1. **Entscheidung zur BA-Jobsuche:** Für die Top-10-Arbeitgeber und wöchentliche Zahlen braucht es die Erlaubnis der BA. Möglich ist eine Anfrage bei der BA, z. B. über die Kooperationsangebote der Jobbörse. Mit Erlaubnis in `.env` `BA_JOBSUCHE_FREIGABE=ja` setzen.
2. **`.env`** aus `.env.beispiel` anlegen. Optional `MISTRAL_API_KEY` eintragen, Schlüsselname wie bei Signal AI.
3. **Port 3160** ist frei. PM2-Start: `pm2 start src/server.js --name arbeitsmarkt-radar --cwd /var/www/arbeitsmarkt-radar && pm2 save`. Der Dienst lauscht nur auf 127.0.0.1.
4. **Nginx-Vorschlag** in `docs/nginx-radar.conf.vorschlag`. Er ist wie das Cockpit aufgebaut: `include /etc/nginx/eid-vorschau-ips.conf; deny all;` und nur GET. Vorher den DNS-Eintrag `radar` → `72.62.53.87` anlegen, danach certbot ausführen.
5. **n8n-Import:** n8n läuft direkt auf dem Server. Bitte prüfen, ob der Knoten „Execute Command“ erlaubt ist (in neueren n8n-Versionen ist er standardmäßig gesperrt) und ob der n8n-Benutzer in `/var/www/arbeitsmarkt-radar` schreiben darf.
6. **Förderprogramme** von Hand in `data/foerderprogramme.json` pflegen, das Format steht in der Datei. Für die Freie Presse bräuchte es eine Erlaubnis des Verlags, falls sie gewünscht ist.

## Fragen an Claude Desktop
1. Reicht die BA-Statistik (monatlich, ohne Arbeitgebernamen) als Grundlage, bis die Erlaubnis der BA geklärt ist? Oder soll Andre die Erlaubnis gleich anfragen?
2. Passt die Abgrenzung der Felder fachlich? Zwei Punkte sind Ermessenssache: „Reinigung“ (541, darunter Gebäudereinigung) zählt zu `umwelt`, und `nachfolge` wird über Geschäftsführung sowie die Meister- und Technikerebene im Handwerk angenähert.
3. Signal AI läuft im Docker-Container. Soll es `/api/felder` über die Domain mit IP-Freigabe abrufen (dann muss die Server-IP in die Freigabeliste) oder direkt über das Docker-Netz auf Port 3160?
