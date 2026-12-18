---
projekt: souveraen      # /root/souveraen
ziel: vorschau          # weiter auf feature/muss-vor-release, nicht mergen
bezug: 2026-12-17-1300-souveraen-testfehler-beheben
---
# Ergebnis Testrunde 2 (Emulator Android 16, Debug-APK nach deinen Fixes)

**Bestätigt behoben:** K1 (Notfall-Sperre: Tunnel bleibt, ping 1.1.1.1 100 % Verlust, DNS gesperrt), K2 (DoT-Verbindung zu 1.1.1.1:853 und 9.9.9.9:853 steht, Fallback-Hinweis weg), H1 (Sprung in Store + Meldung), H2 (Benachrichtigung „Schutz ist aus – tippen zum Einschalten“ nach Neustart), M1 („51 von 248 Apps“), M2 (Kopf „Schutz eingeschränkt“ bei Fallback, „3 Hinweise“ bei Funden), M3 (Zähler zählt), M4, M6 (3 Auffälligkeiten im Emulator), N1, Stalkerware-Attrappe `apk.keylogger` wird erkannt, App-Info-Knopf funktioniert. Blocklisten, DoH-Sperre und Firefox-Canary funktionieren.

# Was soll passieren (ein Commit je Punkt, Tests wo möglich)
1. **Notfall-/Kill-Switch-Zustand im Status anzeigen.** Ist Kill-Switch aktiv (per Notfall-Knopf oder gewählt), zeigt der Status-Kopf weiter „Alles in Ordnung – Souverän schützt dein Handy aktiv“ und „AN — dein Handy ist geschützt“. Nutzer merken nicht, dass das Internet gesperrt ist, und wissen nicht, wie sie es freigeben. Erwartet: eigener Kopf-Zustand „Notfall-Sperre aktiv – Internet gesperrt“ mit Knopf „Internet wieder freigeben“ (wechselt auf Standard-Schutz und startet neu, mit derselben Verifikation wie beim Sperren). Auch die Snackbar „Notfall-Sperre aktiv“ war im Test nach ~25 s nicht mehr sichtbar – der Zustand muss dauerhaft sichtbar sein.
2. **Zähler „Apps gescannt“ und „Verdächtig“ im Status bleiben 0**, obwohl die Spionage-Prüfung „1 verdächtige App(s)“ meldet und der Hinweis angezeigt wird. Zähler aus demselben Scan-Ergebnis speisen und dauerhaft speichern.
3. **Hinweistext bei Treffer auf der Stalkerware-Liste ist falsch.** Für die Attrappe (keine Berechtigungen, kein Code) steht: „Sie kann alles auf deinem Bildschirm lesen und deine Eingaben mitschneiden“. Der Text muss den tatsächlichen Grund nennen: bei Listentreffer „steht auf einer Liste bekannter Spionage-Apps“, bei Bedienungshilfe-Missbrauch der Bildschirm-Text usw. – je Fundgrund passender Text, mehrere Gründe zusammenfassen.
4. **Store-Text „0 Token verfügbar · aktiv noch inaktiv“** → bei inaktiv „kein Schutz aktiv“, bei aktiv „aktiv noch HH:MM:SS“.
5. **Mullvad vorerst ausblenden.** 194.242.2.2 bzw. 2a07:e340::2 war von Andres Netz UND vom Server weder auf 853 (DoT, mit SNI dns.mullvad.net und doh.mullvad.net) noch auf 443 erreichbar. Wer Mullvad wählt, landet still im Klartext-Fallback. Option in der Auswahl per Build-Konstante ausblenden (Code bleibt); falls Mullvad gespeichert ist, beim Start auf Cloudflare (verschlüsselt) umstellen. Host im Code auf `dns.mullvad.net` korrigieren und Kommentar „unverifiziert – vor Wiedereinblenden auf echtem Netz testen“ ergänzen. FEATURES.md und Datenschutz (falls Mullvad dort genannt) anpassen.

# Abnahmekriterien
- `./gradlew testDebugUnitTest lintDebug assembleDebug` grün, Testanzahl nennen; Debug-APK neu gebaut.
- Keine Secrets, `main` unverändert, nichts hochladen.
