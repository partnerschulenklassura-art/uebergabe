---
projekt: souveraen      # /root/souveraen
ziel: vorschau          # nur Feature-Zweig, kein Release, kein Upload
bezug: 2026-12-17-1100-souveraen-fable-verbesserung
---
# Was soll passieren
Freigabe Andre 17.12.2026: „Ja, umsetzen“. Setze die Punkte 1–4 und 7 aus der Roadmap „Muss vor Release“ der Rückmeldung `2026-12-17-1100-souveraen-fable-verbesserung` um (liegt unter /root/uebergabe/rueckmeldungen/ – lies sie zuerst, dort stehen Datei-/Zeilenangaben).

Arbeite auf einem neuen Zweig `feature/muss-vor-release` (von `main`). Nicht nach `main` mergen, nichts hochladen, keine Release-AAB, kein Relay-Deployment. Committe nach jedem lauffähigen Punkt einzeln.

1. **Messenger per Build-Schalter abschalten** (z. B. `BuildConfig.MESSENGER_ENABLED = false`, Code bleibt erhalten):
   - Kein Relay-Abruf mehr: `RelayPullWorker`-Planung und Identitäts-Initialisierung in `MainActivity.kt:60-61` nur bei aktivem Schalter; auch Manifest-Einträge prüfen.
   - Messenger-Tab/-Einstiege ausblenden.
   - Pro-Kauf in der Oberfläche ebenfalls ausblenden (er schaltet nur den Messenger frei), Billing-Code für Token bleibt unverändert.
   - Rechtstexte anpassen: `legal/agb.html` (Pro-Passage, „abhörsicher und anonym“) und `legal/datenschutz.html:44,68,78`, sodass sie dem Stand ohne Messenger entsprechen.
   - M1 mitnehmen: Ein Keystore-Fehler darf die App nicht am Start hindern.
2. **targetSdk anheben:** Nur android-34 ist installiert (/opt/android-sdk). Installiere per sdkmanager die nötige Plattform. Ziel: 36, wenn mit vertretbarem Aufwand umsetzbar (Edge-to-Edge, Foreground-Service-Typen, Verhaltensänderungen), sonst 35 nach `MIGRATION_SDK35.md`. Begründe die Wahl. versionCode nach Schema YYMMDDcc erhöhen.
3. **H2 Blocklisten-Abgleich:** linearen Abgleich in `BlocklistManager.kt` durch Suffix-Lookup (HashSet, Domain schrittweise kürzen) ersetzen. Unit-Test mit Subdomains, Groß-/Kleinschreibung, abschließendem Punkt.
4. **H1 Private-DNS-Warnung:** Erkennen, ob Privates DNS (strikt) aktiv ist (`LinkProperties.isPrivateDnsActive` / `privateDnsServerName`), und eine verständliche Warnkarte mit Weg zur Einstellung zeigen. Zusätzlich bekannte DoH-Hosts sperren und die Firefox-Canary-Domain `use-application-dns.net` mit NXDOMAIN beantworten.
7. **Aufräumen:** Platzhalter-Domains und die pauschale Sperre von `facebook.com` in `BlocklistManager.kt` entfernen. `SignatureWhitelist.kt` mit echten Signatur-Fingerprints bekannter seriöser Apps füllen (mindestens Bitwarden, KeePassDX, Signal, Proton, Firefox) – nur Werte, die du belegen kannst, Quelle als Kommentar; was nicht belegbar ist, unter „Offen für Andre“.

Zum Schluss: `./gradlew testDebugUnitTest lintDebug assembleDebug` muss grün sein (Release-Build ist ohne PLAY_PUBLIC_KEY gesperrt – das ist so gewollt). `FEATURES.md` an die Änderungen anpassen.

# Abnahmekriterien
- Zweig `feature/muss-vor-release` mit einzelnen Commits je Punkt.
- Tests, Lint und Debug-Build grün; Anzahl Tests in der Rückmeldung.
- Kein Netzwerkaufruf an das Relay mehr im Standard-Build (per grep/Code-Pfad belegen).
- Rechtstexte ohne Messenger-/„abhörsicher“-Zusagen.
- Keine Secrets in Commits oder Rückmeldung; `main` unverändert.
