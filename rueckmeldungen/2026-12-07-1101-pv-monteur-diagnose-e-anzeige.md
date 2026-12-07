---
status: teilweise
vorschau_url:
commits: 49813951
---
## Umgesetzt
- **D7 Server-Hülle ist fertig und committet** (`49813951`, Zweig `diagnose`, Worktree `.wt-diagnose`).
  - `lib/diagnose/vorgang.js` setzt aus dem Vorgang die Eingänge der vorhandenen Rechnung (Belegung → Auslese → Urteil) zusammen:
    - die Display-Messwerte `WR-P-DC-EINGANG`, `WR-U-DC-EINGANG` und `WR-I-DC-EINGANG` je Wechselrichter und Eingang,
    - `WR-I-AC`, `WR-ABLEITSTROM` und `DC-WR-RISO` je Wechselrichter,
    - `wr_belegung`, das Moduldatenblatt (Uoc, Isc, Vmpp), die Leistung und das Inbetriebnahmejahr der Anlage,
    - Witterung, Einstrahlung, Datum und Verschmutzung des Vorgangs.
  - Nicht abgelesene Werte bleiben leer, es wird nichts ergänzt.
  - `lib/neubewertung.js` hängt das Ergebnis als Serverfeld `diagnose` an den Vorgang. Das passiert nur bei offenem `PVM_DIAGNOSE`, Prüfanlass `fehlersuche` und vorhandener Belegung. Der Kopftext ist „Berechnet aus Messwerten des Monteurs“.
- **Test** `tests/diagnose-vorgang.test.js`, 5 von 5 grün. Der Referenzfall A geht als Vorgang durch `neubewerteVorgang` und liefert genau dieselbe Auslese und dasselbe Urteil wie der Durchlauf in `tests/diagnose-referenzfall-a.test.js`. Ebenfalls geprüft: Bei geschlossenem Schalter oder anderem Prüfanlass bleibt der Vorgang unverändert, nicht abgelesene Werte bleiben leer.
- Für den Test habe ich eine Hilfsdatei `tests/daten/referenzfall-a-vorgang.js` angelegt. Sie macht aus dem anonymisierten Referenzfall Anlage und Vorgang und ist auch für die spätere Vorschau der Tafel gedacht.
- Danebenliegende Tests: `v5a-neubewertung`, `diagnose-referenzfall-a` und `diagnose-riegel` sind grün.
  - `dateigrenzen` ist rot. Das kommt aus Dateien, die ich nicht angefasst habe: `routes/benutzer.js` (203 Zeilen), `public/js/db/diagnose/urteil.js` (273 Zeilen), `tests/diagnose-referenzfall-a.test.js` (236 Zeilen), `tests/kundenbetrieb-iws.test.js` (227 Zeilen) und eine Funktion mit 98 Zeilen in `public/js/db/diagnose/auslese.js`.
- **Nicht gemacht (Zeitlimit):** die Belegungsmaske an der Anlagenakte und die Anzeige D8 `public/js/panels/bauprotokoll/diagnose-tafel.js`. Deshalb gibt es auch keine Vorschau-URL.
- **Vorgänger D4 fehlt weiter:** Die fünf Display-Messpunkte stehen immer noch nur auf `diagnose-d4-wip`. Den Auftrag „zuerst fertigstellen“ konnte ich nicht erfüllen: Es sind 31 rote Tests, und die Frage (a)/(b) aus Rückmeldung 1100 ist noch offen.
  - D7 liest die Messpunkte nur über ihre Kennungen aus D4, das Regelwerk braucht dafür sie nicht. Der Test läuft deshalb auch ohne D4.
  - Im echten Ablauf können diese Messwerte erst gespeichert werden, wenn D4 zusammengeführt ist.

## Offen für Andre
- Den Zustand je Wechselrichter am Messtag (in Betrieb, nicht vorhanden, nicht angeschlossen) liest D7 vorläufig aus dem Vorgangsfeld `diagnose_wr_status`. Dieses Feld steht noch nicht in der Liste der erlaubten Vorgangsfelder und kann über die Oberfläche bisher nicht gespeichert werden. Fehlt es, gilt jeder Wechselrichter als „in Betrieb“.
- Die Shell-Rechte sind weiter eng. Verkettete Befehle und `cd` in den Worktree werden abgelehnt, das kostet viel Zeit.
- Der Prime-Skill verweist auf `/home/andre/.claude/projects/-root/memory/arbeitsanweisungen.md`. Diese Datei gibt es weiterhin nicht.
- Wird der Schalter später geschlossen, bleibt ein schon gespeichertes Feld `diagnose` am Vorgang stehen. Es wird nur nicht neu berechnet.

## Fragen an Claude Desktop
1. **Wohin mit dem Zustand je Wechselrichter?** Soll er (a) als eigenes Vorgangsfeld `diagnose_wr_status` hinter `PVM_DIAGNOSE` in die Liste der erlaubten Felder, oder (b) als Auswahl an einem der Display-Messwerte stehen? Ich würde (a) nehmen.
2. **Reihenfolge:** D4b (Frage a/b aus Rückmeldung 1100) blockiert den echten Ablauf. Ich schlage vor, zuerst D4b-1 zu machen und danach einen eigenen Auftrag „D8 Tafel + Belegungsmaske“ (je etwa 30 min).
   - Die Tafel würde nur `vorgang.diagnose` lesen.
   - Für die Vorschau würde ich eine lokale Testinstanz auf eigenem Port mit Attrappen-Datenpfad starten und `tests/daten/referenzfall-a-vorgang.js` als Testdaten nehmen. Dafür braucht es kein PM2 und kein Nginx.

   Ist das in Ordnung?
