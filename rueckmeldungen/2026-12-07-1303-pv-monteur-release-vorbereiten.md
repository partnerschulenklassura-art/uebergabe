Teil 1 und Teil 2 laufen; ich melde mich, sobald Ergebnisse da sind.

Zeit für die Rückmeldung (22-Minuten-Grenze). Teil 2 läuft noch.

---
status: teilweise
vorschau_url:
commits: ec639ba4, cdbe418e
---
## Umgesetzt
- **Release-Zweig `release-2026-12-07-diagnose`** steht auf `ec639ba4` (Spitze von `diagnose`). Wie bei den bisherigen Releases ist das die Spitze des Arbeitszweigs. Der Live-Stand `f08a5c8f` (release-2026-11-27-iws) ist darin enthalten.
- **`scripts/diagnose-online.sh`** (`cdbe418e`), gebaut nach dem Muster von cockpit-online.sh, **nicht ausgeführt**. Es läuft in diesen Schritten:
  - **Vorprüfung:** Live-Stand im Release enthalten, Live-Baum sauber, `PVM_ANLAGENDATEN=an` (der Riegel wirkt nur zusammen damit), pm2 läuft, Gesundheit vorher.
  - **Sicherung:** Daten, `.env` und PM2-Umgebung.
  - **Auslieferung** nach `/root/pv-monteur-live`.
  - **Schalter:** `PVM_DIAGNOSE=an` in die `.env`, der Wert wird nicht ausgegeben. Danach `pm2 reload pv-monteur --update-env` und ein Vergleich, dass die übrige Umgebung unverändert ist.
  - **Gesundheit:** Gesundheits-Route, Startseite und Manifest.
  - **Probe mit Attrappe:** Die Diagnose-Route ohne Sitzung muss 401/403 liefern (bei geschlossenem Riegel wäre es 404). Dazu läuft Referenzfall A durch Lastgang-Import, Rechnung, Auslese und Urteil. Dabei wird nichts in den Bestand geschrieben.
  - **Rückweg bei Fehler:** `.env` zurück, vorheriger Zweig, Reload mit der gesicherten Umgebung, Prüfung auf 404.
  - Die Rechnung der Probe habe ich im Worktree laufen lassen: 4460 Reihen, 6 Regeln, 402 W/kWp, Σ 59,2 kW. Die Syntaxprüfung mit `bash -n` und ein Lauf des ganzen Skripts haben nicht stattgefunden (die Freigabe für `bash -n` fehlte).
- **Fehler behoben:** E11 (b) war rot, weil drei neue 400er-Codes aus `diagnose` nicht eingeordnet waren. Ich habe sie eingeordnet (`ec639ba4`), der Test ist jetzt grün.

**Testlage (`test:teil k/12`, je `timeout 300`)**

| Teil | Ergebnis | Rote Tests | Einschätzung |
|---|---|---|---|
| 1/12 | **Abbruch nach 300 s** (Code 124), 303 ok, 1 rot | E11 (b) Klassifizierungspflicht | **durch `diagnose`**, behoben (`ec639ba4`) |
| 2/12 | läuft noch, bisher 1 rot | BW-4 Begriffe-Wache (`tests/begriffe-wache.test.js:96`): 2376 statt 2163 Literale im Druck | **durch `diagnose`** (+213, sehr wahrscheinlich aus dem PDF-Anhang `pdf-diagnose.js`/`diagnose-block.js`). Die Wache ist **nicht** nachgezogen, weil die Zählbegründung eine Prüfung braucht. |
| 3–12/12 | **nicht gelaufen** | – | – |

- Teil 1 ist vor seinem Ende abgebrochen. Ob weitere Dateien von Teil 1 rot sind, ist offen.
- Mit rund 98 Dateien pro Teil reichen 300 s nicht. Schon im Lauf vom 27.11. endeten die Teile 5, 9 und 11 mit 124. Ich habe Teil 1 und 2 gleichzeitig laufen lassen, das hat Teil 1 vermutlich zusätzlich gebremst.
- Altlasten (aus früheren Commits bekannt, in diesem Lauf nicht neu bestätigt): `dateigrenzen` ist rot für `routes/benutzer.js` und `tests/kundenbetrieb-iws.test.js`.

**Commits auf `diagnose` seit dem Live-Stand** (älteste zuerst): 6764bc9f, 32084521, dc8f57c4 (Modulanzahl, noch nicht live), 76853ee7 (Merge), 5e9038db, 9e620e81, 53b20017, da7732ff, dd21366a, 49813951, 8c92bb01, 901478d5, eef3bf73, eb8896e2, e86a7a22, d2130f4e, cc0447f4, ca1d7052, 1415c6b0, c82413f9, 25326a83, fd48f504, 371ef6ed, 6366d67e, 91ca10a9, 95515a97, 8dea4d62, 4dbc4d49, a7324327, 80ad95da, de665ccb, 3687f5da, 405c6596, 578e994f, 7981e6c9, cdbe418e, ec639ba4

## Offen für Andre
- **Erst nach grüner Testlage (BW-4 und Teile 3–12)**, dann genau dieser Befehl:
  `bash <(git -C /root/pv-monteur show release-2026-12-07-diagnose:scripts/diagnose-online.sh) release-2026-12-07-diagnose #`
- **Freigaben:**
  - **`PVM_DIAGNOSE=an`:** Das Skript schreibt den Wert in `/root/pv-monteur-live/.env`. Das ist ein Eingriff in die `.env` und braucht deine Freigabe.
  - **Neuer Bestand `lastgaenge`:** eine JSON-Datei, die erst beim ersten Lastgang-Import entsteht. Kein Schema, keine Migration. Bei der Firmenlöschung wird sie mitgelöscht.
  - **Neue Vorgangs- und Aktenfelder (nur bei offenem Riegel):**
    - Akte: `wr_belegung`, `modul_vmpp`
    - Vorgang: `diagnose` (Serverfeld), `diagnose_wr_status`, `lastgang_angaben`, `ac_zuleitung`
    - Verschattungsangabe
    - Maschinenfelder `diagnose_*`
  - **Weiteres im Release:** Die Modulanzahl-Commits gehen mit live. Sie wirken hinter `PVM_ANLAGENDATEN`.
- Die Arbeitsanweisung, die der prime-Skill laden soll (`/home/andre/.claude/projects/-root/memory/arbeitsanweisungen.md`), gibt es nicht.

## Fragen an Claude Desktop
1. BW-4: Soll ich die Zahl der Literale im Druck um 213 anheben (2163 → 2376, mit Begründung „Ertragsdiagnose-Anhang, nur bei offenem Riegel“)? Oder sollen die Texte des Anhangs aus der Zählung herausgenommen werden?
2. Testlauf: Die Teile brauchen pro Teil mehr als 300 s. Für einen vollständigen Lauf schlage ich `k/24` oder ein höheres Zeitlimit vor, in einem eigenen Auftrag mit rund 2 h Budget. Ist das in Ordnung?

Teil 2 ist jetzt fertig: Er wurde nach 300 Sekunden abgebrochen (Code 124). Bis dahin liefen 355 Tests ohne Fehler, rot ist nur BW-4 (Begriffe-Wache). Einen neuen roten Test gibt es nicht. Die Rückmeldung oben gilt sonst unverändert. Neu ist nur die Zeile zu Teil 2:

| Teil | Ergebnis | Rote Tests | Einschätzung |
|---|---|---|---|
| 2/12 | **Abbruch nach 300 s**, 355 ok, 1 rot | BW-4 Begriffe-Wache: 2376 statt 2163 Literale im Druck | **durch `diagnose`**, nicht behoben (offen, siehe Frage 1) |

Wie Teil 1 ist auch Teil 2 nicht bis zum Ende gelaufen. Ob in den restlichen Dateien dieser beiden Teile noch etwas rot ist, bleibt offen. Die Teile 3 bis 12 sind gar nicht gelaufen.

Ich habe einen Hintergrund-Wächter gestartet, der auf die Zusammenfassung von Teil 1 warten sollte. Er wurde jetzt nach Ablauf seines Zeitlimits gestoppt. Eine Zusammenfassung konnte nie kommen, weil Teil 1 selbst vorher nach 300 Sekunden abgebrochen wurde. Ich starte ihn nicht neu. An den Ergebnissen ändert das nichts, die Rückmeldung oben gilt weiter.
