---
status: erledigt
vorschau_url: –
commits: – (nur gelesen, nichts geändert, nichts gebaut)
---

## Umgesetzt

Analyse auf Fable 5.2, wie im Auftrag verlangt. **Empfehlung: Der Messenger gehört nicht in 1.0.** Er verliert im Normalbetrieb Nachrichten, legt dem Relay offen, wer mit wem schreibt, und widerspricht Datenschutzerklärung, AGB und Projektregel. Der Schutzteil ist solide gebaut, hat aber drei Erkennungsfunktionen, die vermutlich leerlaufen, und eine einfache Umgehung des DNS-Filters.

Nicht geprüft: kein Build, kein Gerätetest; Billing- und UI-Code nur stichprobenartig. H3 und H5 beruhen auf Android-Verhalten, das ich nicht am Gerät belegt habe. Die Arbeitsanweisung habe ich nur bis Zeile 930 plus Überschriften gelesen.

### Funde nach Schwere

**Kritisch (alle Messenger/Relay)**

| # | Fund | Stelle |
|---|---|---|
| K1 | Stiller Nachrichtenverlust: Das Relay hält je Queue genau einen Eintrag und überschreibt ihn. Alle Absender eines Empfängers nutzen dieselbe Queue, abgeholt wird eine Nachricht je 15 Minuten. Der Absender sieht trotzdem „SENT“. | `souveraen-relay/main.go:44-47`, `MessageRepository.kt:54,68,73`, `RelayPullWorker.kt:39` |
| K2 | Die Queue-ID ist allein aus dem öffentlichen Schlüssel berechenbar, das Relay prüft nichts. Wer den QR-Code je gesehen hat, kann Nachrichten abholen (und damit löschen), überschreiben und Aktivität beobachten. | `QueueIdDeriver.kt:14-21`, `main.go:119-139` |
| K3 | Der Umschlag geht unverschlüsselt ans Relay: Absender-Fingerprint, Signatur, Zeitstempel. Das Relay sieht damit, wer mit wem schreibt – entgegen Code-Kommentar und README („keine Metadaten“). | `MessageEnvelope.kt:16-21`, `MessageRepository.kt:21,55` |
| K4 | Die Signatur deckt nur den Ciphertext. Ein anderer Kontakt kann eine fremde Nachricht umsignieren und als eigene ausgeben (mit K2 praktikabel). Wiedereinspielen wird als neue Nachricht gespeichert, der Zeitstempel ist ungeschützt. | `MessageRepository.kt:40,82,88,95` |
| K5 | Widerspruch zu den eigenen Zusagen („ausschließlich lokal“, „abhörsicher und anonym“, „ohne Netzwerk-Egress“). Zudem startet der Relay-Abruf bei jedem Nutzer ab App-Start, auch ohne Pro und ohne Kontakte: alle 15 Minuten IP plus feste Queue-ID an den Server. | `legal/datenschutz.html:44,68,78`, `legal/agb.html:49,56`, `AndroidManifest.xml:86`, `MainActivity.kt:60-61` |

**Hoch**

| # | Fund | Stelle |
|---|---|---|
| H1 | Private DNS (strikt) und Apps mit eigenem DoH umgehen den Filter komplett, ohne Warnung. Geroutet wird nur 10.0.0.3; eine Prüfung auf Private DNS gibt es nicht. | `VpnBuilderHelper.kt:46-47` |
| H2 | Blocklisten-Abgleich läuft linear über 270.336 Einträge je DNS-Anfrage, im einzigen Lesethread, mit einer String-Erzeugung je Eintrag. Das kostet Latenz und Akku. | `BlocklistManager.kt:75-77`, `PacketHandler.kt:81` |
| H3 | Kamera-/Mikrofon-Überwachung fremder Apps läuft ab Android 11 vermutlich leer: `startWatchingActive` liefert ohne die Signatur-Berechtigung WATCH_APPOPS nur Ereignisse der eigenen App. Damit wären CameraRule, MicRule und CorrelationRule wirkungslos. | `AppOpsHardwareWatcher.kt:52` |
| H4 | Die Exfiltrations-Erkennung zählt Bytes nur im Kill-Switch, wo der Verkehr ohnehin verworfen wird. Im Normalmodus sieht die App keinen IP-Verkehr. | `PacketHandler.kt:22-34` |
| H5 | Ein Netz, das Port 853 sperrt, erzwingt Klartext-DNS an 9.9.9.9 (Rückfall für 5 Minuten, wiederholbar). Sichtbar nur als Banner. | `DnsForwarder.kt:60-69`, `DotResolver.kt:105` |
| H6 | Keine Forward Secrecy, keine Erholung nach Schlüsselverlust: ein statischer Empfängerschlüssel, keine Rotation. | `IdentityManager.kt:49` |
| H7 | Schlüsselprüfung faktisch nicht vorhanden: Der Fingerprint deckt nur den Verschlüsselungsschlüssel, nicht den Signaturschlüssel. Angezeigt werden 8 Hex-Zeichen (32 Bit), ohne Vergleichsschritt. | `ContactImportUseCase.kt:28`, `IdentityFingerprint.kt:17`, `ContactsScreen.kt:74` |
| H8 | Nachrichten liegen im Klartext in einer unverschlüsselten Datenbank (der Kommentar behauptet das Gegenteil). Kein App-Schloss, Chat ohne Screenshot-Schutz. | `MessagingDatabase.kt:30-34`, `MessageEntity.kt:13` |
| H9 | Relay-Betrieb: keine Obergrenze für Einträge oder Anfragen (Speicher lässt sich füllen). Die Queue-ID steht im URL-Pfad und landet im Nginx-Zugriffslog. | `main.go:44,114,125`, `RelayClient.kt:52` |
| H10 | targetSdk 34: Play nimmt damit keine neuen Apps mehr an. `MIGRATION_SDK35.md` plant 35; Stand Dezember 2026 ist vermutlich schon 36 nötig – bitte in der Play Console prüfen. | `app/build.gradle.kts:70` |

**Mittel**

- **M1 Startabsturz durch Messenger:** `IdentityManager.kt:59` fängt nur `IOException`. Ein Keystore-Fehler in `MainActivity.kt:60` lässt die ganze Schutz-App nicht starten. Dazu ein unbenutzter `MasterKey` (`:44-46`) und kein StrongBox.
- **M2 Stalkerware-Scan nur manuell:** Kein Scan bei Neuinstallation einer App. Bedienungshilfen zählen nur als „mittel“, Benachrichtigungszugriff nur als „Info“. Es fehlen Geräteeigentümer/Arbeitsprofil, Nutzungszugriff, Overlay, „unbekannte Apps installieren“ und Play-Protect-Status.
- **M3 Spuren und Selbstschutz:** Dauerbenachrichtigung „Souverän – DNS-Schutz aktiv“ mit Stoppen-Knopf (`NotificationFactory.kt:30-36`). VPN-Entzug wird nur in der App gemeldet (`LocalFirewallVpnService.kt:171`). Hinweise zu Sicherheitsplanung oder Hilfetelefon fehlen im Code.
- **M4 Whitelist leer:** `SignatureWhitelist.kt:30-49` enthält keine Fingerprints, also Fehlalarme bei Bitwarden, KeePassDX und ähnlichen.
- **M5 Token-Modell:** Der Schutz läuft laut `SESSION_LOG.md:29` nach 24 Stunden ab. Für die Zielgruppe heikel; das Ablaufverhalten im Code habe ich nicht geprüft.
- **M6 Play-Prüfrisiko:** Der Zwischenablage-Dienst ist als Foreground-Service Typ `dataSync` deklariert (`AndroidManifest.xml:65-68`), läuft aber nur bei sichtbarer App. Die Kamera-Berechtigung fehlt in der Datenschutz-Tabelle.

**Niedrig**

- Platzhalter-Domains und pauschale Sperre von `facebook.com` (`BlocklistManager.kt:17-19,31`).
- Doku veraltet: `FEATURES.md:35` (1 h statt 5 min), `:43/:260` (~20 statt 270.336 Einträge), Kotlin-Version in `CLAUDE.md`.
- Nachrichten unbekannter Absender werden abgeholt und verworfen (`MessageRepository.kt:78-81`).
- Root-Erkennung findet Magisk nicht (`IntegrityScanner.kt:120-134`).

Gut gelöst: Tink statt eigener Krypto-Bausteine, DoT mit Hostnamen-Prüfung, kein Backup, kein Klartextverkehr, Debug-Log im Release leer, keine Analytics, Build-Sperre ohne PLAY_PUBLIC_KEY.

### Teil A – Bedrohungsmodell

| Bedrohung | Wehrt heute ab | Lücken |
|---|---|---|
| Partner mit Gerätezugriff / Stalkerware | Scan nach Geräteadmin, Bedienungshilfen, Benachrichtigungszugriff, versteckten und sideloaded Apps, 638 bekannten Paketen | M2, M3, H3, H8. Die App ist sofort erkennbar, abschaltbar und deinstallierbar; der Messenger ist offen lesbar. |
| Bösartige Apps | DNS-Sperre bekannter Domains, Berechtigungs-Audit | H1, H4. Feste IPs und eigenes DoH gehen vorbei. |
| Netzbetreiber / öffentliches WLAN | DoT zu drei Anbietern | H5. Schützt nur DNS, nicht den Verkehr; das sollte die App klar sagen. |
| Werbe-/Tracking-Netze | Große Blockliste, eigene Domains | H1, H2. First-Party-Tracking bleibt. |
| Staatliche Akteure | Praktisch nichts | Kein Anspruch erheben. Der Resolver sieht alle Domains, H6. |
| Kompromittiertes Relay | Inhalt bleibt verschlüsselt | K1–K4, H9: Kontaktgraph, Löschen, Unterdrücken, Wiedereinspielen. |

Verbesserungen (Aufwand in Personentagen / Nutzen):
- **Blocklisten-Abgleich über Suffix-Lookup** – 0,5 / hoch.
- **Private-DNS-Erkennung mit Warnkarte** (`LinkProperties.isPrivateDnsActive`) plus Sperre bekannter DoH-Hosts und der Firefox-Canary-Domain – 1–2 / hoch.
- **Strikter DNS-Modus ohne Klartext-Rückfall**, optional DoH über 443 – 2 / mittel.
- **H3 am Gerät prüfen**; falls bestätigt, auf Kamera-/Audio-Callbacks ohne App-Zuordnung zurückgehen und die Aussagen anpassen – 2–3 / hoch.
- **Exfiltrations-Funktion ehrlich benennen oder streichen**; echte Messung braucht einen TCP/UDP-Durchleiter – 15+ / mittel.
- **App-Schloss (PIN/Biometrie), Screenshot-Schutz überall, neutrale Benachrichtigung** – 3 / hoch für die Zielgruppe.
- **Benachrichtigung bei VPN-Entzug, Scan bei Neuinstallation, erweiterte Prüfungen** – 3–4 / hoch.
- **Sicherheitshinweis vor dem Entfernen** („kann den Täter warnen“) plus Hilfetelefon 116 016 – 1 / hoch.

### Teil B – Kommunikation

1. **Krypto:** Die Primitive sind in Ordnung (HPKE X25519, Ed25519, Tink). Das Protokoll darüber ist Eigenbau und trägt nicht: K4, H6, H7. Der Schlüsselspeicher ist akzeptabel, aber ohne StrongBox und ohne Nutzerbindung.
2. **Metadaten heute:** IP von Sender und Empfänger, Zeitpunkte, exakte Größe, feste Empfänger-Queue, Absender-Fingerprint im Klartext, Online-Muster jeder Installation. Minimieren ließe sich das so:
   - Umschlag vollständig verschlüsseln (Absender nur innen).
   - Queue je Kontaktpaar aus einem gemeinsamen Geheimnis ableiten, Abholen nur mit Nachweis.
   - Auffüllen auf feste Größenstufen, Abruf mit Zufallsversatz.
   - Relay-Adresse wählbar, optional über Tor/Orbot.
3. **Souveränität:** Gut sind die fehlende Telefonnummer/E-Mail, der Verzicht auf FCM und das kleine, selbst betreibbare Relay. Es fehlen eine einstellbare Relay-Adresse (fest in `build.gradle.kts:77-79`), Föderation und ein öffentliches Repo. Der F-Droid-Weg ist gestrichen (`TODO_RELEASE.md:21`), die Pro-Freischaltung hängt an Google Play.
4. **Alternativen:** Für ein kleines Team ist ein eigenes Protokoll nicht sicher machbar.
   - **Empfehlung für 1.0:** In der App Signal empfehlen, für hohe Anonymität SimpleX oder Briar.
   - **Falls später doch eigener Messenger:** libsignal einbinden (AGPL, passt zur Projektlizenz) und nur Transport und Oberfläche selbst bauen – 30–50 Tage plus externes Audit.
   - **MLS und Matrix** sind für 1:1-Chats überdimensioniert und metadatenreich.
5. **Regel und Store-Text:** Ohne Messenger gilt die Regel fast wörtlich; DoT und Play Billing sollten als Ausnahmen in `CLAUDE.md` stehen. Mit Messenger bräuchte es eine Regeländerung, striktes Opt-in (kein Abruf vor dem ersten Kontakt), einen eigenen Datenschutz-Abschnitt und im Store „Schutzfunktionen lokal; optionaler Messenger überträgt verschlüsselte Nachrichten über ein Relay“.

### Teil C – Roadmap

**Muss vor Release (ca. 8–12 Tage)**
1. Messenger per Build-Schalter deaktivieren: `MainActivity.kt:60-61` raus, Tab ausblenden, AGB-Passage zu Pro (`agb.html:56`) anpassen – 1–2.
2. targetSdk auf den aktuell geforderten Stand – 1–2.
3. H2 Blocklisten-Abgleich – 0,5.
4. H1 Private-DNS-Warnung – 1–2.
5. H3/H4 prüfen, dann reparieren oder die Aussagen in App, `FEATURES.md` und Store streichen – 2–3.
6. Datenschutz und Manifest abgleichen (Kamera, Foreground-Typ), PLAY_PUBLIC_KEY eintragen – 1.
7. Platzhalter-Domains raus, Whitelist-Fingerprints eintragen – 1.

**Kurz nach Release (ca. 10–15 Tage)**
App-Schloss und Screenshot-Schutz, VPN-Entzug-Benachrichtigung, Scan bei Neuinstallation und erweiterte Prüfungen, strikter DNS-Modus, Sicherheitshinweise mit Hilfetelefon, automatische Listen-Aktualisierung über App-Updates.

**Später**
Messenger neu auf libsignal mit gehärtetem Relay (30–50 Tage plus Audit), TCP/UDP-Durchleiter für echte Verkehrsanalyse (15+), öffentliches Repo mit reproduzierbarem Build.

## Offen für Andre

- **Messenger in 1.0:** Entscheidung nötig; meine Empfehlung ist raus. Damit hängt zusammen, was „Souverän Pro“ dann freischaltet – bisher nur den Messenger.
- **Relay:** nicht deployen, solange K1–K4 offen sind. Falls doch zu Testzwecken: Nginx-Zugriffslog für diesen Host abschalten und Anfragen begrenzen (Nginx liegt bei dir).
- **Rechtstexte:** `legal/agb.html:56` („abhörsicher und anonym“) und `datenschutz.html:44,68` vor Veröffentlichung korrigieren.
- **Play Console:** aktuell gefordertes targetSdk nachsehen, PLAY_PUBLIC_KEY eintragen.
- **Gerätetest:** H3 auf einem Android-11+-Gerät prüfen – meldet die App Kamera-/Mikrofonzugriffe anderer Apps?
- **Token-Modell:** Soll der Schutz für Betroffene wirklich nach 24 Stunden enden?

## Fragen an Claude Desktop

1. Soll ich als Folgeauftrag die „Muss vor Release“-Punkte 1–4 und 7 auf einem Feature-Zweig umsetzen (mit Build und Tests)?
2. Ist das Repo öffentlich bzw. soll es das werden? Die AGPL-Angabe in `FEATURES.md:228` und die Aussage „offen“ hängen daran.
3. Die Arbeitsanweisung (27.10.2026) sagt „Fable wird nicht mehr eingesetzt“, der Auftrag verlangt Fable. Gilt der Auftrag als Ausnahme, oder soll die Anweisung angepasst werden?
