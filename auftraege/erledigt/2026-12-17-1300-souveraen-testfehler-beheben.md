---
projekt: souveraen      # /root/souveraen
ziel: vorschau          # weiter auf feature/muss-vor-release, nicht mergen
bezug: 2026-12-17-1200-souveraen-muss-vor-release
---
# Was soll passieren
Claude Desktop hat den Debug-Build von `feature/muss-vor-release` (versionCode 26121701) im Emulator (Android 16, API 36) durchgetestet. Andre: „Alles muss funktionieren.“ Behebe die folgenden Fehler auf demselben Zweig, ein Commit je Punkt, mit Unit-Tests wo möglich. Nicht mergen, nichts hochladen.

## Kritisch
**K1 Notfall-Knopf / jeder Neustart schaltet den Schutz AUS.**
Ablauf im Test: Schutz an → „Notfall: Internet sofort sperren“ → „Sperren“. Ergebnis: Kill-Switch-Tunnel wird aufgebaut (Routen 0.0.0.0/0, ::/0) und 49 ms später wieder abgebaut; Status „Schutz ausgeschaltet“, Internet frei (ping 1.1.1.1 und DNS funktionieren). Diagnose-Log:
`FirewallSession: Paket-Lesefehler — Leseschleife beendet java.io.IOException: read failed: EBADF` → `Leseschleife unerwartet beendet — onFatalError()` → `stopSelf()`.
Ursache: `LocalFirewallVpnService.restartWithCurrentSettings()` schließt die alte Session; deren Leseschleife bekommt EBADF und ruft `onFatalError = { stopSelf() }` – das beendet die NEUE Session. Betrifft auch Moduswechsel, DNS-Server-Wechsel und Doppelstart.
Behebung: Fehler einer geschlossenen/abgelösten Session ignorieren (Flag `closed`, onFatalError nur wenn `session === this`), Leseschleife beim Schließen sauber beenden. Zusätzlich: Wenn der Notfall-Modus nicht aktiv wird, muss die UI das klar melden. Test für den Neustart-Pfad.

**K2 DNS-over-TLS funktioniert nie – immer Klartext-Fallback.**
Status zeigt dauerhaft „DNS-Verschlüsselung temporär nicht verfügbar — Fallback aktiv“. Log: `DotResolver: DoT-Resolve fehlgeschlagen … IllegalStateException: protect() fehlgeschlagen at DotResolver.getOrConnect(DotResolver.kt:39)`.
Ursache: `VpnService.protect()` auf einem unverbundenen `SSLSocket` aus `SSLSocketFactory.createSocket()` – der hat noch keinen Dateideskriptor, protect liefert false. Vom Test-PC aus sind 1.1.1.1:853 und 9.9.9.9:853 erreichbar.
Behebung: Erst einen Klartext-Socket mit Deskriptor erzeugen (z. B. `SocketChannel.open().socket()` oder `Socket()` + bind), protect, connect, dann mit `SSLSocketFactory.createSocket(plain, host, 853, true)` TLS darüberlegen; Hostname-Prüfung beibehalten. Außerdem Mullvad prüfen: eingetragen ist Host `doh.mullvad.net` / IP 194.242.2.2 – Mullvads DoT-Name ist laut deren Doku `dns.mullvad.net`, und 194.242.2.2:853 war vom Test-PC nicht erreichbar. Nur übernehmen, was du belegen kannst; sonst unter „Offen“. Der Fehler bestand schon auf `main`.

## Hoch
**H1 Ohne Token passiert beim Schutz-Schalter nichts.** `MainAppContent.kt` übergibt `onNoTokens = { }` leer, `noTokensEvent` wird nirgends in der UI gesammelt. Erwartet: klare Meldung („Kein Token – im Store aufladen“) und Sprung zum Store-Tab.
**H2 Nach Handy-Neustart ist der Schutz still aus**, wenn kein Always-on-VPN gesetzt ist. Kein Hinweis. Erwartet: nach BOOT_COMPLETED eine (neutral formulierte, siehe Zielgruppe) Benachrichtigung „Schutz ist aus – tippen zum Einschalten“, solange ein Token aktiv ist und der Schutz vor dem Neustart lief; kein automatischer VPN-Start ohne Always-on.
**H3 Google-Telemetrie durch Play Billing.** Im Gerät ist ein Job `com.google.android.datatransport.runtime.scheduling.jobscheduling.JobInfoSchedulerService` für Souverän geplant (kommt mit Billing 7). Der Kommentar in `app/build.gradle.kts:177` („kein Analytics/Tracking“) ist damit falsch. Prüfe per Abhängigkeitsbaum, woher datatransport kommt, ob es sich sauber ausschließen lässt, ohne Billing zu brechen. Falls nicht: Kommentar korrigieren und in `legal/datenschutz.html` offenlegen (Google Play Billing überträgt Nutzungs-/Diagnosedaten an Google).

## Mittel
- **M1** Zugriffe-Tab zeigt „114 von 1 Apps haben sensible Zugänge“ – Zähler/Nenner vertauscht oder falsch berechnet.
- **M2** Status-Kopf sagt „Alles in Ordnung / Souverän schützt dein Handy aktiv“, obwohl gleichzeitig die Private-DNS-Warnung („umgeht den Schutz“) oder der DNS-Fallback angezeigt wird. Kopf muss den schlechtesten Zustand widerspiegeln.
- **M3** Zähler „Versteckte Anfragen blockiert“ bleibt 0, obwohl im Test doubleclick.net, graph.facebook.com, dns.google, cloudflare-dns.com blockiert wurden. Prüfen und korrigieren.
- **M4** Reiter „Mehr“: Eintrag „Abo verwalten – Souverän-Jahresabo im Play Store verwalten“ ist ein Überbleibsel des alten Abo-Modells → entfernen.
- **M5** Onboarding: Text „Dein Datenverkehr verlässt dabei nie dein Gerät — alles wird lokal gefiltert“ widerspricht der neuen Datenschutzerklärung (DNS-Anfragen gehen an den Resolver) → ehrlich formulieren. Nummerierung inkonsistent („Schritt 2 von 5“ über „Schritt 1: VPN-Erlaubnis“, „Schritt 3 von 5“ über „Schritt 2: …“).
- **M6** Geräte-Integrität meldet „Alles in Ordnung“ auf einem Emulator mit `ro.debuggable=1`, `ro.kernel.qemu=1`, `ro.build.tags=dev-keys`. Diese Merkmale als Warnung erkennen (Emulator/Entwicklergerät).
- **M7** Private-DNS-Warnkarte sagt „Souverän verschlüsselt deine DNS-Anfragen selbst“ – erst nach K2 wahr; Text danach prüfen.

## Niedrig
- **N1** „Kaufen“ ohne erreichbares Google Play: nichts passiert. Meldung anzeigen („Google Play nicht erreichbar“).
- **N2** Store-Anzeige „aktiv noch 23:55:23“ zählt nicht herunter (prüfen, ob gewollt).

## Zusatz für den Test
Baue eine minimale Test-APK (eigenes Verzeichnis unter `/root/souveraen/testapps/`, nicht Teil der App) mit dem Paketnamen eines Eintrags aus der Stalkerware-Liste (assets), damit Claude Desktop die Erkennung im Emulator prüfen kann. Ablage: `/root/souveraen/testapps/out/stalkerware-test.apk`. Paketname in der Rückmeldung nennen.

# Abnahmekriterien
- `./gradlew testDebugUnitTest lintDebug assembleDebug` grün; Anzahl Tests nennen.
- Debug-APK unter `app/build/outputs/apk/debug/app-debug.apk` neu gebaut.
- Für K1/K2 in der Rückmeldung genau beschreiben, wie der Fix wirkt und welche Tests ihn absichern.
- Keine Secrets, `main` unverändert.
