---
status: erledigt
vorschau_url:
commits: f7cf8cbc, 4f93c7a3, a31b70c0
---
## Umgesetzt
Alles liegt auf dem Zweig `diagnose` im Worktree `.wt-diagnose`. `release-2026-12-07-diagnose` steht jetzt auf der Spitze `a31b70c0`. Nichts ist ausgeliefert, PM2 und `.env` sind unberührt.

- **AK 59 (f7cf8cbc):** Der Lastgang-Import (`lib/import/lastgang.js`) überspringt führende Zeilen, die mit `#` beginnen. Sie werden weder als Daten noch als leere Zeilen gezählt. Die Kopfzeile ist Zeile 1, die erste Datenzeile Zeile 2, also gleich wie ohne Kommentar. Ein `#` mitten in den Daten bleibt ein Lesefehler. `tests/daten/referenzfall-a-lastgang.csv` hat die vorgegebene erste Zeile bekommen. Der Hygienetest braucht keine Ausnahme. Ein neuer Test im Lastgang-Test zeigt: mit und ohne Kommentarzeile kommen dieselben Reihen und Zeilennummern heraus.
- **Nachrechnen (4f93c7a3):**
  - Bei offenem `PVM_DIAGNOSE` läuft jetzt jede Speicherung eines Fehlersuche-Vorgangs durch den Aufnahme-Schritt. Das gilt auch, wenn nur Datum, Uhrzeit, Witterung oder Einstrahlung geändert werden. Die Entscheidung trifft die neue Datei `lib/diagnose/schreibweiche.js`, eingebunden im Speicherweg von `routes/store.js`.
  - Ist keine Diagnose mehr möglich, wird `vorgang.diagnose` gelöscht.
  - Dabei kam ein Fehler ans Licht und ist behoben: Bei fehlender Belegung reichte die Rechnung bisher die alte Diagnose einfach weiter.
  - Neuer Test OB-4c: Belegung entfernen, dann nur die Witterung speichern, und die Diagnose ist weg. Belegung zurück, nur das Datum speichern, und die Diagnose ist wieder da und gleich der Tafel.
- **`WR-I-AC` Maske (a31b70c0):** Im Leiter-Feld ist „Gesamt“ jetzt die erste Option, statt „— bitte wählen —“. Gewählt bedeutet das: ohne `leiter`. Ich habe geprüft, dass eine leere Wahl beim Speichern ohne Leiter ankommt und der Server sie als Gesamtwert annimmt. Andere Messpunkte zeigen weiter „bitte wählen“. Test steht in `wr-i-ac-leiter`.
- **Tests:** Grün sind die Lastgang-Tests (Referenzfall A, Bestand, Speicher), der Hygienetest mit AK 59, alle Diagnose-Tests (Oberfläche, Tafel, Belegung, Vorgang, PDF, Referenzfall A Teil 1 und 2), die Neubewertung (`v5a-neubewertung`) und `wr-i-ac-leiter`.
- **Rot, aber nicht durch diesen Auftrag:**
  - `dateigrenzen`: Drei Dateien sind länger als 200 Zeilen: `routes/benutzer.js` (203), `tests/kundenbetrieb-iws.test.js` (227) und `tests/messung-geraet-vor-wert-f5.test.js` (204). Keine davon habe ich geändert.
  - `ak57-kuerzel-begriffe` BK-2: 17 Diagnose- und Belegungsdateien unter `public/js` sind nicht eingeordnet. Sie stammen aus früheren Aufträgen.
  - `ak57-kuerzel-wache`: ein Kürzel in `lib/regelwerk/eeg-verguetung.js`.
- **RH-5b:** nicht angefasst (Altlast, hängt von der Last ab).

## Offen für Andre
- **Konfliktprüfung 409:** Speicherungen über den Aufnahme-Schritt prüfen nicht auf gleichzeitige Änderungen. Durch das Nachrechnen gehen jetzt alle Speicherungen von Fehlersuche-Vorgängen diesen Weg. Gleichzeitige Änderungen überschreibt dabei die letzte Speicherung.
- Die drei roten Wachen oben (Dateigrenzen, Einordnung der Diagnose-Dateien, Kürzel in `eeg-verguetung.js`) sollten in einem eigenen Auftrag bereinigt werden.
- Die Arbeitsanweisung unter `/home/andre/.claude/projects/-root/memory/arbeitsanweisungen.md` gibt es auf diesem Server nicht. Gearbeitet habe ich nach ENTSCHEIDUNGEN.md.

## Fragen an Claude Desktop
- Soll die Leiterzeile (die Knöpfe „+ L1“, „+ L2“, „+ L3“ unter dem Messpunkt) bei `WR-I-AC` auch einen Knopf „Gesamt“ bekommen? Umgesetzt ist die Option bisher nur in der Leiter-Auswahl der Messkarte.
