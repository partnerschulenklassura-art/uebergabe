Der volle Abnahme-Build (`testDebugUnitTest lintDebug assembleDebug`) läuft; danach schreibe ich die Rückmeldung.

---
status: teilweise
vorschau_url:
commits: d26d8dd, b3749d0, 84ec2a5, 77deb71, 6f5fcd3, cdddd5c, e5166d0, 9417e25, 6ac053a, c0248b2, fb57a12, c8e5aff, 5f04d0e, a7a56f9, a418b7e
---
## Umgesetzt

Alles liegt auf `feature/muss-vor-release`, ein Commit je Punkt. Nichts gemergt, nichts hochgeladen, `main` ist unverändert.

**Abnahme:** `./gradlew testDebugUnitTest lintDebug assembleDebug` läuft grün (BUILD SUCCESSFUL). 150 Unit-Tests in 25 Klassen ohne Fehler, davon 35 neu. Die Debug-APK ist neu gebaut: `app/build/outputs/apk/debug/app-debug.apk`. Im Emulator habe ich nichts geprüft, das steht noch aus.

Der Status ist „teilweise“, weil ich Mullvad (K2) und den Ausschluss von datatransport (H3) nicht klären konnte. Dazu steht mehr unter „Offen“.

**K1 – Notfall-Knopf und jeder Neustart schalten den Schutz nicht mehr aus (d26d8dd)**
- **Wie der Fix wirkt:**
  - `FirewallSession` hat jetzt ein Flag `closed`. `close()` setzt es, bevor der Tunnel-Deskriptor geschlossen wird, und beendet die Leseschleife.
  - Die Leseschleife (neu: `net/TunReadLoop.kt`) wertet Lesefehler nach dem Schließen, also den EBADF, als erwartet und meldet nichts.
  - Der Dienst stoppt nur noch, wenn der Fehler von der aktuellen, offenen Session kommt (`FirewallSession.isCurrent`). Die Prüfung läuft im Haupt-Thread.
  - Die neue Session wird zugewiesen, bevor sie geöffnet wird. So zählt ein Aufbaufehler auch wirklich als Fehler der aktuellen Session.
  - Das gilt für den Notfall-Knopf, den Moduswechsel, den DNS-Wechsel und den Doppelstart, die alle über `restartWithCurrentSettings()` laufen.
- **Rückmeldung in der Oberfläche:** Der Dienst meldet jetzt, welcher Modus tatsächlich steht (`activeMode`). `KillSwitchVerifier` wartet bis zu 20 s, bis der Kill-Switch-Tunnel steht, und prüft dann, ob er 1,5 s stabil bleibt. Erst danach erscheint „Notfall-Sperre aktiv“. Sonst bleibt die Meldung stehen: „Notfall-Sperre konnte NICHT eingeschaltet werden — Internet ist frei …“. Vorher kam die Erfolgsmeldung sofort, ohne Prüfung.
- **Tests:**
  - `TunReadLoopTest`: EBADF nach dem Schließen wird nicht gemeldet; EBADF und EOF ohne Schließen werden gemeldet.
  - `FirewallSessionRestartTest` (Neustart-Pfad): Nach dem Wechsel gilt nur die neue Session als aktuell; eine geschlossene Session meldet keinen Fehler.
  - `KillSwitchVerifierTest`: Aufbau mit Abbau 49 ms später wird als Fehlschlag erkannt; stabiler Aufbau als Erfolg; Timeout.
  - Den echten Tunnelaufbau kann Robolectric nicht ausführen. Das muss im Emulator geprüft werden.

**K2 – DNS-over-TLS (b3749d0)**
- **Wie der Fix wirkt:** Neu ist `net/DotSocketConnector.kt`. Er legt zuerst einen normalen Socket an und bindet ihn, damit er einen Deskriptor hat. Dann folgen `protect()`, das Verbinden und erst danach TLS mit `createSocket(plain, host, 853, true)`.
- Die Hostname-Prüfung bleibt doppelt: über die HTTPS-Endpunktprüfung und zusätzlich über den Standard-`HostnameVerifier`.
- **Tests (`DotSocketConnectorTest`):**
  - `protect()` bekommt einen gebundenen, noch unverbundenen Socket, und TLS liegt auf genau diesem Socket.
  - Wenn `protect()` false liefert, gibt es keinen Verbindungsaufbau und der Socket ist geschlossen.
  - Ein Server ohne TLS führt zu einem Fehler, nicht zu Klartext.

**Hoch**
- **H1 (84ec2a5):** Ohne Token springt die App in den Store-Tab und zeigt „Kein Token – im Store aufladen …“. Test: `TokenOrchestratorTest`.
- **H2 (77deb71):** Nach einem Neustart des Handys erscheint die neutrale Benachrichtigung „Schutz ist aus – tippen zum Einschalten“. Bedingungen:
  - Der Schutz lief vorher und wurde nicht vom Nutzer gestoppt.
  - Ein Token ist aktiv.
  - Nach 6 s Wartezeit läuft kein Always-on-VPN.

  Ein Tippen öffnet nur die App, das VPN startet nicht automatisch. Dafür ist die neue Berechtigung `RECEIVE_BOOT_COMPLETED` nötig. Test: `BootNoticeTest`.
- **H3 (6f5fcd3):** Laut Abhängigkeitsbaum bringt `billing:7.0.0` direkt `datatransport` (transport-api, -runtime, -backend-cct) und `firebase-encoders` mit. Ich habe nichts ausgeschlossen. Stattdessen:
  - Kommentar in `app/build.gradle.kts` korrigiert.
  - `legal/datenschutz.html` ergänzt: neuer Abschnitt 5 (4), angepasster Hinweiskasten oben, Liste „kein Firebase“ präzisiert, `RECEIVE_BOOT_COMPLETED` in der Berechtigungstabelle.

**Mittel**
- **M1 (cdddd5c):** Beide Zahlen zählen jetzt dieselben Apps, und jede App zählt nur einmal. Vorher stand oben die Summe über alle Kategorien inklusive System-Apps, unten nur die Nutzer-Apps. Test: `PermissionAuditReportTest`.
- **M2 (e5166d0):** Der Status-Kopf zeigt den schlechtesten Zustand. Reihenfolge: aus → „Schutz wird umgangen“ (Privates DNS) → Hinweise → DNS ausgefallen → DNS-Fallback → „Alles in Ordnung“. Test: `HeroStatusTest`.
- **M3 (9417e25):**
  - **Ursache:** Den Fehler selbst habe ich nicht nachgestellt. Die wahrscheinliche Ursache: Der Zähler lag im ViewModel. Wird die App per Zurück-Taste geschlossen, gehen alle Blockierungen verloren, die ohne geöffnete Oberfläche passieren.
  - **Fix:** Der Dienst führt den Zähler jetzt selbst (`BlockedCounter`) und speichert ihn lokal pro Tag. Gezählt werden blockierte DNS-Anfragen, nicht mehr einzelne Pakete im Kill-Switch.
  - **Test:** `BlockedCounterTest`, mit den vier Testdomains.
- **M4 (6ac053a):** Eintrag „Abo verwalten“ entfernt.
- **M5 (c0248b2):** Der VPN-Text im Onboarding sagt jetzt ehrlich, dass nicht blockierte DNS-Anfragen an den gewählten Anbieter gehen. „Schritt N:“ steht nur noch oben im Kopf. Dieselbe falsche Aussage stand auch in `PaywallScreen.kt` und ist dort mitkorrigiert. Die Datei sieht nach ungenutztem Code aus.
- **M6 (fb57a12):** Neu ist `DevicePropertyCheck`. Er warnt bei `ro.kernel.qemu=1` oder `ro.boot.qemu=1`, bei `ro.debuggable=1`, `ro.secure=0`, Build-Typ `eng` oder `userdebug` und bei `dev-keys`. Die Werte werden über `getprop` gelesen. Test: `DevicePropertyCheckTest`.
- **M7 (c8e5aff):** Die Karte sagt jetzt: DoT zum gewählten Anbieter, außer bei „Plain UDP“ oder solange der Status einen Fallback meldet.

**Niedrig**
- **N1 (5f04d0e):** „Kaufen“ ist immer antippbar. Startet der Kauf nicht, erscheint „Google Play nicht erreichbar …“, und die App versucht im Hintergrund erneut zu verbinden. Test: `PurchaseMessagesTest`.
- **N2 (a7a56f9):** Das war nicht gewollt: Die Anzeige wurde nur beim Neuzeichnen berechnet. Sie zählt jetzt jede Sekunde herunter.

**Test-APK (a418b7e):** Paketname **`apk.keylogger`**, ein Eintrag aus `stalkerware_indicators.json`. Die APK ist eine Attrappe ohne Code und ohne Berechtigungen und liegt unter `/root/souveraen/testapps/out/stalkerware-test.apk`. Der Quellcode liegt in `testapps/stalkerware-test/`; APKs werden wegen `.gitignore` nicht committet.

## Offen für Andre
- **Mullvad (K2):** Unverändert eingetragen sind `doh.mullvad.net` / 194.242.2.2. Ich konnte nicht belegen, was stimmt: Der TLS-Test vom Server aus und der Abruf der Mullvad-Doku waren in dieser Sitzung nicht freigegeben. Bitte prüfen und dann Host und IP in `FirewallSession.buildResolver` anpassen, zum Beispiel `dns.mullvad.net`. Solange das ungeklärt ist, landet Mullvad vermutlich im Fallback.
- **H3:** Ob sich `datatransport` per `exclude` entfernen lässt, ohne den Kauf zu brechen, ist ungeprüft. Ein Versuch bräuchte einen Kauftest auf einem echten Gerät. Außerdem widerspricht die Bibliothek Datenschutz-Maxime 2 in `CLAUDE.md` („keine externen Analytics-Bibliotheken“). Zu entscheiden ist: offenlegen und behalten (Stand jetzt) oder Ausschluss testen. Die geänderte `legal/datenschutz.html` muss auch auf der Website erscheinen, deren Adresse die App als Datenschutz-Link öffnet.
- **H2:** Die neue Berechtigung `RECEIVE_BOOT_COMPLETED` muss auch in der Play-Console-Datensicherheitsangabe stehen, falls dort Berechtigungen beschrieben werden.
- In `SESSION_LOG.md` und `keystore.properties.example` lagen schon vorher nicht committete Änderungen. Dazu kommen die untracked Datei `MIGRATION_SDK35.md` und ein von meinen Builds angelegter Ordner `.kotlin/`. Nichts davon habe ich angefasst oder committet.

## Fragen an Claude Desktop
1. Bitte im Emulator nachprüfen:
   - **K1:** Schutz an → Notfall → Sperren. Erwartet: Tunnel bleibt, Meldung „Notfall-Sperre aktiv“, `ping 1.1.1.1` schlägt fehl. Danach Moduswechsel und DNS-Wechsel bei laufendem Schutz.
   - **K2:** Mit Cloudflare und Quad9 sollte der Fallback-Hinweis verschwinden.
   - **M6:** Die Integritätsprüfung sollte „Emulator erkannt“, „Entwicklergerät“ und „dev-keys“ melden.
2. Zu **M3:** Wurden die vier Domains bei geöffneter App blockiert oder während sie im Hintergrund oder geschlossen war? Falls der Zähler bei geöffneter App 0 blieb, gibt es eine zweite Ursache, die ich nicht gefunden habe.
3. **Stalkerware-Test:** `adb install testapps/out/stalkerware-test.apk`, dann „Mehr → Stalkerware-Prüfung“. Erwartet wird der Fund „Bekannte Spionage-App gefunden“ für `apk.keylogger`. Danach `adb uninstall apk.keylogger`.
