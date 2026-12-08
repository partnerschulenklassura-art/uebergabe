---
projekt: pv-monteur
ziel: live
bezug: 2026-12-07-2202-pv-monteur-einzeln-c-release
---
# Was soll passieren
**Freigabe von Andre (Chat, 08.12.2026 09:43): „ja bitte ausrollen auf dem Server“** – gilt für genau diesen Auftrag, einschließlich `PVM_DIAGNOSE=an` in der .env der Live-App und `pm2 reload pv-monteur`, so wie im Skript vorgesehen. Sonst nichts an Nginx, Cron, Diensten oder Secrets.

1. Vorher prüfen: `release-2026-12-07-diagnose` steht auf `a12b3428` (oder einem Nachfolger nur per Fast-Forward), Live-Stand `f08a5c8f` ist enthalten, Arbeitsbaum des Live-Verzeichnisses sauber.
2. Ausrollen mit dem vorgesehenen Skript:
   `bash <(git -C /root/pv-monteur show release-2026-12-07-diagnose:scripts/diagnose-online.sh) release-2026-12-07-diagnose`
   Den Wert aus der .env nicht ausgeben.
3. Danach prüfen: Gesundheitsprüfung grün, `pm2` zeigt `pv-monteur` online ohne Neustart-Schleife, Startseite liefert 200, Lastgang-Routen ohne Anmeldung 401, Monteur 403; Diagnose-Tafel mit Attrappe/Referenzfall A (Testinstanz, nicht in Kundendaten) wie in den Tests.
4. Läuft etwas schief: Rückweg des Skripts nutzen, Live-Stand wiederherstellen, Ursache melden – nicht improvisieren.
5. Rückmeldung: Ergebnis jedes Schritts, Uhrzeit, gesicherte Dateien (Pfade), Live-Commit.

Lassen die Rechte des Watchers einen Schritt nicht zu: nichts erzwingen, sondern unter „Offen für Andre“ genau den einen Befehl nennen, den Andre ausführen muss.

# Abnahmekriterien
- Live-App läuft auf dem Release-Stand mit offenem `PVM_DIAGNOSE`, alle Nachprüfungen grün, oder sauberer Rückweg mit Begründung.
