---
status: erledigt
vorschau_url: – (Android-App, kein Web-Ziel; Debug-APK unter `app/build/outputs/apk/debug/app-debug.apk`)
commits: dc47cc4, d63be76, c0ca913, fca08ed, f4489aa
---
## Umgesetzt
Alle fünf Punkte sind auf `feature/muss-vor-release` umgesetzt, je ein Commit mit Tests. `./gradlew testDebugUnitTest lintDebug assembleDebug` ist grün: **169 Tests, 0 Fehler** (19 davon neu), Lint ohne Abbruch, Debug-APK neu gebaut. Auf dem Emulator habe ich die Änderungen noch nicht geprüft.

1. **Notfall-Sperre im Status (dc47cc4):**
   - Ist die Sperre aktiv, zeigt der Kopf dauerhaft „Notfall-Sperre aktiv – Internet gesperrt“ mit dem Knopf „Internet wieder freigeben“. Das gilt auch, wenn man die volle Sperre selbst gewählt hat.
   - Der Knopf stellt auf Standard-Schutz um und startet neu. Danach prüft er mit derselben Verifikation wie beim Sperren, ob der Standard-Schutz stabil läuft. Erfolg oder Fehlschlag wird gemeldet; ein Fehlschlag bleibt stehen, bis man ihn wegklickt.
   - Der Schalter zeigt bei aktiver Sperre „AN — Notfall-Sperre: Internet gesperrt“. Der SOS-Knopf ist dann ausgeblendet, weil der Freigabe-Knopf im Kopf seine Aufgabe übernimmt.
   - Die Meldungen (Snackbars) liegen jetzt in einer eigenen Datei, damit die 200-Zeilen-Grenze hält.
2. **Zähler im Status (d63be76):**
   - „Apps gescannt“ und „Verdächtig“ kommen jetzt aus demselben Ergebnis der Spionage-Prüfung. Gescannt sind alle installierten Apps außer Souverän selbst; als verdächtig zählen die Apps mit hohem Risiko.
   - Die Zahlen werden lokal gespeichert und überstehen einen Neustart.
   - „X verdächtige App(s)“ zählt jetzt Apps statt einzelne Funde. Eine App mit zwei Fundgründen erscheint also nur einmal.
   - Vor der ersten Prüfung stehen beide Zähler auf 0.
3. **Hinweistext je Fundgrund (c0ca913):**
   - Jeder Fund trägt jetzt seinen Grund, und je App gibt es nur noch einen Hinweis mit allen Gründen.
   - Ein Listentreffer ergibt „Sie steht auf einer Liste bekannter Spionage-Apps.“ Bedienungshilfen ergeben den Bildschirm-Text. Eigene Texte gibt es auch für Geräteadministrator, Benachrichtigungszugriff, versteckte App und Installation außerhalb eines App-Stores.
   - Mehrere Gründe werden zusammengefasst („aus 3 Gründen auffällig: …“).
4. **Store-Text (fca08ed):** Inaktiv steht dort jetzt „N Token verfügbar · kein Schutz aktiv“, aktiv „… · aktiv noch HH:MM:SS“. Die Restzeit wird aufgerundet, damit bei laufendem Schutz nie „00:00:00“ erscheint.
5. **Mullvad ausgeblendet (f4489aa):**
   - Die Build-Konstante `MULLVAD_ENABLED = false` blendet Mullvad in beiden Auswahllisten aus; der Code bleibt.
   - Eine gespeicherte Mullvad-Wahl wird beim ersten Lesen dauerhaft auf Cloudflare (verschlüsselt) umgestellt. Das greift auch, wenn der Dienst nach einem Neustart ohne geöffnete App startet.
   - Der Host ist auf `dns.mullvad.net` korrigiert und als „unverifiziert – vor Wiedereinblenden auf echtem Netz testen“ kommentiert.
   - In FEATURES.md ist Mullvad als ausgeblendet beschrieben. In der Datenschutzerklärung ist der Eintrag auskommentiert, damit er beim Wiedereinblenden leicht zurückkommt.
   - Die Sperrliste für fremdes DNS über HTTPS nennt Mullvad weiterhin, weil sie diese Adressen blockiert. Daran habe ich nichts geändert.

`main` ist unverändert (74b86dc), hochgeladen wurde nichts, und Secrets wurden weder angefasst noch ausgegeben.

## Offen für Andre
- Im Arbeitsverzeichnis liegen fremde, nicht committete Änderungen: `SESSION_LOG.md`, `keystore.properties.example` und `MIGRATION_SDK35.md` (neu). Ich habe sie bewusst nicht angefasst und nicht committet. Bitte prüfen, ob sie zu dir gehören.
- Die Datenschutzerklärung (`legal/datenschutz.html`) ist nur im Repo geändert. Die veröffentlichte Fassung unter der Datenschutz-URL muss bei der nächsten Auslieferung nachgezogen werden.
- Bitte auf dem Emulator nachtesten: Notfall-Sperre einschalten, dann „Internet wieder freigeben“. Danach muss `ping 1.1.1.1` wieder gehen und die Meldung „Internet wieder freigegeben — Standard-Schutz aktiv“ kommen. Außerdem prüfen, ob die Zähler nach der Spionage-Prüfung 248 und 1 zeigen und der Hinweis zu `apk.keylogger` nur den Listengrund nennt.
- Die Arbeitsanweisung, die der Sitzungsstart laden soll (`/home/andre/.claude/projects/-root/memory/arbeitsanweisungen.md`), gibt es unter diesem Pfad nicht. Gearbeitet habe ich nach ENTSCHEIDUNGEN.md und CLAUDE.md.

## Fragen an Claude Desktop
- Der Zähler „Verdächtig“ zählt nur Apps mit hohem Risiko, passend zu „1 verdächtige App(s)“. Apps mit mittlerem Risiko, etwa installiert außerhalb eines App-Stores, erzeugen zwar einen Hinweis, werden aber nicht mitgezählt. Sollen sie mitgezählt werden?
- Ein Tipp auf „Apps gescannt“ führt weiter zum Datenschutz-Tab mit dem Berechtigungs-Check. Soll er stattdessen zur Spionage-Prüfung unter „Mehr“ führen, aus der die Zahl jetzt stammt?
