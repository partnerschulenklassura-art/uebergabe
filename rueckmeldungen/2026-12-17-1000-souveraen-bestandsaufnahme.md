Beide Branches sind identisch (`fix/souveraen-code-review` == `main`, HEAD 74b86dc). Kein GitHub-Remote konfiguriert — das Repo ist nur lokal. Ich habe jetzt alle nötigen Informationen für die Bestandsaufnahme zusammengetragen.

---
status: erledigt
vorschau_url:
commits:
---

## Umgesetzt

**1. Was die App ist / Technik**

Souverän (`io.unternehmensdigitalisierung.souveraen`) ist eine privacy-fokussierte Anti-Spyware/Firewall-App für Android, gedacht v.a. für Betroffene von Stalkerware/häuslicher Überwachung. Technik-Stand:

- **VPN/Firewall** (fertig): `android.net.VpnService`, zwei Modi — DNS-Only (filtert nur DNS) und Full-IP/Kill-Switch (verwirft allen Traffic). Kein TCP-Proxy (bewusst nicht implementiert, "post-1.0").
- **DNS** (fertig): DNS-over-TLS (Cloudflare/Quad9/Mullvad) mit TxID-Validierung, TLS-Hostname-Check, automatischem Plain-UDP-Fallback bei Timeout, 3-stufigem Health-State (OK/DEGRADED/DOWN).
- **Blocklisten** (fertig, per Asset): 270.336 Domains (StevenBlack/OISD/Hagezi) + 638 Stalkerware-Pakete (AssoEchap), werden tatsächlich geladen (war in Phase 18 ein P1-Bug: CI befüllte die Assets, App las sie nie — seit Phase 19 gefixt).
- **Bedrohungs-Erkennung, Stalkerware-Scanner, Hardware-Monitoring (Kamera/Mikro), Exfiltrations-Erkennung, Geräte-Integritätscheck** (alle fertig, mehrfach auditiert).
- **Verschlüsselung/Relay — NEU, nicht in FEATURES.md dokumentiert:** Ein eigenständiges Messenger-Feature (`messaging/`-Package: `crypto`, `identity`, `relay`, `contacts`, `ui`) sendet Ende-zu-Ende-verschlüsselte Nachrichten über das separate Projekt `souveraen-relay` (Go-Server, `POST /push` / `GET /pull`, Burn-after-Reading, kein Logging, In-Memory). Das ist die einzige Stelle, an der die App tatsächlich Netzwerk-Calls nach außen macht (`RelayClient.kt`, via OkHttp an `BuildConfig.RELAY_BASE_URL`).
  ⚠️ **Das widerspricht wörtlich den "nicht verhandelbaren" Datenschutz-Maximen in CLAUDE.md** ("Kein Senden von Traffic an externe Server", "Keine Netzwerk-Calls aus der App selbst außer VPN-Interface-Lesen") und der F-Droid-Beschreibung ("Souverän enthält keinen eigenen Server"). Die URL ist nicht hart codiert, sondern nur per Gradle-Property (`RELAY_BASE_URL`) setzbar und im Repo ohne Default — ob/wie das im aktuellen Release-Build aktiviert ist, kann ich ohne Build-Lauf nicht abschließend sagen.

**2. Funktionsliste (Kurzform, Details s. FEATURES.md)**

| Bereich | Stand |
|---|---|
| VPN/Firewall, DoT-DNS, Blocklisten (geladen) | fertig |
| Privacy-Check (Permission-Audit) | fertig |
| Bedrohungs-Engine, Stalkerware-Scanner, Hardware-Monitor, Exfiltrations-Erkennung, Integritätscheck | fertig |
| Link-Souverän (Phase 23, URL-Warnung bei Klick/Zwischenablage) | fertig inkl. Restschuld |
| Monetarisierung: Token (24h-Freischaltung) + Pro Lifetime (Messenger) | fertig, **nicht real-device-getestet** |
| Messenger (E2E-Crypto + Relay) | Code vorhanden, **nicht in FEATURES.md/NEXT_STEPS erwähnt**, Status unklar/nicht separat auditiert |
| TCP-Proxy | bewusst offen, post-1.0 |
| Custom-Blocklist-URL (Power-User) | offen, nicht implementiert |
| targetSdk-35-Migration | **nur geplant** (MIGRATION_SDK35.md, 2026-06-10), Code noch auf targetSdk 34 |

**3. souveraen-relay**

Go-Stdlib-only-Server, zero-knowledge In-Memory-Briefkasten (Burn-after-Reading, stündliche GC nach 24h, kein Logging). README beschreibt systemd-Unit für `srv1171441`, Port 3822, hinter Nginx (`relay.unternehmensdigitalisierung.io`), aber **ich kann nicht feststellen, ob der Dienst aktuell tatsächlich läuft** — das Repo enthält nur Quellcode/README, keine Laufzeit-Infos, und ich habe laut Auftrag nur lesend in den beiden genannten Verzeichnissen gearbeitet (kein `systemctl status` o.ä. außerhalb).

**4. Geschäftsmodell / Rechtstexte**

Modellwechsel von Subscription (9,99 €/Jahr) auf **Token (Verbrauchsgut, 24h VPN-Freischaltung je Token, 3 Pakete 1/5/30) + Pro Lifetime (Einmalkauf, schaltet Messenger frei)** — seit Phase 24 (2026-05-14). AGB (`legal/agb.html`) und Datenschutzerklärung (`legal/datenschutz.html`) sind auf dieses Modell aktualisiert, Impressum ist eingetragen (Andre Häupl, Steinpöhlstraße 1, 08412 Werdau, info@unternehmensdigitalisierung.io, Tel. +49 3761 1874966) — **aber noch nicht deployed** (Ziel-URLs `unternehmensdigitalisierung.io/souveraen/{agb,datenschutz}` sind in der App referenziert, die Dateien liegen nur lokal im Repo). Anwaltliche Prüfung laut Doku weiterhin offen/empfohlen.

**5. Release-Stand**

- **Play Store/F-Droid:** Kein Remote-Repo (`git remote -v` leer), nichts veröffentlicht. F-Droid-Metadata existiert, widerspricht aber RELEASE_TODO.md ("F-Droid-Track ist gestrichen — nur Play Store").
- **versionCode/Name:** `26051401` / `1.0.0` (Stand 14.05.2026, YYMMDDcc-Schema) — **seit Mai nicht mehr erhöht**, trotz erheblicher Code-Änderungen danach (Phase 26, Fable-Review-Fixes am 11.07.2026).
- **targetSdk:** weiterhin **34** (compileSdk 34, minSdk 26) — die geplante Migration auf 35 (MIGRATION_SDK35.md, erstellt 10.06.2026) ist **nicht umgesetzt**. Dort steht als Deadline "Play-Pflicht ab August 2026" — das Datum ist nach heutigem Stand (17.12.2026) bereits **überschritten**.
- **Signatur:** Release-Keystore vorhanden (`keystore/release.jks`, am 18.05.2026 rotiert; alter Key als `release-old-antispy.jks` gesichert) — Inhalt/Passwort habe ich nicht ausgegeben. `keystore.properties` existiert lokal (nicht im Git).
- **PLAY_PUBLIC_KEY:** Laut SESSION_LOG war das am 18.05.2026 noch ein **Platzhalter** (`DEIN_BASE_KEY`), wodurch eine damals gebaute Release-APK mit kaputter Lizenzprüfung entstand. Ich habe geprüft: **in `local.properties` steht bis heute derselbe Platzhalter** — dieser Blocker ist nie behoben worden.
- Es liegt ein `app-release.aab` (9,5 MB, Datei-Datum 10.06.2026) im Repo-Root — angesichts des weiterhin kaputten PLAY_PUBLIC_KEY ist unklar, ob diese AAB funktionsfähig ist; **nicht hochladen, bevor das geklärt ist.**

**6. Letztes Audit / offene Punkte daraus**

Letztes dokumentiertes Review: Commit `74b86dc` (11.07.2026) — "Fable-Review", behoben: 1× KRITISCH (Blocklist wurde nach VPN-Neustart leer geladen), 4× HOCH (Billing-Crash-Guard, Reboot-Drift-Erkennung bei Token, stiller Tunnel-Abbruch, Kauf-Verarbeitung bei Fehler), 5× MITTEL, 6× NIEDRIG. Laut Commit-Message verifiziert mit 98/98 grünen Tests. **Seit diesem Commit (5 Monate, bis heute 17.12.2026) gab es keine weiteren Commits** — das Projekt wirkt seit Juli pausiert. Aus den älteren Audits (Phase 18/20c/26) sind als P2-Backlog noch offen: `FirewallSettings`-Mikro-Hänger auf Main-Thread, DebugLog im Release-Build (kein PII-Problem), `isAutoRenewing`-UX-Bug (Premium-Verlust vor Periodenende bei Kündigung), Frida/Root-Signatur-Bypass (Phase post-1.0: Play Integrity).

**7. Nächste Schritte bis zur Veröffentlichung (nach Priorität)**

1. **PLAY_PUBLIC_KEY** aus Play Console eintragen (lokaler Platzhalter seit 7 Monaten unverändert) — harter Blocker für jede funktionierende Release-APK/AAB.
2. **targetSdk 34→35** umsetzen (MIGRATION_SDK35.md liegt fertig vor, Aufwand 6–10h) — Play-Pflicht-Deadline ist laut Dokument bereits verstrichen.
3. **Klären, ob und wie der Messenger/Relay-Feature mit den "nicht verhandelbaren" Datenschutz-Maximen in CLAUDE.md vereinbar ist** — entweder CLAUDE.md um eine explizite Ausnahme ergänzen oder das Feature architektonisch absichern/klar kommunizieren (Play-Store-Listing, Datenschutzerklärung erwähnt es aktuell nicht).
4. **versionCode/AAB neu bauen** nach Punkt 1+2, Signatur mit `apksigner` verifizieren.
5. **Legal-Seiten deployen** auf `unternehmensdigitalisierung.io/souveraen/{agb,datenschutz}`.
6. **souveraen-relay** tatsächlich auf dem Server deployen/verifizieren (systemd-Unit, Nginx-TLS), falls das Messenger-Feature released werden soll.
7. **Real-Device-Tests** Token-Flow, Pro-Flow, Messenger/Relay-Pfad.
8. F-Droid-Metadata vs. RELEASE_TODO-Entscheidung ("Track gestrichen") bereinigen — Inkonsistenz.

## Offen für Andre

- PLAY_PUBLIC_KEY aus der Play Console besorgen und eintragen (Secret — kann/soll nicht durch Claude erfolgen).
- Keystore-Frage endgültig klären/bestätigen, dass der aktuelle `release.jks` der richtige für den ersten Play-Upload ist.
- Legal-Seiten-Deployment auf dem Webserver (Nginx/DNS) sowie ggf. anwaltliche Prüfung der Texte.
- Entscheidung zum Messenger/Relay-Feature: bleibt es im Produkt, und wenn ja, wie wird das mit den Datenschutz-Maximen und der öffentlichen Beschreibung in Einklang gebracht?
- souveraen-relay-Deployment auf dem Server (systemd/Nginx) — lag außerhalb meines lesenden Zugriffs für diesen Auftrag, Prozess-/Port-Status konnte ich nicht verifizieren.
- GitHub-Remote anlegen, falls gewünscht (aktuell nur lokales Repo).

## Fragen an Claude Desktop

1. Ist das Messenger/Relay-Feature (E2E-Chat über `souveraen-relay`) ein bewusst gewolltes, dauerhaftes Feature von Souverän, oder ein Experiment, das ggf. wieder entfernt werden soll? Das beeinflusst, ob CLAUDE.md angepasst werden muss.
2. Ist der 5-monatige Commit-Stillstand (11.07. bis heute) gewollt (Pause/Priorität woanders), oder soll ich/eine nächste Session das Release jetzt aktiv weiterführen (PLAY_PUBLIC_KEY, SDK-35-Migration)?
3. Soll ich für die SDK-35-Migration (Plan liegt fertig vor) einen Umsetzungs-Auftrag vorbereiten, oder wartet das auf eine andere Priorisierung?
