---
status: erledigt
vorschau_url:
commits: 8d50177
---
## Umgesetzt

**Ursache:** Die Zahlen für „Apps gescannt“ und „Verdächtig“ wurden nur als nackte Zahlen gespeichert (SharedPreferences). Ein Abgleich mit den installierten Apps war so nicht möglich. Den Kopf der Status-Seite steuern dagegen nur die Spionage-Hinweise, und die liegen bewusst nur im Arbeitsspeicher. Nach `adb install -r` waren die Hinweise deshalb weg: Der Kopf zeigte „Alles in Ordnung“, die Kachel weiter die alten Werte 1 / 249.

**Änderungen** (Zweig `fix/verdaechtig-zaehler`, `main` bleibt bei f4489aa):
- `data/repo/ScanStatsRepository.kt`: Gespeichert werden jetzt die Paketnamen der geprüften und der verdächtigen Apps, nicht mehr nur Zahlen. Neu sind `reconcile(installiert)` (Abgleich mit den installierten Apps) und `without(paket)` (eine App entfernen). Bei einem Neustart der App bleibt der abgeglichene Stand erhalten.
- `viewmodel/ScanOrchestrator.kt`: Beim Start der App läuft ein Abgleich mit den installierten Apps. Dazu kommt ein dynamischer Receiver: Wird eine App deinstalliert, verschwindet sie sofort aus den Zählern und aus den Hinweisen (`ThreatRepository.removeForPackage`). Beim Beenden wird der Receiver wieder abgemeldet.
- `security/PackageRemovedWatcher.kt` (neu): Receiver für `ACTION_PACKAGE_REMOVED`. Updates (`EXTRA_REPLACING`) zählen nicht als Deinstallation. Er wird zur Laufzeit angemeldet, also nicht im Manifest, wegen der Einschränkungen ab Android 8.
- `security/StalkerwareReport.kt`, `StalkerwareScanner.kt`, `StalkerwareScanLoop.kt`: Die Prüfung liefert jetzt die Paketnamen statt nur einer Anzahl.
- `ui/common/HeroStatus.kt`, `HeroStatusCard.kt`, `ui/tabs/StatusTab.kt`: Ist „Verdächtig“ größer als 0, zeigt der Kopf den Warnzustand „1 verdächtige App“ bzw. „N verdächtige Apps“ und nie „Alles in Ordnung“. Kopf und Kachel lesen dieselbe Zahl. Schlimmere Zustände (Notfall-Sperre, Privates DNS) und aktuelle Hinweise behalten Vorrang.
- `FirewallViewModel.kt`: Bei Geräten, die noch den alten Stand mit reinen Zahlen gespeichert haben, läuft beim ersten Start einmalig eine neue Spionage-Prüfung. Die alten Zahlen werden nicht mehr angezeigt.
- „Apps gescannt“ zählt nur noch tatsächlich geprüfte Apps, die noch installiert sind. Im Emulator-Fall ergibt das 248. Neu installierte Apps zählen erst nach der nächsten Prüfung mit.

**Tests:** `./gradlew testDebugUnitTest lintDebug assembleDebug` ist grün.
- 180 Unit-Tests insgesamt, 0 Fehler, davon 11 neu: `ScanStatsTest` 5 neu (jetzt 8), `ScanStatsRepositoryTest` 3 (neu, mit Robolectric), `HeroStatusTest` 3 neu (jetzt 10).
- Lint: 0 Fehler.
- Die APK liegt unter `app/build/outputs/apk/debug/app-debug.apk`.
- Den Emulator-Ablauf (Dummy installieren, prüfen, deinstallieren, neu installieren) habe ich nicht auf einem Gerät nachgestellt. Abgedeckt ist er nur durch die Unit-Tests.

`SESSION_LOG.md`, `keystore.properties.example` und `MIGRATION_SDK35.md` habe ich nicht angefasst und nicht committet.

## Offen für Andre
- Bitte den Ablauf im Android-16-Emulator gegenprüfen. Einmal mit geschlossener App (Abgleich beim Start) und einmal mit offener App und Deinstallation über `adb uninstall` (Receiver).
- Das Build-Verzeichnis `.kotlin/` ist nicht versioniert und steht nicht in `.gitignore`. Ich habe es nicht angefasst. Eintrag in `.gitignore` nach Wunsch.
- Die Arbeitsanweisung `/home/andre/.claude/projects/-root/memory/arbeitsanweisungen.md`, die der Prime-Hook laden soll, gibt es nicht. Ich habe nach `ENTSCHEIDUNGEN.md` und `CLAUDE.md` gearbeitet.

## Fragen an Claude Desktop
- Nach einem Neustart zeigt der Kopf „1 verdächtige App – Details: unter „Mehr“ die Spionage-Prüfung starten“. Die ausführliche Hinweiskarte gibt es erst nach einer neuen Prüfung, weil Hinweise bewusst nicht dauerhaft gespeichert werden. Soll die Prüfung beim Start automatisch laufen, sobald ein gespeicherter Treffer vorhanden ist? Der Nachteil wäre eine erneute Vibration bei jedem App-Start.
