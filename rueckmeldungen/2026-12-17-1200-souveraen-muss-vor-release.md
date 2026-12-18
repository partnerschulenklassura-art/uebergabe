---
status: teilweise
vorschau_url: –
commits: 33c8502, 0328f16, 034ea3c, e462373, 9465742, 49caae0
---
## Umgesetzt

Alles liegt auf dem Zweig `feature/muss-vor-release`, ein Commit je Punkt. `main` ist unverändert (74b86dc). Hochgeladen, gemergt oder als Release gebaut wurde nichts.

Der Befehl `./gradlew testDebugUnitTest lintDebug assembleDebug` läuft durch: **115 Tests**, 0 Fehlschläge (vorher 98, 17 neu). Lint meldet 0 Fehler und 126 Warnungen, der Debug-Build klappt. Auf einem Gerät ist noch nichts getestet.

**1. Messenger per Build-Schalter abgeschaltet (33c8502)**
- Neuer Schalter `BuildConfig.MESSENGER_ENABLED`, standardmäßig `false`. Mit `-PMESSENGER_ENABLED=true` lässt er sich einschalten. Der Messenger-Code bleibt im Repo.
- **Kein Relay-Abruf mehr im Standard-Build.** Das ist an drei Stellen im Code gesichert:
  - `MainActivity.kt:61`: Schlüssel-Erzeugung und Abruf-Planung laufen nur bei aktivem Schalter. Sonst wird ein noch geplanter Abruf aus älteren Builds gelöscht.
  - `RelayPullWorker.kt:29`: Der Abruf-Job bricht ohne Schalter sofort ab.
  - `RelayClient.kt:35,52`: Senden und Abholen kehren ohne Netzaufruf zurück.
  - Im erzeugten `BuildConfig` steht `MESSENGER_ENABLED = false`.
- Manifest: Für den Standard-Build entfernt eine Zusatzdatei (`src/noMessenger/AndroidManifest.xml`) die Kamera-Berechtigung und den QR-Scanner. Im zusammengeführten Manifest ist beides nicht mehr enthalten.
- Der Nachrichten-Tab und der Pro-Kauf im Store sind ausgeblendet, der Text im Store-Eintrag ist angepasst. Der Billing-Code ist unverändert.
- Rechtstexte:
  - `agb.html`: Pro-Passage und „abhörsicher und anonym“ entfernt.
  - `datenschutz.html`: Statt „ausschließlich lokal“ steht dort jetzt ehrlich, was nach außen geht. Das sind nicht blockierte DNS-Anfragen an den gewählten Resolver und die Kaufabwicklung über Google Play. Die Berechtigungstabelle ist ergänzt, das Datum steht auf 17.12.2026.
- M1: Ein Keystore- oder Tink-Fehler verhindert den App-Start nicht mehr. Der unbenutzte `MasterKey` ist entfernt.

**3. Blocklisten-Abgleich (0328f16)**
- Der neue `DomainSuffixMatcher` kürzt die angefragte Domain Stück für Stück und prüft jede Stufe direkt in der Liste. Der Aufwand hängt damit nicht mehr von den 270.336 Einträgen ab.
- Groß-/Kleinschreibung und ein abschließender Punkt werden vereinheitlicht. Der Link-Schutz nutzt denselben Abgleich.
- 11 Tests: Subdomains, Schreibweise, abschließender Punkt, ähnliche Domains, Vorrang der Listen und ein Lasttest mit 270.000 Einträgen.

**4. Private-DNS-Warnung (034ea3c)**
- `PrivateDnsMonitor` erkennt über `privateDnsServerName`, ob „Privates DNS“ fest auf einen Anbieter gestellt ist (ab Android 9).
- Der Status-Tab zeigt dann eine rote Warnkarte mit dem Weg zur Einstellung (Standard-Android und Samsung) und einem Knopf zu den Netzwerk-Einstellungen.
- Etwa 40 bekannte DoH-Hosts sind gesperrt, unter einer neuen Kategorie `DNS_BYPASS`.
- `use-application-dns.net` bekommt die Antwort NXDOMAIN. Eine normale Sperrantwort mit 0.0.0.0 hätte Firefox nicht dazu gebracht, sein DoH abzuschalten.
- Der eigene DoT-Resolver verbindet per IP und ist von der Sperre nicht betroffen.

**7. Aufräumen (e462373)**
- Die drei Platzhalter-Domains und die Pauschalsperre von `facebook.com` sind entfernt. Die Tracking-Adressen von Facebook bleiben gesperrt.
- Die Whitelist ist **nur teilweise** erledigt. Signal, Proton (Mail, VPN, Pass, Drive) und Firefox sind als Pakete eingetragen, dazu Quellenhinweise und der Ermittlungsweg. Fingerprints habe ich **keine** eingetragen: Webseiten abrufen war in dieser Umgebung gesperrt, also konnte ich keinen Wert belegen, und aus dem Gedächtnis trage ich keine ein. An der sicheren Grundeinstellung ändert das nichts.

**2. targetSdk 36 (9465742)**
- Plattform 36 und Build-Tools 35/36 per sdkmanager installiert.
- AGP 8.5.2 → 8.11.1 und Gradle 8.7 → 8.13; ältere Versionen unterstützen SDK 36 nicht. versionCode ist jetzt 26121701.
- Warum 36 statt 35: Play hebt die Grenze jedes Jahr im August an. Im Dezember 2026 ist 35 vermutlich schon zu niedrig. Der Mehraufwand gegenüber 35 war gering, weil Edge-to-Edge und die Dienst-Typen beide Stufen gleich betreffen. Details stehen in `MIGRATION_SDK36.md`.
- Angepasst:
  - Ränder für Bildschirme ohne Scaffold: Onboarding, Debug-Log, SOS-Dialog, Hardware-Verlauf und die Link-Prüf-Activity.
  - Die beiden Hintergrunddienste übergeben ihren Dienst-Typ ab Android 14 ausdrücklich.
  - Zeitlimit-Behandlung für den Zwischenablage-Dienst (6-Stunden-Grenze ab Android 15).
  - Ein Lint-Fehlalarm in `AppPermissionRow.kt` ist durch gleichwertigen Code ersetzt.
- Der CI-Workflow nutzt jetzt SDK 36, der Build-Stand in `CLAUDE.md` ist aktualisiert.

**FEATURES.md (49caae0):** An alle Punkte angepasst. Dabei habe ich auch veraltete Angaben korrigiert: 5 Minuten statt 1 Stunde und 270.336 statt etwa 20 Einträge.

Nicht mit committet habe ich deine offenen Änderungen an `SESSION_LOG.md`, `keystore.properties.example` und `MIGRATION_SDK35.md`. Der Review-/QA-Schritt mit Subagent aus `CLAUDE.md` ist nicht gelaufen.

## Offen für Andre
- **Whitelist-Fingerprints** für Bitwarden, KeePassDX, Signal, Proton und Firefox:
  - Mögliche Quellen: signal.org/android/apk, die AppVerifier-Datenbank (github.com/soupslurpr/AppVerifier) oder die Angabe „AllowedAPKSigningKeys“ bei F-Droid.
  - Alternativ selbst ermitteln mit `apksigner verify --print-certs <apk>`.
  - Je Vertriebsweg (Play, GitHub, F-Droid) kann der Wert anders sein.
  - Ich kann sie eintragen, sobald ich Webseiten abrufen darf.
- **Play Console:** das aktuell geforderte targetSdk bestätigen und das Produkt „Souverän Pro“ deaktivieren oder gar nicht erst anlegen.
- **Rechtstexte:** die neuen Fassungen wie bisher vorgesehen anwaltlich prüfen lassen.
- **Gerätetest auf Android 15/16:**
  - VPN-Start und Benachrichtigung.
  - Alle Bildschirme, ob Status- oder Navigationsleiste etwas überdecken.
  - Erscheint die Warnkarte, wenn „Privates DNS“ fest eingestellt ist?
- **Hinweis:** Die Bibliothek WorkManager bringt weiter `WAKE_LOCK` und `RECEIVE_BOOT_COMPLETED` ins Manifest, obwohl sie ohne Messenger nicht gebraucht wird. Ich habe das bewusst so gelassen, weil ein alter, noch geplanter Abruf sonst abstürzen könnte. Wenn du willst, entferne ich beides.

## Fragen an Claude Desktop
1. Soll ich die Whitelist-Fingerprints in einem Folgeauftrag nachtragen, sobald Webseiten abrufbar sind?
2. Die Bibliotheken (Compose BOM 2024.06, activity 1.9, core 1.13) sind noch alt; Lint meldet sie als Warnung `GradleDependency`. Soll das ein eigener Folgeauftrag werden?
3. Die Punkte 5 (H3/H4 prüfen) und 6 (Datenschutz und Manifest abgleichen, PLAY_PUBLIC_KEY) aus „Muss vor Release“ sind noch offen. Kommt dafür ein eigener Auftrag?
