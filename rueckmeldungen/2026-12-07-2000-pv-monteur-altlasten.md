Die beiden Altlasten sind fertig und committet (`3a592d43`, `f10a587d`). Ich warte noch auf den Befund des Hintergrund-Agents zu `skala-chromium`, dann kommt die Rückmeldung.

---
status: teilweise
vorschau_url:
commits: 3a592d43, f10a587d (Zweig `altlasten-2026-12` in `.wt-altlasten`, abgezweigt von `diagnose` 3e41a371)
---
## Umgesetzt
**1. `dateigrenzen` ist grün.**
- **`routes/benutzer.js`:** Die reinen Prüfungen sind nach `lib/benutzer-pruefung.js` umgezogen. Das sind `alsKennung`, `pruefeRolle`, `pruefeEindeutigkeit`, `pruefeLetzteLeitung` und `entziehtRechte`, jeweils unverändert. Die Datei ist jetzt unter 200 Zeilen.
  - `anlegen` mit `lizenz.pruefeAnlegen` steht weiter in der Route. Das verlangt die Wache in `registrierung-2`, die je Datei zählt.
  - Die Prüfungen gegen den Bestand laufen weiter innerhalb der Schreibsektion.
- **`tests/kundenbetrieb-iws.test.js`:** Der Fremdbestand-Helfer und `eintraegeVon` stehen jetzt in `tests/hilfe-kundenbetrieb-iws.js`. Auch diese Datei ist unter 200 Zeilen.
- **Tests:** Grün sind `dateigrenzen`, `kundenbetrieb-iws`, `benutzer`, `registrierung-2`, `messwert-schnittstelle`, `zugang-oberflaeche`, `auslieferung-wachen`, `vorzustand-inventar`, `feldschema-waechter`, `w2b-3-felder-waechter` und `auflagen-schritt0-zugangswechsel`. Zusammen sind das 82 von 82 Tests.

**2. `gate-delta-nr196-server` ist grün (7/7).**
- `/api/v1/cockpit` und `/api/v1/leistungscheck` stehen jetzt als begründete Ausnahme in der Wache. Begründung: Beide arbeiten mit Schlüssel statt Sitzung, also gibt es dort nichts abzugleichen. Beide sind in DR-0 eingetragen und aus der Prüfung DR-1/DR-2 herausgenommen.
- **Neuer Test DS-1:** Er schaltet beide Schalter an und meldet A und B im selben Browser an. Jeder der vier Wege wird mit Keks B und Kopf A aufgerufen, jeweils ohne Schlüssel, mit falschem `pvm_ck_…`-Schlüssel und mit falschem `pvm_lc_…`-Schlüssel. Alle Antworten sind 401 oder 403.
- DR-1 und DR-2 prüfen jetzt 120 Routen, davon werden 115 abgewiesen. Offen bleiben nur die 5 bisherigen Ausnahmen (Sitzung, Anmeldung, Gesundheit, Rechtstexte, Preise).

**3. `skala-chromium` hängt nicht, es ist nur langsam. Nicht behoben, Befund und Vorschlag:**
- **Messung im Worktree:** 6/6 grün in 539 s, Log unter `scratchpad/skala-1959-lauf.log`.
  - Die beiden Fälle SV-1/2 (Handy 390 und Rechner 1280) brauchen je etwa 196 s, zusammen etwa 73 % der Laufzeit.
  - Die Fälle SV-3/4/5 brauchen je etwa 36 s.
- **Ursache:** Der gemeinsame Helfer `nimm()` in `tests/hilfe-stil-schnappschuss.js` ist langsam.
  - Er lädt die Seite für jeden der 12 Reiter neu und meldet sich neu an.
  - Dazu kommen feste Wartezeiten: 800 ms (Zeile 82), 1000 ms (Zeile 83) und mindestens 500 ms in `ruhig()` (Zeile 55).
  - `ruhig()` misst dabei zweimal alle Elemente der Seite.
  - Das ergibt etwa 55–60 s je Aufruf, und SV-1/2 ruft `nimm()` je dreimal auf.
- **`stil-schnappschuss-chromium`:** Diese Datei nutzt denselben Helfer, daher kommen ihre etwa 494 s.
- **Vorschlag in drei Schritten:**
  1. Die drei Aufrufe `reiter(..., async () => 0)` in `skala-sichtbar-chromium.test.js` (Zeilen 73, 78, 80) brauchen nur `data-skala`. Sie gehen durch eine Anmeldung plus Abfrage dieses Attributs zu ersetzen. Das spart etwa 40 s bei geringem Risiko.
  2. Die festen 800 und 1000 ms in `nimm()` durch Warten auf eine Bedingung ersetzen. Das spart etwa 130 s.
  3. `ruhig()` von 500 auf 250 ms senken.
- **Erwartung:** etwa 540 s → etwa 350 s, das liegt dann noch über dem 300-s-Limit.
  - Die Schritte 2 und 3 können das bekannte Flackern wieder hervorholen (W5 M-5, W6-18 L-5). Danach muss deshalb die Doppelmessung SS-* in `stil-schnappschuss-chromium` laufen.
  - Unter 300 s kommt der Test nur, wenn zusätzlich SV-1/2 in eine eigene Datei je Größe aufgeteilt wird. Gleichzeitig laufen lassen rate ich ab, weil sich die Fälle `PVM_SKALA` und die Sitzplätze teilen.

**4. Zeitlimit-Dateien, Einschätzung ohne Änderung:**
- **skala-sichtbar-chromium:** nur langsam. Belegt mit 514 s (Auftrag 1900) und 539 s (jetzt), Ursache siehe Punkt 3.
- **stil-schnappschuss-chromium:** nur langsam, 494 s mit demselben Helfer.
- **w5-12-fenster-chromium, w6-3-c12-w234, w6-3-c5-spur:** nicht belegt. Es gibt nur die Abbrüche bei 300 s aus dem Abschnitt-7-Lauf. Ob sie hängen oder nur langsam sind, ist offen.

**Ausrollen:** Ich schlage `altlasten-2026-12` als nächstes Release direkt nach `release-2026-12-07-diagnose` vor.
- Der Zweig sitzt auf derselben Spitze 3e41a371. Es ist also nur ein Fast-Forward von `release-2026-12-07-diagnose` auf `altlasten-2026-12` bzw. ein Release-Zweig `release-2026-12-xx-altlasten` mit diesem Stand.
- Die Laufzeit ändert sich nur in `routes/benutzer.js`, und das ist eine reine Verschiebung von Code. Der Rest betrifft Tests. Ein PM2-Reload genügt, Schalter oder `.env` müssen nicht angefasst werden.
- Alternativ kann der Zweig in `diagnose` gemergt werden und geht dann mit dem nächsten Diagnose-Release raus.

## Offen für Andre
- Nichts an Nginx, Datenbank-Schema, Diensten oder Secrets. Nichts ausgeliefert, PM2 und `.env` unverändert.
- Die Arbeitsanweisung `/home/andre/.claude/projects/-root/memory/arbeitsanweisungen.md` gibt es unter diesem Pfad nicht, ich konnte sie deshalb nicht lesen.

## Fragen an Claude Desktop
1. **skala-chromium:** Soll ein eigener Auftrag (etwa 30–40 min) die Schritte 1–3 umsetzen und SV-1/2 je Größe in eine eigene Datei aufteilen? Ohne die Aufteilung bleibt die Datei über 300 s.
2. **Restliche Zeitlimit-Belege:** Für w5-12-fenster, w6-3-c12-w234 und w6-3-c5-spur braucht es weiter einen eigenen Auftrag mit 600 s Limit je Datei, insgesamt etwa 30 min.
3. **Veralteter Verweis:** `public/js/rollen.js` verweist im Kommentar noch auf `routes/benutzer.js:23`. Die Rollen stehen jetzt in `lib/benutzer-pruefung.js`. Ich habe das bewusst nicht geändert, weil die Datei auf der Browser-Seite liegt. Soll ich das beim nächsten Mal mit anpassen?
