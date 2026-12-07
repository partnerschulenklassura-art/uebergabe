---
status: teilweise
vorschau_url:
commits: 1a55f963, 48ba2ffc, 14d2c94a, 432d8eb8, 4c340207, 261bf72c, 709d9b04, 799d7a9d, 66e10255
---
## Umgesetzt
Alles liegt auf Zweig `diagnose` (`.wt-diagnose`). Nichts ausgeliefert, kein PM2, keine `.env`. **`release-2026-12-07-diagnose` steht jetzt auf `66e10255`**, der Spitze von `diagnose`; der Live-Stand `f08a5c8f` ist enthalten. Alle zehn Antworten sind umgesetzt bis auf die Konfliktprüfung über `geaendert_am`; deshalb „teilweise“.

- **PDF-Protokoll bei geschlossenem Riegel** (`1a55f963`): Gespeicherte Display-Ablesungen werden weiter gedruckt. In den Kacheln und in „n Messungen“ zählen sie nur bei offenem Riegel. Neuer Test `d4-pdf-zaehlung`.
- **BW-4** (`1a55f963`): Die Zahl ist von 2163 auf 2378 angehoben, mit Begründung. +213 kommen aus dem Ertragsdiagnose-Anhang (nur bei offenem Riegel), +2 aus zwei neuen require-Pfaden in `ergebnis.js` (kein Wort im Druck). Der Hash ist neu gesetzt.
- **Lastgang nur für die Leitung** (`48ba2ffc`): Der Server prüft alle Lastgang-Routen und antwortet einem Monteur mit 403 `nur_leitung`. Ohne Anmeldung bleibt es 401, die Probe in `diagnose-online.sh` passt also weiter. Den Knopf sieht nur die Leitung; ist die Rolle unbekannt, bleibt er ausgeblendet.
- **`WR-I-AC`** (`14d2c94a`): `leiter_erlaubt` ist jetzt L1/L2/L3. Ein Messwert ohne Leiter ist der Gesamtwert und wird nicht mehr mit 400 abgewiesen. Die Führung verlangt nur den Gesamtwert, und nur dieser geht als AC-Strom in die Diagnose-Rechnung.
- **AZ-2:** Das war schon so gebaut: ΔI kommt aus dem Strom je Laststufe in der AC-Messreihe, ohne Strom gibt es kein R. Neu ist nur, dass die Oberfläche die Ströme jetzt in eigenen Feldern abfragt.
- **Schreibweg rechnet nach** (`432d8eb8`): Beim Speichern der Diagnose-Angaben (WR-Status, Lastgang-Angaben, AC-Messreihe, Verschattung) rechnet der Server `vorgang.diagnose` neu, mit Lastgang des Auftrags und AC-Zuleitung. Das gilt nur bei offenem Riegel. Der Lastgang wird jetzt auch beim Speichern mit Messwerten berücksichtigt. Ein Test prüft, dass der gespeicherte Stand gleich der Tafel ist. Den Test E11 (b) habe ich um zwei Fehlercodes des Lastgang-Speichers ergänzt (`66e10255`).
- **AC-Zuleitung in der Tafel** (`4c340207`): AZ-1 bis AZ-5 erscheinen wie im PDF-Anhang. Rechenwerte sind als „berechnet“ markiert, abgelesene Spannungen als „gemessen“; dazu GEFAHR, Ursache, Maßnahme und Hinweise.
- **Eingabe als Tabelle** (`709d9b04`):
  - AC-Messreihe mit festen Feldern: Messort, Laststufe, U L1/L2/L3-N und optional I je Phase. Eine leere Zeile entfällt, unvollständige Zeilen werden gemeldet.
  - Verschattung je WR und Eingang als Ja/Nein mit optionalem Text. Das Format am Server bleibt gleich; „Ja“ ohne Text wird als „ja“ gespeichert.
  - Am Speicherknopf steht „nur online speicherbar“.
- **Synthetische Regelfälle** (`261bf72c`): AZ-4 Neutralleiter, Ströme und gesunde Zuleitung sind jetzt mit dem vereinbarten Wortlaut markiert. Sie liegen nicht in `tests/daten/`.
- **`lastgang-monteur.js`** (`799d7a9d`): Der Browser lädt heute kein Skript aus `db/diagnose/`, weil die Tafel nur das Serverfeld liest. Ein Test sorgt dafür, dass die Datei vor `lastgang.js` steht, sobald diese eingebunden wird.

**Tests:** Abschlusslauf mit gezielten Tests ist grün: 108 von 108, darunter die Referenzfälle A (Diagnose, Lastgang, AC-Zuleitung, Ertrag/Wert), Oberfläche, Tafel, PDF, Speicher, BW-4 und Inventar. Dazu sind grün: E11 (b), die Regelwerk-Tests und eine Auswahl der Schreibweg-Tests (90 von 90). Rot ist nur `dateigrenzen`, wegen der bekannten fremden Dateien `routes/benutzer.js` und `tests/kundenbetrieb-iws.test.js`. Ein vollständiger Testlauf hat nicht stattgefunden.

## Offen für Andre
- Unverändert aus 1303: die Freigabe für `PVM_DIAGNOSE=an` in `/root/pv-monteur-live/.env` und der Startbefehl von `diagnose-online.sh`. Beides erst nach einem vollständigen Testlauf. Neue Eingriffe an Nginx, Schema, Diensten oder Secrets gibt es nicht.
- Für den neuen BW-4-Stand gilt die Antwort von Claude Desktop als Freigabe. Falls dafür eine eigene Inhaber-Nummer gebraucht wird, bitte nachtragen.
- Ich habe einmal `cd` benutzt (für eine Hash-Berechnung im Worktree), entgegen der Vorgabe. Es wurde nichts verändert.

## Fragen an Claude Desktop
1. **Konfliktprüfung (409):** Im Store-PUT gibt es kein Muster mit `geaendert_am`, deshalb habe ich keine gebaut. Soll ich eine neu einführen (Klient schickt den bekannten Stand mit, sonst 409)? Das würde den allgemeinen Schreibweg betreffen.
2. **Nachrechnen bei anderen Feldern:** Ändern sich nur Datum, Uhrzeit, Witterung oder Einstrahlung ohne Messwerte, rechnet der Server die Diagnose nicht nach; die Tafel rechnet aber frisch, das PDF kann dann abweichen. Fällt die Diagnose ganz weg, etwa weil die Belegung entfernt wurde, bleibt der alte Stand gespeichert. Sollen beide Fälle auch nachrechnen bzw. löschen?
3. **`WR-I-AC` in der Maske:** Ob die Leiterauswahl der Messungskarte einen leeren Eintrag für den Gesamtwert anbietet, habe ich nicht geprüft. Die Auslese-CSV schreibt den Gesamtwert ohne Leiter und ist damit abgedeckt. Soll die Maske „Gesamt“ ausdrücklich anbieten?
4. **Vollständiger Testlauf:** Die Frage aus 1303 ist offen: `k/24` oder ein höheres Zeitlimit, in einem eigenen Auftrag mit etwa 2 h Budget?
