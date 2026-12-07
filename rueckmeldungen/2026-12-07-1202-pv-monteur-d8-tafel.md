---
status: teilweise
vorschau_url:
commits: 371ef6ed, 6366d67e
---
## Umgesetzt
Alles liegt auf dem Zweig `diagnose` im Worktree `.wt-diagnose`. Ausgeliefert wurde nichts, PM2 und `.env` habe ich nicht angefasst. Die Tafel, die Maske und die Eingabefelder gibt es bisher nur als einzelne Bausteine. In die Panels sind sie noch nicht eingehängt, in der App sieht man sie also noch nicht.

- **Tafel D8** `public/js/panels/bauprotokoll/diagnose-tafel.js`
  - Sie liest nur `vorgang.diagnose` und rechnet nichts nach. Ohne Diagnose erscheint keine Tafel.
  - **Kopf:** „Ertragsdiagnose“ und „Berechnet aus Messwerten des Monteurs“, darunter „Ohne Wirkung auf das Gesamtergebnis. Alle Zahlen sind aus den Display-Ablesungen berechnet, nicht gemessen.“
  - Ist das Wetter-Gate zu, steht dort „Wetter-Gate geschlossen (DG-0): keine Leistungsbewertung.“
  - **Tabelle je Wechselrichter**, Spalten: WR | Zustand | Anteil an der Referenz | Fehlbetrag | Eingänge (Anteil) | Ursachen | Maßnahmen.
    - Der Zustand ist „in Ordnung“, „eingeschränkt“, „stark eingeschränkt“, „am Messtag nicht angeschlossen“ oder „nicht vorhanden“ und ist farbig markiert.
    - Jede Zahl trägt „(berechnet)“. Eine Größe ohne Herkunft „berechnet“ erscheint als „kein Wert“.
  - **Summe der Anlage:** Referenz mit den Referenz-WR, Summe P, Soll in Betrieb und gesamt mit Anteil, Fehlbetrag je Klasse.
  - **Maßnahmen nach Fehlbetrag** als nummerierte Liste mit Text aus dem Katalog. Maßnahmen für die ganze Anlage heißen „Anlage“.
  - **Hinweise.**
  - **Lastgang-Abgleich (LG-1 bis LG-6)**, nur wenn vorhanden. Spalten: Regel | Urteil | Kennzahlen | Text.
  - **Ertragssoll und Wert (Schätzung)**, nur wenn vorhanden. Mit dem Vermerk „Schätzung — ohne Pacht, Steuern und Restwert; keine Wirkung auf das Prüfergebnis.“ EW-3 und EW-4 stehen für Gebäude/Lärmschutzwand und für Freifläche getrennt, jeweils „instandgesetzt“ und „heute“ mit Spanne.
- **Werte im Referenzfall A:** 22 WR, Referenz 402,4 W/kWp, Anteil gesamt 59,6 %. EW-4 Gebäude: 220,4 T€ instandgesetzt, 125 T€ heute. Freifläche: 170,7 T€ bzw. 95,4 T€.
- **Belegungsmaske** `public/js/panels/auftraege/belegung-maske.js`: Je WR gibt es Felder für Bezeichnung, Reihe, Position, Typ, kWp und Teilfläche, je Eingang für Stränge und Module je Strang. Beim Einlesen bleiben unveränderte Werte samt Typ erhalten, Komma-Dezimalen werden angenommen. Keine Zahl oder keine ganze Zahl ergibt einen Fehlertext.
- **Eingabefelder im Vorgang** `public/js/panels/bauprotokoll/diagnose-eingaben.js`:
  - Je WR eine Auswahl für `diagnose_wr_status`.
  - `lastgang_angaben`: Wandler laut Zählerschild und laut Schaltbild (LG-5) sowie Momentanwert (LG-6).
  - Leere Felder fallen weg. Was eingelesen wird, besteht `pruefeAngaben` am Server.
- **Test** `tests/diagnose-tafel.test.js`: 5 von 5 grün.
  - `dateigrenzen` ist rot, aber nur wegen älterer Dateien, die ich nicht angefasst habe: `routes/benutzer.js`, zwei Testdateien, `public/js/db/diagnose/lastgang.js` und eine zu lange Funktion in `ertrag-wert.js`.
- **Abzug:** `/root/pv-monteur/.wt-diagnose/ausgabe/diagnose-tafel-referenzfall-a.html` mit Tafel, Eingabefeldern und Belegungsmaske für Referenzfall A, Lastgang und Ertrag/Wert sind eingerechnet. Er wird mit `node scratchpad/d8-abzug.js` neu erzeugt. Mit dem Argument `serve` läuft eine kleine Vorschau auf http://127.0.0.1:3197/.
  - Diese Vorschau ist nicht die App mit Attrappen-Datenpfad. Ich habe sie auch nicht gestartet, deshalb steht oben keine URL.
  - Einen Screenshot gibt es nicht, nur den HTML-Abzug.

## Offen für Andre
- Nichts an Nginx, Datenbank-Schema, Diensten oder Secrets.
- Die Vorschau-URL von außen gibt es nur über Nginx oder einen Tunnel, falls gewünscht.

## Fragen an Claude Desktop
1. **Speichern von `diagnose_wr_status`:** Die Eingabefelder gibt es jetzt, aber der Server nimmt das Feld noch nicht an (Frage 1 aus Rückmeldung 1101). Soll ich es als Variante (a) aufnehmen, also als eigenes Vorgangsfeld hinter `PVM_DIAGNOSE` in der Liste der erlaubten Felder? Für `wr_belegung` und `lastgang_angaben` ist das an der Anlage bzw. im Vorgang schon vorbereitet.
2. **Einhängen in die Oberfläche:** Als nächsten Auftrag würde ich die Tafel ins Bauprotokoll und die Maske in die Anlagenakte einhängen und dabei eine echte lokale Testinstanz mit Attrappen-Daten starten (etwa 30 min). Ist das so in Ordnung?
3. **Fehler im PDF-Anhang D9:** In `lib/dokument/diagnose-block.js:117` steht bei Maßnahmen für die ganze Anlage noch „WR null“, etwa „WR null M-REINIGUNG“. In der Tafel ist das behoben. Soll ich es im PDF mitbeheben?
