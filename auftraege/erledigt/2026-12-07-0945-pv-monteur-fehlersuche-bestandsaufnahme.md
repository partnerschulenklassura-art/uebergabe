---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-11-19-1411-pv-monteur-steinpleis-fotos
---
# Was soll passieren
Vorbereitung für ein neues Fachmodul **„Fehlersuche / Ertragsdiagnose“**. PV-Monteur soll künftig aus den eingetragenen Messwerten einer Begehung (WR-Display-Auslese je MPP-Eingang, Spannungen, Riso, AC-Ströme, Wetter) selbst erkennen, welche Wechselrichter und Stränge eingeschränkt sind, warum, und was zu tun ist. Referenzfall ist die Carportanlage Steinpleis (Begehung 02.12.2026).

Dieser Auftrag ist **nur lesen und planen** (keine Codeänderung). Gesamtlimit 30 min, Rückmeldung spätestens nach 20 min. Keine Gesamtsuite, nichts ausliefern, kein PM2, keine .env.

## Fragen, die die Rückmeldung beantworten soll
1. Wo und wie erfasst PV-Monteur heute Messwerte je Wechselrichter / MPP-Eingang / Strang (Bestände, Felder, Masken, Dateien in `lib/`, `routes/`, `public/js/`)? Gibt es Felder für: P (W) je Eingang, U (V), I (A), AC-Strom je WR, Riso (MΩ), Ableitstrom (mA), Uhrzeit der Auslese, Wetter/Einstrahlung, Modultemperatur, Verschmutzung, Verschattung?
2. Welche Auswertungen/Prüfregeln laufen heute automatisch (Grenzwerte, Befund-Vorschläge, Ampeln)? Bitte Liste mit Datei:Zeile, Regel, Grenzwert, Quelle (Norm).
3. Wie sind Anlage, Teilflächen, Wechselrichter, MPP-Eingänge und Stränge (Module je Strang, Stränge je Eingang, kWp je WR) im Datenmodell abgebildet? Kann man je WR die kWp und die Strangbelegung hinterlegen?
4. Wo würde ein reines Rechenmodul `lib/diagnose/*.js` (Browser + Server wie `modulanzahl.js`) am besten andocken, und wo erscheinen Ergebnisse (Auftrag, Protokoll-PDF, Befundliste)? Wie verträgt sich das mit Regel R1 (KI erzeugt keine Messwerte – berechnete Kennzahlen aus echten Messwerten sind erlaubt, müssen aber als „berechnet“ gekennzeichnet sein)?
5. Gibt es schon Import für Tabellen (ODS/XLSX/CSV), z. B. ein Monteurs-Messblatt, oder für Lastgänge (15-min-Werte)?
6. Steht der Steinpleis-Auftrag (Zweig `steinpleis-import`) live? Welche Anlagendaten hat er?

## Ergebnis
Rückmeldung mit den Antworten und einem konkreten Bauvorschlag (Dateien, Datenfelder, Schalter-Name, Testdatei-Namen), aufgeteilt in Pakete à höchstens 25 min Arbeit. Die fachlichen Regeln liefert Claude Desktop im nächsten Auftrag.

# Abnahmekriterien
- Nichts geändert (Arbeitsbaum sauber).
- Antworten zu 1–6 mit Datei:Zeile.
- Paketplan für den Bau.
