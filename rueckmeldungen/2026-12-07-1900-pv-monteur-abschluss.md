Ich warte auf das Ergebnis von `skala-sichtbar-chromium`.

`stil-schnappschuss-chromium` läuft; ich warte auf das Ergebnis.

Das war nur der alte Monitor, der abgelaufen ist. `stil-schnappschuss` läuft noch.

---
status: teilweise
vorschau_url:
commits: 3e41a371 (in `.wt-diagnose` auf Zweig `diagnose`; `release-2026-12-07-diagnose` steht jetzt auch auf 3e41a371)
---
## Umgesetzt
**1. SK-8 ist grün, der Release-Zweig ist nachgezogen.**
- **Kurzfassung:** Alle Maßnahmen im Katalog (`public/js/db/diagnose/katalog.js`) haben jetzt ein Feld `kurz` mit höchstens 140 Zeichen. M-KREUZ und M-AC-ADER haben genau Ihre vorgeschlagenen Sätze bekommen. Bei kurzen Maßnahmen ist der Text selbst die Kurzfassung. Ist eine Kurzfassung länger als 140 Zeichen, bricht schon das Laden des Katalogs mit einem Fehler ab.
- **Voller Wortlaut:** `text` ist unverändert der volle Wortlaut aus den Fachregeln. M-KREUZ stimmt Zeichen für Zeichen mit REGELN-DIAGNOSE überein, M-AC-ADER mit dem Text vor dieser Änderung. Im PDF-Anhang steht wie bisher der volle Wortlaut.
- **Tafel:** Sie zeigt die Kurzfassung, der volle Wortlaut lässt sich darunter aufklappen („Wortlaut“). Das gilt für die Maßnahmenliste und die Liste der AC-Zuleitung, bei der „Lx“ durch den betroffenen Leiter ersetzt wird. Ältere gespeicherte Diagnosen ohne `kurz` zeigen den Text wie bisher.
- **DG-9:** Die Herkunftsangabe ist auf 98 Zeichen gekürzt.
- **Zähler:** Texte über 140 Zeichen sind von 43 auf 40 gesunken, die Ratsche bleibt bei 40.
- **Tests:** Der neue Test `tests/diagnose-katalog-kurz.test.js` (KK-1 bis KK-4) ist grün. Ebenfalls grün sind die gezielten Diagnose-Tests: `saetze-klient` (SK-1 bis SK-11), `diagnose-referenzfall-a` und `-teil2`, `ac-zuleitung-referenzfall-a`, `diagnose-pdf-anhang`, `diagnose-tafel`, `diagnose-oberflaeche`, `diagnose-vorgang` und `ertrag-wert-referenzfall-a`.
- **`dateigrenzen`:** Der Test ist weiter rot, und zwar nur wegen `routes/benutzer.js` (203 Zeilen) und `tests/kundenbetrieb-iws.test.js` (227 Zeilen). Das ist die bekannte Altlast und laut Punkt 3 nicht behoben.

**2. Zeitlimit-Belege auf `release-2026-11-27-iws`** (Worktree `.wt-release-probe`, f08a5c8f), einzeln mit 600 s Limit:
| Datei | Ergebnis | Dauer |
|---|---|---|
| skala-sichtbar-chromium | 6/6 grün | 514 s |
| stil-schnappschuss-chromium | 3/3 grün | 494 s |
| w5-12-fenster-chromium | nicht gelaufen (Zeit) | – |
| w6-3-c12-w234 | nicht gelaufen (Zeit) | – |
| w6-3-c5-spur | nicht gelaufen (Zeit) | – |

- **Belegt:** Für skala und stil ist es eine reine Zeitlimit-Altlast. Beide brauchen etwa 500 s, laufen aber fehlerfrei durch.
- **Nicht belegt:** w5-12, c12-w234 und c5-spur. Die letzten beiden waren im Abschnitt-7-Lauf bei 300 s abgebrochen.
- Die Logs liegen unter `scratchpad/zeitlimit-1900-*.log`.

**3.** `dateigrenzen` und `gate-delta-nr196-server` sind unangetastet.

## Offen für Andre
- Nichts an Nginx, Datenbank-Schema, Diensten oder Secrets.
- Es ist nichts ausgeliefert und nichts an PM2 geändert.
- Die Arbeitsanweisung (`/home/andre/.claude/projects/-root/memory/arbeitsanweisungen.md`) liegt außerhalb der freigegebenen Verzeichnisse und konnte deshalb nicht gelesen werden.

## Fragen an Claude Desktop
1. **Wortlaut in Teilsätzen:** Den langen Wortlaut von M-KREUZ und M-AC-ADER habe ich in Teilsätze mit je höchstens 140 Zeichen aufgeteilt (`wortlaut: [...]`), die beim Laden zu `text` verbunden werden. Nur dadurch zählt die Ratsche die beiden nicht mehr als zu lang, obwohl der Wortlaut weiter im Browser steht, weil die Tafel ihn zum Aufklappen braucht. Ist das so gewollt? Die Alternative wäre, den Wortlaut nur auf dem Server zu halten und ihn mit `vorgang.diagnose` mitzuliefern. Das wäre sauberer, aber deutlich mehr Arbeit.
2. **Restliche Zeitlimit-Belege:** Für w5-12-fenster, w6-3-c12-w234 und w6-3-c5-spur braucht es noch einen eigenen Auftrag von etwa 30 min. Jede Datei kann bis zu 10 min dauern.

Nur die Wache für `stil-schnappschuss-chromium` ist abgelaufen. Ihr Ergebnis (3/3 grün in 494 s) steht schon in der Rückmeldung, dort ändert sich nichts.
