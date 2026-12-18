---
projekt: souveraen      # /root/souveraen (+ /root/souveraen-relay)
ziel: vorschau          # reine Bestandsaufnahme, nichts ändern
bezug:
---
# Was soll passieren
Vollständige Bestandsaufnahme der App „Souverän“ (io.unternehmensdigitalisierung.souveraen) für Claude Desktop. **Nur lesen, nichts ändern, nichts committen, nichts bauen oder veröffentlichen.**

Lies dafür CLAUDE.md, FEATURES.md, NEXT_STEPS.md, RELEASE_TODO.md, TODO_RELEASE.md, MIGRATION_SDK35.md, AUDIT_PHASE_18.md, SESSION_LOG.md, SESSION_REPORT_2026-05-14.md, metadata/, legal/, scripts/, die git-Historie sowie /root/souveraen-relay (README.md, main.go). Schau in den Code (app/), soweit nötig.

Beantworte:
1. Was die App ist und wie sie Datenverkehr schützt (Technik: VPN-Service, Firewall, DNS, Verschlüsselung, Relay – was genau ist umgesetzt, was nur geplant).
2. Funktionsliste mit Stand (fertig / teilweise / offen).
3. Rolle von souveraen-relay: was es tut, ob und wo es läuft (Prozess, Port, Domain).
4. Geschäftsmodell (Token/Pro), Preise, Rechtstexte (AGB, Datenschutz, Impressum) – Stand.
5. Release-Stand: Play Store / F-Droid, letzte AAB-Version (versionCode/versionName), targetSdk, Signatur (nur ob vorhanden – keine Secrets, Passwörter oder Keystore-Inhalte ausgeben).
6. Ergebnis des letzten Audits/Code-Reviews und was davon noch offen ist.
7. Die nächsten konkreten Schritte bis zur Veröffentlichung, nach Priorität.

# Abnahmekriterien
- Antwort auf Deutsch im Rückmeldeformat.
- Keine Secrets in der Rückmeldung.
- Keine Dateien verändert.
