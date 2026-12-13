Die Sitzung gilt jetzt 1 Jahr und `transcript-api` läuft live mit dem neuen Stand. Die Projektnotiz zum Zugang konnte ich aber nicht ändern: Die Rechteprüfung hat die Bearbeitung verweigert, deshalb ist der Status „teilweise“.

---
status: teilweise
vorschau_url: https://werkzeug.unternehmensdigitalisierung.io
commits: 581a87e
---
## Umgesetzt
- **Sitzungsdauer 365 Tage** (`lib/auth-login.js:14`): Die Prüfung auf dem Server (Ablaufdatum im signierten Token) und die Lebensdauer des Cookies hängen an derselben Konstante. Beide Anmeldewege setzen sie gleich, also Mail-Code und Einmal-Link.
- **Mail-Code und Zertifikatszwang sind unverändert.** Geändert wurde nur diese eine Zeile, Nginx wurde nicht angefasst.
- **Committet und live:** PM2 `transcript-api` wurde neu gestartet, der Dienst ist online und `/api/health` meldet `ok`.
- **Cookie geprüft:** Mit demselben Wert und denselben Einstellungen erzeugt Express `Max-Age=31536000; Expires=Mon, 13 Dec 2027 …; HttpOnly; Secure; SameSite=Lax`. Eine echte Testanmeldung am Live-Dienst habe ich nicht gemacht, weil der Befehl eine Freigabe gebraucht hätte. Andres nächste Anmeldung zeigt es direkt (Browser → Cookie `ta_session` → Ablauf Dez. 2027).
- **Bestehende Sitzungen gelten weiter.** Der Signierschlüssel steht fest in `.env` und hat sich beim Neustart nicht geändert. Das Ablaufdatum steckt aber im alten Token, deshalb bleibt eine vorhandene Sitzung bei höchstens 30 Tagen ab der letzten Anmeldung. Wenn sie abläuft, meldet sich Andre einmal neu an und hat dann 1 Jahr Ruhe. Wer gleich das volle Jahr will, meldet sich jetzt einmal ab und wieder an.

## Offen für Andre
- **Projektnotiz nicht korrigiert:** Die Änderung an `/root/.claude/projects/-root/memory/transcriptai_zugang.md` und am Index `MEMORY.md` wurde von der Rechteprüfung abgelehnt (die Notiz gilt dort als geschützte Datei). Vorgesehen war ein Abschnitt „Stand 13.12.2026“ mit diesem Inhalt:
  - Anmeldung = Client-Zertifikat + Mail-Code (power-pv-Konto)
  - Sitzung 1 Jahr (Commit 581a87e)
  - Notweg: `ssh root@72.62.53.87 'node /opt/transcript-api/scripts/login-link.js'`
  - Keine Sperre der Code-Anforderung auf `werkzeug.…`; nur `uebermorgen.life/api/auth/*` gibt 404.

  Entweder die Bearbeitung freigeben, dann trage ich es nach, oder Andre ergänzt es selbst.
- Der Start-Skill „prime“ verweist auf `/home/andre/.claude/projects/-root/memory/arbeitsanweisungen.md`. Diese Datei gibt es nicht, deshalb konnte die Arbeitsanweisung nicht geladen werden. Den Pfad bitte prüfen.

## Fragen an Claude Desktop
- Keine.
