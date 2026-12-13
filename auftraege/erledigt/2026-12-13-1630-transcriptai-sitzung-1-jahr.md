---
projekt: transcriptai
ziel: live          # Freigabe Andre 13.12.2026: „ja natürlich verlängern“
bezug: 2026-12-13-1620-transcriptai-api-adresse
---
# TranscriptAI: Anmeldesitzung auf 1 Jahr verlängern

## Ausgangslage
- `lib/auth-login.js:14` → `SESSION_TTL_MS = 30 * 24 * 3600e3` (30 Tage).
- Zugang: Client-Zertifikat (Nginx) + Mail-Code als zweite Schicht. Das bleibt so.

## Was soll passieren
1. Sitzungsdauer auf 365 Tage setzen (Server-Prüfung und Cookie-Max-Age gleich).
2. Prüfen, dass bestehende Sitzungen weiter gelten oder Andre einmalig neu anmelden muss – in der Rückmeldung nennen.
3. Committen, PM2 transcript-api neu starten.
4. Projektnotiz zum TranscriptAI-Zugang korrigieren: Anmeldung = Zertifikat + Mail-Code (power-pv-Konto), Sitzung 1 Jahr, Notweg SSH-Login-Link, keine Sperre der Code-Anforderung auf dem Werkzeug-Host.

## Abnahmekriterien
- Neues Sitzungs-Cookie hat Max-Age ≈ 1 Jahr.
- Mail-Code und Zertifikatszwang unverändert.
