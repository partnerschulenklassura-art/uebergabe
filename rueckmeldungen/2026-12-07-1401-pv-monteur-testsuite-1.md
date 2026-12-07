---
status: teilweise
vorschau_url:
commits:
---
## Umgesetzt
Ich habe die Tests im Worktree `.wt-diagnose` laufen lassen. Dort ist der Zweig `diagnose` ausgecheckt; er steht auf demselben Commit wie `release-2026-12-07-diagnose` (66e10255). Jeder Teil lief einzeln, nacheinander und nie parallel, mit `timeout 270`.

**Nur die Teile 1 bis 4 sind gelaufen, die Teile 5 bis 8 nicht.** Jeder Teil braucht rund 4,5 Minuten, und die 25 Minuten bis zur Rückmeldung waren nach Teil 4 aufgebraucht.

| Teil | Dateien | ok | rot | Abbruch |
|---|---|---|---|---|
| 1/24 | 50 | mindestens 101 (unvollständig) | unbekannt | ja (124) |
| 2/24 | 50 | 179 | 0 | ja (124) |
| 3/24 | 50 | 259 | 0 | nein (178 s) |
| 4/24 | 49 | 1 | 0 | ja (124) |
| 5–8/24 | – | – | – | nicht gelaufen |

- **Teil 1:** Die Ausgabe ging nicht in eine Datei und wurde abgeschnitten. Gesehen habe ich 101 ok-Zeilen und keine rote, aber ein großer Teil der Ausgabe fehlt. Ob Tests rot waren und welche Dateien nicht mehr liefen, kann ich daher nicht sagen. Dafür müsste Teil 1 noch einmal mit Logdatei laufen.
- **Teil 2, 16 Dateien ohne Ergebnis:** `skala-sichtbar-chromium`, `sync-wa-kette-3`, `sync-wc-fixrunde3-md`, `ue20-quittungen`, `v5a-abdruck`, `vorzustand-tueren`, `w2c-e-inventar`, `w3c-4-bewerte-komposition`, `w6-1b-beobachtungen-routen`, `w6-2b-befund-ticket-3`, `w6-3-c11-zweitbedingungen`, `w6-3-c6-gegenmenge`, `w6-3-d0c-wache`, `warteschlange-6`, `zaehle-vor-deploy-2`, `zwischenstand-wache` (alle `.test.js`).
- **Teil 4, 48 von 49 Dateien ohne Ergebnis:** Die erste Datei, `tests/a10b-e2e-erstpruefung.test.js`, war mit 245 s für einen einzigen Test grün, verbrauchte damit aber fast die ganze Zeit. Von den übrigen 48 Dateien (`a10g-klient-akte` bis `zahl-anzeige-rund`) kam kein Ergebnis an. Die volle Liste ergibt `node scratchpad/tl1401-auswertung.js 4 scratchpad/tl1401-teil4.log`.
- **Bedeutung von „ohne Ergebnis“:** `node --test` gibt die Ergebnisse in der sortierten Reihenfolge der Dateien aus. Eine langsame Datei hält deshalb alle späteren zurück. Die genannten Dateien sind beim Abbruch nicht mehr erschienen; sie können trotzdem teilweise gelaufen sein.
- **Rot und behoben:** Kein roter Test gesehen, also auch nichts behoben. Code ist unverändert, es gibt keinen Commit.
- **Hilfsdateien:** Die Logs (`scratchpad/tl1401-teil{2,3,4}.log`) und das Auswertungsskript (`scratchpad/tl1401-auswertung.js`, ordnet die Ergebnisse den Dateien zu) liegen im Hauptrepo. Sie sind nicht committet.

## Offen für Andre
- Nichts an Nginx, Datenbank-Schema, Systemdiensten oder Secrets.
- Den Hintergrundlauf für alle acht Teile hat die Rechtefreigabe abgelehnt, ebenso Logdateien unter `/tmp`. Deshalb lief jeder Teil einzeln im Vordergrund. Wenn der Hintergrundlauf erlaubt wird, laufen Teile 1 und 5 bis 8 ohne Unterbrechung durch.

## Fragen an Claude Desktop
1. Ist `a10b-e2e-erstpruefung` mit rund 245 s schon länger so langsam, oder ist das neu durch `diagnose`? Einen Vergleich mit `main` habe ich nicht gemacht. Bei dieser Dauer bricht Teil 4 mit `timeout 270` immer ab.
2. Soll ich Teil 1 (mit Logdatei) und die Teile 5 bis 8 in einem Folgeauftrag nachholen? Bei rund 4,5 min pro Teil passen höchstens fünf Teile in 25 Minuten.
3. Bei drei von vier Teilen reichen 270 s nicht. Soll für die Abnahme mit mehr Teilen gearbeitet werden (z. B. `k/48`) oder mit einem längeren Timeout?
