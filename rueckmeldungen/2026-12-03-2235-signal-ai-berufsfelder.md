---
status: erledigt
vorschau_url:
commits: 9f9132c, 7f95ba7
---
## Umgesetzt

Signal AI schlägt jetzt nach festen Regeln ohne KI zwei passende Berufsfelder vor, jeweils mit Förderweg. Die Arbeit liegt auf dem Zweig `berufsfelder` in 2 Commits. Ich habe nur meine eigenen Dateien gezielt hinzugefügt. Andres `prisma/schema.prisma` und `docker-compose.override.yml` habe ich nicht verändert, ihre Diff-Statistik ist wie vorher.

**Prüfung:**
- 16 Unit-Tests grün (`npm run test:unit`).
- `tsc --noEmit` und `npm run build` grün.
- Den Prisma-Client für den Build habe ich aus dem **committeten** Schema erzeugt, nicht aus Andres Arbeitskopie. Dafür habe ich die fehlenden `node_modules` installiert.

**Ohne Schemaänderung:**
- Die Fragen stehen in `prisma/seed/berufsfeld-fragen.ts`. Der Seed schreibt sie in die vorhandene Tabelle `questions`.
- Die Berufsfelder werden bei jedem Abruf aus den vorhandenen Tabellen (`assessment_answers`, `assessment_profiles`, `user_profiles`) neu berechnet. Gespeichert wird nichts.
- Block 7 wird nur angezeigt, wenn seine Fragen in der Datenbank stehen. Bis zum Seed endet der Fragebogen wie bisher nach Block 6.

**Anzeige und PDF:**
- Ergebnisseite und PDF haben den Abschnitt „Passende Berufsfelder in der Region“. Er zeigt Feld 1 und 2 mit bis zu 3 Gründen und einem Förderweg-Vorschlag. Im PDF steht er als Abschnitt 5 nach der Maßnahmen-Empfehlung.
- Wenn weniger als 3 der neuen Fragen beantwortet sind, wird der Abschnitt nicht angezeigt. Das betrifft auch alle bisherigen Analysen.

### Neue Fragen (Block 7 „Beruf und Praxis“, Du-Form)
| Nr. | Frage | Antwort |
|---|---|---|
| Q51 | In welchem Bereich hast du zuletzt oder am längsten gearbeitet? | Auswahl: Handwerk, Technik oder Kfz · Elektrik, Instandhaltung oder Produktion · Büro, Verwaltung oder Buchhaltung · Empfang, Kundenservice oder Disposition · Lager, Logistik oder Transport · Handel, Pflege, Gastronomie oder anderes · Noch keine feste Tätigkeit |
| Q52 | Welche Verantwortung hattest du in deiner Arbeit bisher? | Auswahl: Ausführend im Team · Fachkraft mit eigener Verantwortung · Meister/in oder Techniker/in · Führung von Mitarbeitenden · Eigener Betrieb (früher oder heute) · Trifft nicht zu |
| Q53 | Wie gern arbeitest du mit deinen Händen – zum Beispiel etwas bauen, montieren oder reparieren? | 1 = gar nicht gern, 5 = sehr gern |
| Q54 | Wie sicher fühlst du dich am Computer – zum Beispiel mit E-Mails, Tabellen oder Programmen? | 1 = sehr unsicher, 5 = sehr sicher |
| Q55 | Wie neugierig bist du auf neue Technik – zum Beispiel Solaranlagen, Wärmepumpen oder KI-Programme? | 1 = gar nicht, 5 = sehr neugierig |
| Q56 | Wie sehr reizt dich der Gedanke, einen eigenen Betrieb zu gründen oder zu übernehmen? | 1 = gar nicht, 5 = sehr stark |
| Q57 | Wie gut kannst du körperlich anstrengende Arbeit leisten – zum Beispiel heben, tragen oder auf einer Leiter stehen? | 1 = kaum, 5 = sehr gut |
| Q58 | Wie gern arbeitest du draußen – auch bei Wind und Wetter? | 1 = gar nicht gern, 5 = sehr gern |

### Zuordnungsregeln (`src/services/berufsfelder/regeln.ts`)
**So wird gerechnet:**
1. Jede Skalenantwort wird auf 0–100 umgerechnet (1 → 0, 5 → 100). Eine unbeantwortete Frage zählt als neutral (50).
2. Daraus entsteht je Feld ein gewichteter Mittelwert.
3. Dazu kommen Zuschläge für Herkunft (Q51) und Verantwortung (Q52) sowie Zusatzregeln.
4. Die Hauptbremse führt zu Abzügen.
5. Bei Gleichstand kommt das Feld mit der kleineren Einstiegshürde zuerst.

| Feld | Hürde | Gewichte der Skalen | Zuschläge | Abzüge |
|---|---|---|---|---|
| Energie-Handwerk | 3 | Hand 35 %, Technik 25 %, Belastbarkeit 25 %, draußen 15 % | Q51 Handwerk/Kfz +25, Elektrik/Produktion +25, Logistik +5; Q52 Meister +10, Fachkraft +5 | Belastbarkeit 1–2: −15 |
| Betriebsnachfolge | 4 | Selbstständigkeit 60 %, Hand 20 %, Technik 10 %, Computer 10 % | Q51 Handwerk/Elektrik +10; Q52 Meister +25, eigener Betrieb +25, Führung +20, Fachkraft +10 | Selbstständigkeit 1–2: −20 |
| KI-Assistenz | 2 | Computer 50 %, Technik 50 % | Q51 Büro +25, Empfang/Disposition +25, Handel/anderes +5; Q52 Fachkraft +5 | Computer 1–2: −15 |
| Umwelt-/Stadtdienste | 1 | draußen 40 %, Belastbarkeit 30 %, Hand 30 % | Q51 Logistik +25, keine feste Tätigkeit +20, Elektrik/Produktion +10, Handel/anderes +10; Q43 „Natur oder Umwelt schützen“ +10; kein Berufsabschluss +10 | Belastbarkeit 1–2: −10 |

| Hauptbremse | Abzug je Hürdenstufe über 1 | Zusätzlich bei Nachfolge |
|---|---|---|
| Erschöpfung | 8 (Umwelt 0, KI −8, Energie −16, Nachfolge −24) | – |
| Angst vor falschem Schritt | 4 | −15 |
| Selbstzweifel | 4 | −10 |
| Sicherheitsbindung | 0 | −20 |
| Fremderwartungsdruck, fehlende Richtung | 0 | – |

| Feld | Förderweg (Vorschlag) |
|---|---|
| Energie | Bildungsgutschein. Bei Angestellten Qualifizierungsgeld. Bei Erschöpfung, Angst oder Selbstzweifel zuerst AVGS. |
| Nachfolge | Gründungszuschuss plus AVGS-Coaching. Bei Sicherheitsbindung, Angst, Selbstzweifel oder Erschöpfung stattdessen Eingliederungszuschuss (erst angestellt im Übergabebetrieb). |
| KI-Assistenz | Bildungsgutschein. Bei Angestellten Qualifizierungsgeld. Bei Unsicherheit zuerst AVGS. |
| Umwelt | Eingliederungszuschuss. Ohne Berufsabschluss oder bei Erschöpfung zusätzlich § 16i SGB II als Option. |

**Getestete Beispielpersonen (9):**
- Kfz-Mechatroniker → Energie
- Elektriker, angestellt → Energie mit Qualifizierungsgeld
- Tischlermeister → Nachfolge mit Gründungszuschuss
- Industriemeister mit Führung → Nachfolge
- Buchhalterin → KI-Assistenz
- Disponent mit Selbstzweifeln → KI-Assistenz mit AVGS
- Lagerhelfer ohne Abschluss → Umwelt mit § 16i
- Produktionshelfer mit Erschöpfung → Umwelt vor Energie (ohne Erschöpfung läge Energie vorn)
- Quereinsteiger → Umwelt

## Offen für Andre
1. **Wichtig vor dem Neubau:** `docker-entrypoint.sh` führt beim Start `prisma db push` aus, und das Dockerfile kopiert per `COPY . .` den ganzen Arbeitsbaum. Ein Neubau aus `/opt/signal-ai` würde also deine nicht committete `schema.prisma` mitnehmen und in die Datenbank schreiben. Bitte deine Schemaprüfung vorher abschließen oder bis dahin aus einem sauberen Checkout bauen.
2. Neubau und Start (nach Prüfung des Zweigs): `cd /opt/signal-ai && git checkout berufsfelder && docker compose build app && docker compose up -d app`
3. Fragen Q51–Q58 einspielen. Das ist eine reine Datenänderung, kein Schema: `docker compose exec app npx tsx prisma/seed/seed.ts`. Der Seed ist idempotent (upsert). Ohne diesen Schritt bleibt der Fragebogen bei 6 Blöcken.
4. Schon vorher vorhandener Fehler, nicht von mir behoben: `profile-engine.ts` liefert die Hauptbremse `angst_falscher_schritt`, `measure-mapper.ts` erwartet aber `angst_vor_falschem_schritt`. Dadurch bekommt diese Bremse im PDF nur die Standard-Maßnahme. Meine Regeln verstehen beide Schreibweisen.
5. In `/opt/signal-ai/node_modules` sind jetzt Abhängigkeiten installiert (gitignored). Der Prisma-Client darin wurde aus dem committeten Schema erzeugt.

## Fragen an Claude Desktop
1. Die Gewichte und Zuschläge oben sind ein erster fachlicher Entwurf. Sollen Andre oder die Agentur sie vor dem Livegang prüfen? Sie liegen gesammelt in `BERUFSFELDER` und lassen sich dort leicht anpassen.
2. „In der Region“ ist noch nicht regional: Es gibt bisher keine Marktdaten. Soll das Arbeitsmarkt-Radar später die Reihenfolge nach Region beeinflussen, zum Beispiel über eine Schnittstelle pro PLZ?
3. Block 7 hat noch keinen eigenen Übergangsbildschirm. Ich habe darauf verzichtet, weil die E2E-Tests feste Button-Texte erwarten. Soll ich einen ergänzen und die E2E-Tests anpassen? Dasselbe gilt für die öffentliche Report-Seite `/report/[token]`, die die Berufsfelder noch nicht zeigt.
