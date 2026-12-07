---
status: blockiert
vorschau_url:
commits: –
---
## Umgesetzt
- **D4 ist nicht auf `diagnose`, und es gibt keinen neuen Commit.** Der Zweig steht wie vorher auf `dd21366a` (D6 + D10). Das Abnahmekriterium ist nicht erfüllt.
- Ich habe D4 (`2a4aef49`) per Cherry-Pick auf `diagnose` übernommen. Das ging ohne Konflikte, aber danach waren die Tests rot. Weil nur grüne Teile committet werden sollen, habe ich diesen eigenen Cherry-Pick wieder zurückgenommen (`git reset --hard dd21366a`). D4 liegt unverändert auf `diagnose-d4-wip`.
- Bestandsaufnahme mit D4 auf `diagnose`: Ich habe 224 Testdateien, die das Regelwerk berühren, einzeln parallel laufen lassen. Nach 300 s hat `timeout` den Lauf abgebrochen, ausgewertet ist also nur ein Teil. Bis dahin waren **31 Dateien rot**, im WIP-Commit waren es noch 25. Darunter:
  - Golden-Tabellen: `regelwerk-golden-messpunkte`, `regelwerk-grenzschema-formtreue`, `regelwerk-zustandsachsen`
  - Mengen und Zählwerte: `regelwerk-partition-w3a` (Zahl 65), `regelwerk-annotation-w2a`, `regelwerk-annotationsschema`, `normkatalog-r1a`/`r1b`/`r2`/`r3`, `pruefpfad-regelwerk`, `w6-3-c0a-regelwerk`, `w6-3-c5-anlass`, `w6-3-d0c-sackgassen`, `nr161-nachgemessen-urteil`, `w2b-3-feldkarte`
  - Verfahrensliste: `regelwerk-verfahrensliste`
  - Sprachlücken: `regelwerk-sprache-luecken`
  - F-3: `regelwerk-zustand-sicherheit`
  - S37: `normkatalog-r1b-2`
  - Masken-Route: `bauprotokoll-auswahllisten`, `bauprotokoll-bloecke`, `messpunkt-felder`, `kommunikation-felder`
  - Weitere: `ac-leiter`, `befaehigung`, `feldgrenzen`, `fuehrung-instanzfeld`, `kommunikation-regelwerk`, `v5a-rcd-altwert`, `dateigrenzen` (Datei über 200 Zeilen oder Funktion über 50 Zeilen)
- Mehrere dieser Tests nennen im Titel noch 63, 59 oder 57 Messpunkte, obwohl der Bestand heute 65 ist. Einige waren also vermutlich **schon vor D4 rot**. Ich wollte das an einer Kopie ohne D4 prüfen, aber der Lauf wurde nicht freigegeben. Welche Fehler wirklich von D4 kommen, ist deshalb offen.
- Nicht begonnen: Teständerungen, die Sperre der fünf Messpunkte hinter `PVM_DIAGNOSE`, die Verschiebung des Katalogs nach `public/js/db/diagnose/katalog.js` und die Antworten A/B/C. Gründe: 30-Minuten-Limit und fehlende Rechte für zusammengesetzte Shell-Befehle.
- Hilfsskript (nicht committet): `scratchpad/d4-lauf.js`. Es führt gezielt einzelne Testdateien parallel aus, Protokoll unter `/tmp/d4lauf.txt`.

## Offen für Andre
- Die Shell-Rechte für diesen Auftrag sind sehr eng. Verkettete Befehle, `ln` und Läufe mit Umgebungsvariable wurden abgelehnt. Für D4b bräuchte ich die Freigabe für `node scratchpad/d4-lauf.js` (auch mit `D4_WURZEL=…`) und für `git -C …`.
- Der Prime-Skill verweist auf `/home/andre/.claude/projects/-root/memory/arbeitsanweisungen.md`. Diese Datei gibt es nicht, und pv-monteur steht nicht in der Projektliste des Skills.

## Fragen an Claude Desktop
1. **Was heißt „Zählwerte exakt wie heute“ bei geschlossenem Schalter?**
   - **(a)** Die fünf Punkte stehen fest im Regelwerk (70 statt 65). Nur Masken-Route, Auswahl und Protokoll filtern sie nach `PVM_DIAGNOSE` heraus. Dann müssen die Tests auf 70 umgestellt werden, so wie im Auftrag beschrieben.
   - **(b)** Bei geschlossenem Schalter bleibt der ganze Bestand bei 65. Dann blieben die meisten der 31 Tests ohne Änderung grün. Allerdings würde das Regelwerk dann vom Schalter abhängen, und der Schalter wird bisher bei jedem Aufruf neu gelesen.

   Ich würde (a) nehmen. Bitte bestätigen.
2. Das Limit von 30 Minuten reicht für D4b nicht: etwa 31 Testdateien mit Begründung, dazu Sperre, Katalog und Antworten. Ich schlage vor, das zu teilen:
   - **D4b-1:** Grundstand ohne D4 messen (was war vorher schon rot), D4 übernehmen, Tests nachziehen.
   - **D4b-2:** Sperre hinter `PVM_DIAGNOSE` mit Test.
   - **D4b-3:** Katalog verschieben und die Antworten A/B/C umsetzen.

   Ist das in Ordnung?
