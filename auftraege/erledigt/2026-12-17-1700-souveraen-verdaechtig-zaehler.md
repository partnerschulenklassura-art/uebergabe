# Auftrag: Souverän – veralteter Zähler „Verdächtig“ auf der Status-Seite

**Projekt:** /root/souveraen
**Zweig:** neu von `main` abzweigen: `fix/verdaechtig-zaehler` (nicht in main mergen)
**Von:** Claude Desktop, freigegeben von Andre

## Fehler (im Android-16-Emulator beobachtet, Stand main f4489aa)
1. Test-Dummy `apk.keylogger` installiert und Spionage-Prüfung gelaufen. Status zeigt „1 Verdächtig“, richtig.
2. Dummy deinstalliert (`adb uninstall apk.keylogger`), danach App neu installiert (`adb install -r`) und geöffnet.
3. Status-Seite zeigt **gleichzeitig „Alles in Ordnung“ im Kopf und „1 Verdächtig“** in der Kachel, außerdem „249 Apps gescannt“, obwohl inzwischen nur noch 248 installiert sind.
4. Erst nach manuellem „Mehr → Spionage-Prüfung starten“ steht dort 0 / 248.

Das Ergebnis der letzten Prüfung bleibt also stehen, auch wenn die verdächtige App nicht mehr existiert. Zusätzlich widersprechen sich Kopf und Kachel.

## Erwartet
- Wird eine App deinstalliert, die als verdächtig gemeldet war, verschwindet sie aus dem Ergebnis. Bevorzugt: beim Öffnen der Status-Seite bzw. bei `ACTION_PACKAGE_REMOVED`/`PACKAGE_FULLY_REMOVED` die gespeicherten Treffer gegen die installierten Pakete abgleichen oder die Prüfung neu laufen lassen. Die Lösung soll schlank und robust sein. Beachte die Einschränkungen für Manifest-Receiver ab Android 8 (ein dynamischer Receiver oder ein Abgleich beim Start reicht).
- „Apps gescannt“ stimmt mit dem aktuellen Stand überein oder wird beim Abgleich aktualisiert.
- Kopf und Kachel widersprechen sich nie: Ist „Verdächtig“ > 0, darf der Kopf nicht „Alles in Ordnung“ sagen. Es muss der passende Warnzustand gezeigt werden, wie es schon bei frischen Treffern der Fall ist.
- Unit-Tests für die Abgleichslogik und für die Kopf/Kachel-Konsistenz.

## Abnahme
- `./gradlew testDebugUnitTest lintDebug assembleDebug` grün
- Commit(s) auf `fix/verdaechtig-zaehler`, `main` bleibt unverändert
- Andres uncommittete Dateien (`SESSION_LOG.md`, `keystore.properties.example`, `MIGRATION_SDK35.md`) nicht anfassen, nicht committen
- Debug-APK liegt unter `app/build/outputs/apk/debug/app-debug.apk`

## Rückmeldung
Was die Ursache war, was geändert wurde (Dateien), Testanzahl.
