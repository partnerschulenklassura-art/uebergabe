---
projekt: souveraen      # /root/souveraen (+ /root/souveraen-relay)
ziel: vorschau          # reine Analyse, nichts ändern
bezug: 2026-12-17-1000-souveraen-bestandsaufnahme
modell: Fable
---
# Was soll passieren
Unabhängige, kritische Verbesserungsanalyse von Souverän durch Fable. **Nur lesen, nichts ändern, nichts committen, nichts bauen.** Keine Secrets ausgeben.

Lies CLAUDE.md, FEATURES.md, NEXT_STEPS.md, die Audits und den Code unter app/ (insbesondere VPN/Firewall, DNS, Erkennung, `messaging/` mit crypto, identity, relay, contacts) sowie /root/souveraen-relay (main.go, README.md).

Bekannt aus der Bestandsaufnahme: Der Messenger nutzt `souveraen-relay` (In-Memory, Burn-after-Reading), das ist aber nicht deployt und widerspricht der Projektregel „keine Netzwerk-Calls aus der App“. targetSdk 34, PLAY_PUBLIC_KEY noch Platzhalter.

## Teil A – Schutz vor Bedrohungen
1. Bedrohungsmodell aufstellen: Stalkerware/Partner mit physischem Zugriff, bösartige Apps, Netzbetreiber/öffentliches WLAN, Werbe-/Tracking-Netzwerke, staatliche Akteure, kompromittierter Relay-Server.
2. Für jede Bedrohung: was Souverän heute wirklich abwehrt, wo Lücken sind (z. B. DNS-Leaks, IPv6, DoH-Umgehung durch Apps, Private-DNS-Konflikte, Always-on-VPN/Lockdown, Umgehung durch Apps mit eigener Verbindung, Erkennung von Accessibility-/Device-Admin-Missbrauch, Schutz der App selbst gegen Deinstallation/Manipulation, Spuren der App auf dem Gerät, die einen Täter warnen).
3. Konkrete Verbesserungen mit Aufwand und Nutzen.

## Teil B – Echte souveräne Kommunikation
1. Messenger-Krypto prüfen: Protokoll, Schlüsselaustausch, Forward Secrecy / Post-Compromise Security, Authentifizierung, Schlüsselverifikation (Safety Numbers/QR), Replay-Schutz, Schlüsselspeicherung (Android Keystore/StrongBox), eigene Krypto vs. bewährte Bibliotheken.
2. Metadaten: Was sieht der Relay-Betreiber (IP, Zeitpunkte, Größe, Empfänger-IDs)? Wie lässt sich das minimieren (Padding, Sealed Sender, Abruf-Verzögerung, Tor/Onion, mehrere Relays)?
3. Souveränität: keine Telefonnummer/E-Mail, Selbst-Hosting des Relays durch Nutzer, föderiert oder Peer-to-Peer, Offenheit des Codes, Abhängigkeit von Google (Play-Dienste, FCM).
4. Bewerte Alternativen ehrlich: eigener Messenger vs. Anbindung/Empfehlung bestehender Protokolle (Signal-Protokoll/libsignal, MLS, Matrix, SimpleX, Briar). Was ist für ein kleines Team sicher machbar?
5. Wie lässt sich der Messenger mit der Regel „keine Netzwerk-Calls“ und der Store-Beschreibung vereinbaren?

## Teil C – Empfehlung
Priorisierte Roadmap (Muss vor Release / Kurz nach Release / Später) mit geschätztem Aufwand. Klare Empfehlung, ob der Messenger in 1.0 bleiben soll.

# Abnahmekriterien
- Antwort auf Deutsch im Rückmeldeformat, konkret mit Datei-/Zeilenangaben bei Funden.
- Funde nach Schwere (kritisch/hoch/mittel/niedrig).
- Keine Dateien verändert, keine Secrets.
