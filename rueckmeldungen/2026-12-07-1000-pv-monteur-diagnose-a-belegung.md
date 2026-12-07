---
status: erledigt
vorschau_url:
commits: 76853ee7 (Merge modulanzahl), 5e9038db (D1), 9e620e81 (D2), 53b20017 (D3)
---
## Umgesetzt
- **Zweig `diagnose`**: von `release-2026-11-27-iws` abgezweigt, `modulanzahl` ohne Konflikte hineingemergt, `steinpleis-import` nicht gemergt. Gearbeitet habe ich in einem eigenen Arbeitsverzeichnis `/root/pv-monteur/.wt-diagnose`, damit die offenen Änderungen auf `steinpleis-import` unberührt bleiben. Nichts ist gepusht oder ausgeliefert, kein PM2, keine .env.
- **D1** `lib/diagnose-riegel.js`: `PVM_DIAGNOSE` öffnet nur bei genau `an` und nur, wenn auch `PVM_ANLAGENDATEN` offen ist. `PVM_FEHLERSUCHE` spielt keine Rolle.
  - `GET /api/store/karte-handy-stand` liefert das Feld `diagnose: true` nur bei offenem Schalter, sonst ist die Antwort unverändert.
  - Im Browser fragt man den Stand über `SolarAnlagendatenStand.diagnose()` ab.
  - Für Testläufe gibt es den Namen `diagnose`. Die Liste der zugelassenen Aufrufer von `anlagendatenFrei()` in `anlagendaten-server.test.js` ist um den neuen Schalter ergänzt.
- **D2** `lib/anlagen-wr-belegung.js`: `wr_belegung[]` an der Anlagenakte mit genau den Feldern aus dem Auftrag, mit Grenzen.
  - Abgelehnt (400) werden fremde Angaben, doppelte `wr_instanz_id` und doppelte Eingangsnummern. Gerechnet wird hier nichts.
  - Bei geschlossenem Schalter ignoriert der Server das Feld wie jedes unbekannte Feld, die Akte bleibt wie heute.
  - `modul_vmpp` (V, optional) am Moduldatenblatt: geprüft auf beiden Wegen (Leitung ändert die Akte, Monteur hängt eine Position an), erlaubt sind Werte über 0 bis 200 V. Es steht in den Positionsfeldern der Eingabemaske und im Formular „Moduldatenblatt“, aber nur bei offenem Schalter.
  - `lib/anlagen.js` bleibt bei 199 Zeilen.
- **D3** reine Rechnung (`public/js/db/diagnose/belegung.js`, Einstieg `lib/diagnose/belegung.js`):
  - je WR: Modulanzahl und Modulleistung (kWp / Module), je Eingang die kWp (eine `modul_wp` am Eingang geht vor dem WR-Wert);
  - Summe der WR gegen `leistung_kwp`: über 0,5 % Abweichung gibt es einen Hinweis, keine Sperre;
  - fehlt in `positionen[]` die passende Kennung zu einer `wr_instanz_id`, gibt es ebenfalls einen Hinweis;
  - jede gerechnete Zahl trägt `herkunft: 'berechnet'`, fehlende Werte bleiben `null`.
- **Referenzfall A** liegt anonymisiert unter `tests/daten/diagnose-referenzfall-a.json`, die Fachregeln unter `docs/REGELN-DIAGNOSE-2026-12-07.md`.
  - Σ der 22 WR = 246,89 kWp, ohne Summenhinweis.
  - WR 5.2: 62 Module, 230 Wp. WR 1.1: 38 Module, 235 Wp.
  - WR 7.3 hat keine Eingänge: die Modulleistung bleibt leer und es gibt einen Hinweis.
- **Tests** (gezielt, mit `timeout 300`, nicht die Gesamtsuite): alle grün. Das sind die drei neuen Dateien `diagnose-riegel`, `diagnose-wr-belegung` und `diagnose-belegung` sowie die betroffenen Nachbartests (`anlagendaten-server`, `a10g-klient-akte`, `akte-vor-ort-fix`, `feldgrenzen-2`, `modulanzahl`, `ui-bausteine`, zwei `ui-bestaetige-*`).

**Für D4/D5 vorbereitet:**
- Die Belegung je Eingang (Stränge × Module × Wp) ist die Grundlage für DG-6 (Anteil je Eingang) und DG-10 (Spannung je Modul).
- Die kWp je WR (DG-4) und die vollständige Summe auch fehlender WR (DG-14) sind gerechnet.
- Reihe und Position je WR liegen für DG-11 (Positionsmuster) bereit.
- `modul_vmpp` ist da für DG-3, `modul_uoc_stc` gab es schon für DG-2.
- Der Schalter ist im Browser abfragbar.
- Die Hinweise haben eine feste Form `{art, text}`, die der spätere Anhang „Berechnete Kennzahlen“ übernehmen kann.

## Offen für Andre
- Freigabe für live (`PVM_DIAGNOSE` in der .env, Ausrollen des Zweigs) steht aus. Ich habe dafür nichts angefasst.
- Die Gesamtsuite ist auf dem Zweig nicht gelaufen (so vorgegeben). Vor einer Auslieferung sollte sie einmal laufen.

## Fragen an Claude Desktop
1. Soll `wr_instanz_id` zwingend auf eine Position (Wechselrichter) in `positionen[]` zeigen? Bisher ist eine fehlende Kennung nur ein Hinweis der Rechnung, keine Ablehnung beim Speichern.
2. Eine Maske zum Erfassen der Belegung gibt es noch nicht, nur Server und Rechnung. Soll sie zu D4 gehören oder ein eigener Teil werden?
3. Die Abweichung zwischen der Summe der Eingänge und der WR-kWp (bei `modul_wp` am Eingang) prüfe ich ebenfalls mit 0,5 %. Ist diese Schwelle richtig, oder soll sie später nach `regelwerk/maschinenfelder.js` wandern?
