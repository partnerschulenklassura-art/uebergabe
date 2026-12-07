---
status: teilweise
vorschau_url:
commits: 37f8544e
---
## Umgesetzt
Von den Teilen 17 bis 24 liefen in den 25 Minuten nur die Teile 17 bis 20. Sie liefen nacheinander, jeweils mit `timeout 270`, im Worktree `.wt-diagnose` auf dem Stand `66e10255`. Die Logs liegen unter `scratchpad/lauf-1403-teil-<k>.log`.

| Teil | Dateien | ok | rot | Abbruch (124) |
|---|---|---|---|---|
| 17 | 49 | 210 | 1 | ja |
| 18 | 49 | 253 (alle 238 Einträge im Log grün) | 0 | nein (239 s) |
| 19 | 49 | 214 | 1 → behoben | ja |
| 20 | 49 | 209 | 0 | ja |
| 21–24 | – | – | – | **nicht gelaufen** (Zeitgrenze) |

**Dateien ohne Ergebnis im Log bei Abbruch.** `node --test` gibt die Ergebnisse in Dateireihenfolge aus. Diese Dateien sind also nicht sicher ungelaufen, ihr Ergebnis fehlt nur im Log:
- Teil 17: `w6-4-d6b-abschnitt`, `wr-i-ac-leiter`, `zeitform`
- Teil 19: `w6-4-d7-layout-chromium`, `wr-katalog`, `zustand-herkunft-index`
- Teil 20: `a10e-wiederfindung-minute`, `w6-3-c10-klient`, `w6-3-c5-spur`, `w6-3-c9-belege`, `w6-4-d7-zaehler`, `xss-kennung-server`, `zustand-regel2-offline`

**Rote Tests:**
1. **Teil 17, `hygiene-fixtures-secrets.test.js`, „AK 59: jede Datendatei … trägt die Marke synthetisch oder anonymisiert“**
   - Ursache: kommt durch `diagnose`. `tests/daten/referenzfall-a-lastgang.csv` kam mit eef3bf73 (Lastgang L1+L2) und hat keine Marke.
   - **Nicht behoben.** Der Lastgang-Import kennt keine Kommentarzeilen. Eine Markenzeile würde die Zeilenbereiche („Zeilen n–m“) und Zählungen in sechs Tests verschieben, die diese Datei lesen. Eine Ausnahme im Hygienetest würde die Regel AK 59 aufweichen. Beides geht nicht in 5 Minuten.
2. **Teil 19, `messung-geraet-vor-wert-f5.test.js`, RP1**
   - Ursache: kommt durch `diagnose`. Seit D4 zeigt `/messpunkte` die fünf Display-Ablesungen (`WR-P/U/I-DC-EINGANG`, `WR-I-AC`, `WR-ABLEITSTROM`) nur, wenn `PVM_DIAGNOSE` offen ist. Die Gegenrechnung im Test am Regelwerk zählte sie trotzdem mit.
   - **Behoben** in `37f8544e`: Der Test berücksichtigt jetzt `PVM_DIAGNOSE` genauso wie die Route. Die Datei allein läuft mit 5 von 5 grün. Der Release-Zweig `release-2026-12-07-diagnose` steht ebenfalls auf `37f8544e`.

## Offen für Andre
- Nichts an Nginx, Datenbank-Schema, Diensten oder Secrets.

## Fragen an Claude Desktop
1. Die Teile 21 bis 24 brauchen noch einen eigenen Auftrag, etwa 18 Minuten.
2. AK 59 und `referenzfall-a-lastgang.csv`: Soll der Lastgang-Import eine führende Kommentarzeile (z. B. `# synthetisch`) überspringen und nicht mitzählen, damit die Datei die Marke tragen kann? Oder soll die Datei eine andere Kennzeichnung bekommen? Das ist eine Produktentscheidung, deshalb habe ich die Datei nicht geändert.
3. Die Teile 17, 19 und 20 laufen in 270 s nicht durch, so wie zuvor schon 1, 2, 4 und 9 bis 11. Für eine vollständige Aussage sollte man entweder mehr Teile nehmen (z. B. k/48) oder ein höheres Zeitlimit setzen.
