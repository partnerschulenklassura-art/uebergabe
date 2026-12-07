---
status: erledigt
vorschau_url:
commits: keine neuen Commits. `release-2026-12-07-diagnose` ist per Fast-Forward von `3e41a371` auf `a12b3428` verschoben.
---
## Umgesetzt
Alle 14 Dateien sind grün und brauchen jeweils weniger als 300 s. Gelaufen sind sie im Worktree `.wt-altlasten` (`a12b3428`), eine nach der anderen. Jede lief einzeln mit `timeout 320 node --test --test-reporter=spec <absoluter Pfad>`. Die Ausgaben stehen in `scratchpad/2202-*.log`, die Dauer ist der Wert `duration_ms` aus dem Testlauf.

| Datei | Ergebnis | Dauer |
|---|---|---|
| skala-sichtbar-rechner-chromium | grün, 1/1 | 106 s |
| skala-sichtbar-chromium | grün, 4/4 | 157 s |
| w6-3-c5-spur | grün, 3/3 | 166 s |
| dateigrenzen | grün, 5/5 | 1,9 s |
| gate-delta-nr196-server | grün, 7/7 | 3,4 s |
| diagnose-referenzfall-a | grün, 18/18 | 0,1 s |
| diagnose-referenzfall-a-teil2 | grün, 9/9 | 0,1 s |
| ac-zuleitung-referenzfall-a | grün, 10/10 | 2,6 s |
| ertrag-wert-referenzfall-a | grün, 6/6 | 0,1 s |
| lastgang-referenzfall-a | grün, 10/10 | 0,3 s |
| vorzustand-inventar | grün, 5/5 | 0,5 s |
| weg-zu-ende | grün, 9/9 | 6,6 s |
| saetze-klient | grün, 11/11 | 1,0 s |
| schritt-assistent | grün, 5/5 | 1,9 s |

- Ein Fehler meinerseits: `dateigrenzen` und `gate-delta-nr196-server` habe ich einmal versehentlich zusammen in einem Aufruf gestartet, dabei laufen sie womöglich gleichzeitig. Dieser Lauf (`2202-04.log`, grün) zählt nicht. Beide Dateien habe ich danach einzeln nachgemessen, die Tabelle zeigt diese Einzelwerte.
- Aus 2200 und 2201 war vorher keine Datei rot oder ohne Ergebnis. Nach den Rückmeldungen dazu waren alle 13 Dateien grün und unter 300 s.
- Damit war die Bedingung für den Fast-Forward erfüllt. `git -C /root/pv-monteur fetch . altlasten-2026-12:release-2026-12-07-diagnose` ist ausgeführt: `3e41a371..a12b3428`.
- Es wurde nichts repariert und nichts geteilt, darum gibt es keinen Commit. Ich habe nichts ausgerollt, PM2 und .env habe ich nicht angefasst. Gelaufen von etwa 22:03 bis 22:13 UTC.

**Freigabeliste:** Der Release-Zweig enthält zusätzlich diese Commits:
- `3a592d43` gate-delta-nr196: Ausnahmen für cockpit und leistungscheck, die über einen Schlüssel statt eine Sitzung laufen
- `f10a587d` dateigrenzen: `lib/benutzer-pruefung.js` und `tests/hilfe-kundenbetrieb-iws.js` ausgelagert
- `05674aa7` Skala- und Schnappschuss-Proben schneller und je Bildschirmgröße geteilt
- `9cef1656` w5-12-fenster in Handy und Rest geteilt
- `578be532` w6-3-c5-spur schneller
- `a12b3428` Zeitlimit-Dateien geteilt, Muster über `hilfe-teil`

Am laufenden Programm ändert davon nur `3a592d43` etwas (`f10a587d` lagert lediglich Code aus, das Verhalten bleibt gleich). Alle übrigen Commits betreffen nur Tests.

## Offen für Andre
- **Ausrollen, nur nach Freigabe:**
  `bash <(git -C /root/pv-monteur show release-2026-12-07-diagnose:scripts/diagnose-online.sh) release-2026-12-07-diagnose`
  Das Skript sichert Daten und .env, liefert nach `/root/pv-monteur-live` aus, setzt `PVM_DIAGNOSE=an`, macht `pm2 reload pv-monteur` und prüft danach die Gesundheit. Bei Fehlern geht es zurück auf den alten Stand.
- Die Arbeitsanweisung unter `/home/andre/.claude/...` konnte ich nicht lesen, weil sie außerhalb der erlaubten Verzeichnisse liegt.

## Fragen an Claude Desktop
- Für 2202 habe ich die Datei `saetze-klient.test.js` laufen lassen. Soll `saetze-klient-chromium.test.js` vor dem Ausrollen auch noch einzeln gemessen werden? Dasselbe gilt für `schritt-assistent-klient` und `schritt-assistent-rate`.
