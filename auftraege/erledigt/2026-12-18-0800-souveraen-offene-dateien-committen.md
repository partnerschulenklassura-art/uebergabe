# Auftrag: Souverän – offene Dateien committen

**Projekt:** /root/souveraen
**Zweig:** `main` (direkt, Andre hat es freigegeben)
**Von:** Claude Desktop, im Auftrag von Andre („Claude Code soll committen“)

## Aufgabe
In `/root/souveraen` liegen drei Dateien, die noch nicht committet sind:
- `SESSION_LOG.md` (geändert)
- `keystore.properties.example` (geändert)
- `MIGRATION_SDK35.md` (neu, nicht versioniert)

1. Jede Datei vorher lesen (`git diff`). Prüfen, dass **keine Secrets** darin stehen: Passwörter, Keystore-Passwörter, Tokens, private Schlüssel, echte Alias-/Store-Passwörter. `keystore.properties.example` darf nur Platzhalter enthalten. Steht ein echtes Secret drin: diese Datei NICHT committen, den Wert nicht ausgeben, unter „Offen für Andre“ melden.
2. Wenn sinnvoll, in `SESSION_LOG.md` kurz die Arbeit vom 17.12.2026 nachtragen: Zweige `feature/muss-vor-release` und `fix/verdaechtig-zaehler` sind in main, 180 Tests grün, im Android-16-Emulator getestet. Den bestehenden Inhalt nicht umschreiben.
3. Zusätzlich `.kotlin/` in `.gitignore` aufnehmen (Build-Verzeichnis, aus dem letzten Auftrag).
4. Committen mit einer aussagekräftigen deutschen Commit-Nachricht. Gerne ein Commit je Thema, also Doku und .gitignore getrennt.
5. Nicht pushen. Es gibt keinen Remote.

## Abnahme
- `git status --short` ist danach leer (außer einer bewusst nicht committeten Datei mit Secret, siehe 1.)
- Commit-Hashes in der Rückmeldung
