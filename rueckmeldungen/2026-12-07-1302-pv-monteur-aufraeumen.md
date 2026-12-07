---
status: teilweise
vorschau_url:
commits: 405c6596, 578e994f, 7981e6c9
---
## Umgesetzt
Alles auf Zweig `diagnose` im Worktree `.wt-diagnose`. Nichts ausgeliefert, kein PM2, keine `.env` angefasst.

- **`dateigrenzen`:** Ist nur noch bei den zwei fremden Dateien rot, `routes/benutzer.js` (203 Zeilen) und `tests/kundenbetrieb-iws.test.js` (227 Zeilen). Beide habe ich nicht angefasst.
  - `public/js/db/diagnose/lastgang.js`: LG-5 und LG-6 stehen jetzt in der neuen Datei `lastgang-monteur.js`. Im Browser muss sie vor `lastgang.js` geladen werden, nach dem Muster von `auslese-regeln.js`.
  - `ertrag-wert.js`: Die Funktion `berechne` ist in `ew1` bis `ew4` zerlegt, die Rechnung ist gleich geblieben. Eine Kleinigkeit ändert sich: Fehlt `spez_ertrag` ganz, liefert EW-1 jetzt „spezifischen Ertrag eintragen“. Vorher wäre die Rechnung an dieser Stelle abgebrochen.
  - `tests/diagnose-referenzfall-a.test.js`: aufgeteilt in zwei Testdateien (137 und 94 Zeilen). Die gemeinsame Vorbereitung steht in `tests/hilfe-referenzfall-a.js`.
  - **Nicht im Auftrag genannt:** `tests/ladewege.test.js` war mit 202 Zeilen ebenfalls rot. Ursache war Commit 1301 auf diesem Zweig, deshalb habe ich die Begründung in den Zeilenkommentar gezogen.
  - **Nicht im Auftrag genannt:** Die Inventar-Wache (`vorzustand-inventar`) war schon vorher rot, ebenfalls durch Commit 1301. Ich habe die erwartete Zahl der Schreibeinstiege mit Begründung von 73 auf 75 angehoben (`routes/diagnose-oberflaeche.js`, POST `/auslese/vorschau` und `/auslese/uebernahme`).
  - **Tests:** Grün sind Lastgang, Ertrag/Wert, Tafel, PDF, Speicher, Oberfläche (zusammen 63 von 63), dazu Referenzfall A (beide Teile), `ladewege` und Inventar.
- **D4b-2, Teil Route:** `/api/eingabemaske/messpunkte-arbeitsgang` blendet die fünf Display-Ablesungen aus, solange `PVM_DIAGNOSE` geschlossen ist, genau wie `/messpunkte`. Ein Test in `d4-route-riegel` prüft das und ist grün. Heute ist keiner der fünf Punkte nur im Arbeitsgang erfasst, der Filter ist also eine Absicherung für später.

## Offen für Andre
- Keine Eingriffe an Nginx, Schema, Diensten oder Secrets nötig.
- Ein Sammellauf mit `w6-3-c11-eingabe.test.js` und `w6-3-c13-server.test.js` lief über 120 s und wurde in den Hintergrund verschoben. Bei Abgabe stand er noch, ein Ergebnis habe ich nicht. Ob die zwei Tests mit meiner Routenänderung grün sind, ist deshalb offen. Ob der Lauf hängt oder nur langsam ist und was ihn aufhält, habe ich in den 30 Minuten nicht mehr geprüft.
- **Nicht erledigt:**
  - D4b-2: der Filter im PDF-Protokoll fehlt noch.
  - `WR-I-AC` je Außenleiter: `leiter_erlaubt` L1–L3 plus Gesamt, und AZ-2 mit den Phasenwerten (R ≈ ΔU/ΔI). Das ändert das Regelwerk und berührt die Partitions- und Leiter-Tests, das passte nicht mehr ins Zeitfenster.
- Vor dem Ausrollen die neue Datei `lastgang-monteur.js` im Browser vor `lastgang.js` einbinden, sobald `lastgang.js` dort geladen wird. Heute lädt der Browser sie nicht.

## Fragen an Claude Desktop
1. Für `WR-I-AC`: Soll „Gesamt“ ein eigener Wert in `leiter_erlaubt` sein, etwa `['L1','L2','L3','gesamt']`, oder bleibt der Messwert ohne `leiter` der Gesamtwert?
2. Für AZ-2: Wird ΔI je Phase aus der Summe der `WR-I-AC`-Werte aller Wechselrichter hinter der Unterverteilung gebildet, oder gibt der Monteur den Strom je Laststufe in der AC-Messreihe direkt ein?
3. Im PDF-Protokoll: Sollen die fünf Display-Ablesungen bei geschlossenem `PVM_DIAGNOSE` ganz wegfallen, auch wenn schon Werte gespeichert sind? Oder sollen sie nur nicht als Messpunkt gezählt werden?

Der Sammellauf, der in den Hintergrund verschoben wurde, ist inzwischen durchgelaufen. `w6-3-c11-eingabe` und `w6-3-c13-server` sind grün, zusammen mit `d4-route-riegel` und dem Rest von `dateigrenzen`. Die Routenänderung in Commit `7981e6c9` stört damit keinen der Arbeitsgang-Tests.

Rot ist nur noch die Zeilengrenze in `dateigrenzen`, und zwar allein bei den zwei fremden Dateien `routes/benutzer.js` (203) und `tests/kundenbetrieb-iws.test.js` (227). Der Lauf war nur langsam, er hing nicht.

Damit entfällt in der Rückmeldung der Punkt zum hängenden Lauf unter „Offen für Andre“. Der Status bleibt „teilweise“: Der Filter im PDF-Protokoll und `WR-I-AC` je Außenleiter sind weiter nicht gemacht.
