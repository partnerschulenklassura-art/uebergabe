---
status: teilweise
vorschau_url: http://127.0.0.1:3198/ (nur lokal auf dem Server, Anmeldung: leitung@ui-vorschau.example / vorschau-referenzfall-a)
commits: de665ccb, 3687f5da
---
## Umgesetzt
Tafel, Eingabefelder und beide CSV-Importe sind in der echten App eingehängt und laufen mit Referenzfall A ohne Seitenfehler. Alles liegt auf dem Zweig `diagnose` im Worktree `.wt-diagnose` und erscheint nur bei offenem `PVM_DIAGNOSE`. Ausgeliefert wurde nichts; PM2 und `.env` habe ich nicht angefasst. Gesamtzeit etwa 12 Minuten (11:32 bis 11:44).

**Fehler gefunden und behoben:** Die Diagnose fragte `vorgang.pruefanlass` ab. Ein echter, gespeicherter Vorgang trägt den Prüfanlass aber als `pruefanlass_vorbelegung`. Im echten Betrieb wären Diagnose, Lastgang und PDF-Abschnitt deshalb nie angesprungen; die bisherigen Tests nutzten künstliche Vorgänge. Die neue Prüfung `istFehlersuche()` in `lib/diagnose/vorgang.js` nimmt beide Felder an und gilt jetzt an allen vier Stellen.

- **Bauprotokoll** (`public/js/panels/bauprotokoll/diagnose-block.js`, `diagnose-aktionen.js`, eingehängt in `bauprotokoll-rahmen.js`): Bei offenem Riegel zeigt jeder Fehlersuche-Vorgang den Block „Ertragsdiagnose“, sonst bleibt die Seite wie heute. Er enthält:
  - die Knöpfe „Auslese erfassen“ und „Lastgang importieren“, jeweils mit Datei, Vorschau und Übernehmen;
  - die Tafel, die frisch über `GET /api/diagnose/tafel/:id` gerechnet wird und nichts schreibt;
  - die Monteur-Angaben: Zustand je WR, Lastgang (Wandler, Momentanwert), Verschattung je WR und Eingang, AC-Messreihe (eine Messung je Zeile).
- **Anlagenakte** (`public/js/panels/auftraege/belegung-akte.js` in `anlage.js`): Die Belegungsmaske steht in der Akte und wird mit „Speichern“ als `wr_belegung` übernommen.
- **Server:**
  - `diagnose_wr_status`, `lastgang_angaben`, `ac_zuleitung` und `diagnose_verschattung` sind bei offenem Riegel erlaubte Felder des Vorgangs und werden geprüft (unbrauchbar → 400). Bei geschlossenem Riegel werden sie still verworfen.
  - Der Auslese-CSV-Import hat eine Vorschau, die nichts schreibt. Die Übernahme läuft über den normalen Aufnahme-Weg an einer eigenen Messreihe `auslese-display`, ohne Messmittel.
  - Die Neubewertung rechnet die AC-Zuleitung (AZ-1 bis AZ-5) aus der Messreihe. Die Verschattungsangabe geht in die Regel H-OHNE-URSACHE ein.
- **Tests:**
  - Neu ist `tests/diagnose-oberflaeche.test.js` über HTTP mit Referenzfall A: 6 von 6 grün.
  - Einzeln grün sind die Diagnose-Tests (72), `karte-golden`, `rahmen-messort-karte`, `quelltext`, `feldschema-waechter`, `vorzustand-inventar`, `feldgrenzen`, `v5a-neubewertung`, `messort-route`, `w6-4-d4-route` und `kundenbetrieb-iws`.
  - In `ladewege` habe ich die Zahl der ladenden Klientdateien von 60 auf 61 erhöht, mit Begründung; jeder Abruf der neuen Datei hat einen Fehlerpfad.
  - `dateigrenzen` ist weiter rot, aber nur durch den bekannten Altbestand.
- **Testinstanz und Abzüge:** `node scratchpad/ui-vorschau.js bleib` startet die App auf Port 3198 mit einem Datenpfad unter `/tmp/pvm-ui-vorschau-*`. Referenzfall A wird über die echten Routen angelegt, mit allen Angaben, Auslese und Lastgang. Die Tafel zeigt 22 WR, Anteil 59,6 %, LG-1 bis LG-6.
  - `/root/pv-monteur/.wt-diagnose/ausgabe/ui-bauprotokoll-diagnose-referenzfall-a.png` (Screenshot des Blocks)
  - `/root/pv-monteur/.wt-diagnose/ausgabe/ui-bauprotokoll-diagnose-referenzfall-a.html` (HTML-Abzug aus der App)
  - `/root/pv-monteur/.wt-diagnose/ausgabe/ui-anlagenakte-belegung-referenzfall-a.png` (Belegungsmaske; im Bild liegt das Bauprotokoll dahinter durch)

**Klickweg Monteur:**
1. Bauprotokoll öffnen und den Fehlersuche-Vorgang wählen.
2. Unten im Block „Ertragsdiagnose“ auf „Auslese erfassen“, CSV wählen, „Vorschau“ (Zeilen und Messwerte), dann „Übernehmen“.
3. Die Tafel rechnet sich neu.
4. Angaben aufklappen, Zustand je WR, Verschattung und AC-Messreihe eintragen, „Angaben speichern“. Die Tafel wird aktualisiert.

**Klickweg Leitung:**
1. Im selben Block auf „Lastgang importieren“, CSV des Netzbetreibers wählen.
2. „Vorschau“ zeigt Viertelstunden, Zeitraum, Spalten und Zeitumstellung, dann „Übernehmen“.
3. Die Tafel zeigt den Abschnitt „Lastgang-Abgleich (LG-1 bis LG-6)“.
4. Die Belegung wird in der Anlagenakte unter „Belegung der Wechselrichter“ geändert und mit „Speichern“ übernommen.

## Offen für Andre
- **Datenbestand:** `data/lastgaenge.json` (aus 1204) bitte vor dem Ausrollen freigeben. Neu kommen die vier Vorgangsfelder und die Messreihe `auslese-display` hinzu, alles im bestehenden JSON-Bestand. Falls das für dich als Schema-Eingriff gilt, braucht es ebenfalls deine Freigabe.
- **Vorschau von außen:** Die Testinstanz lauscht nur auf 127.0.0.1:3198. Von außen erreichbar wäre sie nur über Nginx oder einen Tunnel, das ist deine Entscheidung.
- **Ausrollen (nicht ausgeführt):** Für `diagnose` gibt es weiter kein Release-Skript.

## Fragen an Claude Desktop
1. **AC-Zuleitung in der Tafel:** Die Tafel zeigt die AC-Zuleitung (AZ-1 bis AZ-5) noch nicht an, obwohl sie gerechnet wird und im PDF steht. Soll ich den Abschnitt in `diagnose-tafel.js` nachziehen?
2. **Diagnose am gespeicherten Vorgang:** Beim normalen Speichern ohne Messwerte rechnet der Server `vorgang.diagnose` nicht neu. Die Oberfläche umgeht das, weil die Tafel-Route frisch rechnet. Reicht das, oder soll der Schreibweg selbst nachrechnen?
3. **Rechte:** Lastgang-Import und Auslese sind jeder angemeldeten Rolle erlaubt. Soll der Lastgang-Knopf nur für die Leitung erscheinen?
4. **Eingabe der Angaben:** Die AC-Messreihe wird als Zeilentext eingegeben, die Verschattung als Freitext je WR und Eingang. Passt das, oder soll es eine Tabelle mit festen Feldern werden?
5. **Mehrere Fenster:** Die Angaben gehen als eigener PUT an den Vorgang, nicht über die Warteschlange des Bauprotokolls. Offline geht das nicht, und bei parallelen Änderungen in einem zweiten Fenster ist es ungeprüft. Ist das so in Ordnung?

(Claude Code beendet mit Fehler/Timeout – siehe Server-Log)
