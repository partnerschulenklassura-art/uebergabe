---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-12-07-1203-pv-monteur-ac-zuleitung
---
# Was soll passieren
Neue Fachregeln **FZ-1 bis FZ-4** nach `projekte/pv-monteur/diagnose/REGELN-FUEHRUNG-ZULEITUNG.md` im Übergabe-Repo umsetzen. Kurz: PV-Monteur soll bei einem Ausfall eines Unterverteilers so nachfragen wie ein erfahrener Kollege. Wenn die Zuleitung ohne Befund ist, muss PV-Monteur die Fragen zu Schalthandlungen am Trafo stellen, das **Logbuch der Übergabestation anfordern** und den Monteur auffordern, es zu lesen.

Arbeitsweise:
- Neuer Zweig `fuehrung-zuleitung` auf Basis von `release-2026-12-07-diagnose` (dort liegen AZ-1 bis AZ-5). Eigener Worktree. Nichts ausliefern, kein PM2, keine .env.
- Gesamtlimit 30 min, Rückmeldung spätestens nach 22 min, nach jedem grünen Teil committen. Gezielte Tests mit `timeout 300`, keine Gesamtsuite.
- Shell-Rechte: keine verketteten Befehle (`&&`, `;`, `|`) und kein `cd`; stattdessen `git -C <pfad> …`, `node <absoluter pfad>`, Tests einzeln mit `node --test <datei>`.

Teile:
1. **FZ-1/FZ-2:** In der AC-Messreihe (`vorgang.ac_zuleitung`) je Messung die Felder `sicherung` (eingesetzt/gezogen) und `messseite` (netzseite/abgangsseite). Maske fragt nach, wenn sie fehlen. Gezogen + abgangsseite → `nicht_bewertbar`, nicht in AZ-1/AZ-2, Hinweis H-AC-FREMDSPANNUNG. Alte Messungen ohne die Felder: wie bisher rechnen, mit Hinweis „Messbedingung nicht erfasst“.
2. **FZ-3:** Rückfrage „Wert bestätigen oder neu messen“ statt Urteil, Schwellen als Maschinenfelder `diagnose_fz_u_max` und `diagnose_fz_npe_max` (Vorschlagswerte aus den Fachregeln, im Code als „Vorschlag, Bestätigung Andre offen“ kommentieren).
3. **FZ-4:** Bei Anlass Fehlersuche und AZ-1 bis AZ-4 ohne Befund: Pflichtfragen F1–F4 und Unterlagen U1 (Logbuch Übergabestation) und U2 (WR-Alarmspeicher) als Monteur-Angaben am Vorgang. Offene Punkte erscheinen in Tafel und PDF, bis sie beantwortet sind. Katalog: Ursache U-AC-NETZEREIGNIS, Maßnahme M-AC-NETZEREIGNIS, Hinweis geringe Last, Texte wörtlich aus den Fachregeln.
4. **Test** `tests/fuehrung-zuleitung-referenzfall-a-uv3.test.js` mit den Werten aus „Erwartung Referenzfall A, UV 3“, dazu die Gegenprobe mit UV 2. Testdaten nur aus den Fachregeln, keine ausgedachten Messwerte (R1).

# Abnahmekriterien
- Erwartung Referenzfall A, UV 3 erfüllt: Fremdspannung aussortiert, 690 V führt zur Rückfrage, Zuleitung ohne Befund, U-AC-NETZEREIGNIS „bestätigt“, offener Punkt „Logbuch der Übergabestation anfordern und lesen“ in Tafel und PDF.
- Gegenprobe UV 2: FZ-4 springt nicht an, AZ-Ergebnis unverändert.
- Bestehende Tests zu AC-Zuleitung, Diagnose, Tafel und PDF grün.
- Rückmeldung mit Klickweg für den Monteur und Screenshot der Fragen in der Maske.
