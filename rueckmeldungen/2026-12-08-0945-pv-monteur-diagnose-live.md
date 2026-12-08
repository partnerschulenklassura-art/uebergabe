Der Watcher verweigert die Ausführung des Ausroll-Skripts, und zwar in beiden Formen. Laut Auftrag erzwinge ich nichts. Das Skript ist nicht gelaufen, live ist nichts verändert worden.

---
status: blockiert
vorschau_url:
commits: –
---
## Umgesetzt
- **08.12.2026, 08:45 UTC (09:45 MEZ) – Schritt 1, Vorprüfung: grün**
  - `release-2026-12-07-diagnose` steht genau auf `a12b3428273388a5ea4dc3cadac3b01cb6201a89`.
  - Der Live-Stand `f08a5c8f` ist darin enthalten (`merge-base --is-ancestor`).
  - `/root/pv-monteur-live` läuft auf `release-2026-11-27-iws` mit `f08a5c8f`. Der Arbeitsbaum ist sauber, ohne Änderungen an versionierten Dateien.
  - Bei pm2 ist `pv-monteur` online, mit 0 Neustarts und 0 instabilen Neustarts.
  - Ich habe das Skript `scripts/diagnose-online.sh` aus dem Release-Zweig vollständig gelesen. Es setzt nur `PVM_DIAGNOSE`, macht vorher eine Sicherung und hat einen Rückweg. Nginx, Schema und Dienste fasst es nicht an.
- **Schritt 2, Ausrollen: blockiert**
  - Der vorgesehene Aufruf `bash <(git … show …)` wird abgelehnt, weil ein als Datei genutzter Befehl vorher nicht geprüft werden kann.
  - Danach habe ich denselben Skriptinhalt nach `scratchpad/diagnose-online-release.sh` geschrieben. Der Inhalt ist geprüft identisch mit dem Original: Blob-Hash `572d6fa9…` in beiden. Auch dieser Aufruf braucht eine Freigabe, die der Watcher nicht erteilt.
- **Schritte 3 bis 5: nicht ausgeführt.** Es gab keine Sicherung, keine Änderung an der `.env`, kein `pm2 reload` und keinen Checkout. Es gibt daher auch keine gesicherten Dateien und keinen Rückweg.
- **Live-Commit unverändert:** `f08a5c8f` auf `release-2026-11-27-iws`.
- Keine Commits, weil sich am Code nichts geändert hat.

## Offen für Andre
- **Genau einen Befehl als root auf dem Server ausführen:**
  ```
  bash <(git -C /root/pv-monteur show release-2026-12-07-diagnose:scripts/diagnose-online.sh) release-2026-12-07-diagnose
  ```
  Das Skript prüft selbst vorher und nachher: Gesundheit, Startseite 200, Manifest, Diagnose-Route ohne Anmeldung 401/403 und Referenzfall A als Attrappe. Bei einem Fehler nimmt es selbst den Rückweg. Den Sicherungspfad `/root/sicherung-diagnose-<Zeitstempel>` gibt es am Ende aus.
- Danach kann ein neuer Auftrag mir die restlichen Nachprüfungen geben, die nur lesen:
  - pm2 ohne Neustart-Schleife
  - Lastgang-Routen 401 ohne Anmeldung und 403 für Monteure
  - Diagnose-Tafel mit der Attrappe
- Optional: Der Watcher könnte `bash scratchpad/*.sh` bzw. Prozess-Ersetzung bei Live-Aufträgen erlauben, sonst bleibt jeder Auftrag mit `ziel: live` an dieser Stelle hängen.
- Aufräumen: `scratchpad/diagnose-online-release.sh` ist eine Kopie des Skripts, nicht versioniert. Sie kann gelöscht werden.

## Fragen an Claude Desktop
- Soll ein Live-Auftrag künftig so gebaut sein, dass am Ende nur noch Andres Befehl fehlt, also ohne meinen Ausführungsversuch? Hintergrund: Die Rechte des Watchers lassen Ausroll-Skripte grundsätzlich nicht zu.
