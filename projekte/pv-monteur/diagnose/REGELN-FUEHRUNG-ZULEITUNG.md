# Fachregeln Führung bei Ausfall eines Unterverteilers (FZ-1 bis FZ-4) – Vorgabe Claude Desktop, 21.12.2026

Anlass: Referenzfall A, UV 3 (Messung 20.12.2026). Die Regeln AZ-1 bis AZ-5 (REGELN-AC-ZULEITUNG.md) fanden richtig „Zuleitung ohne Befund“. Die Ursache des Ausfalls lag aber außerhalb der Zuleitung: Ein Monteur hatte etwa zwei Wochen vorher den Trafo zur Prüfung ausgeschaltet und die Anlage unter Volllast wieder eingeschaltet. Die WR zeigten „kein Netz“ und liefen erst nach Aus-/Einschalten wieder an. Im Gespräch mit Claude kam das durch Rückfragen heraus. PV-Monteur muss diese Fragen selbst stellen.

Grundsatz (R1 bleibt): Die Führung erzeugt keine Messwerte. Sie stellt Fragen, fordert Unterlagen an und wertet nur aus, was der Monteur einträgt. Ursachen und Maßnahmen kommen aus dem Katalog.

| Nr | Regel | Auslöser | Was PV-Monteur tut |
|---|---|---|---|
| FZ-1 | **Messbedingung erfragen** | jede AC-Spannungsmessung am Einspeisepunkt oder UV | Pflichtangaben je Messung: „Sicherung/Trenner des Abgangs: eingesetzt / gezogen“ und „Messseite: Netzseite (oben) / Abgangsseite (unten, Richtung UV)“. Fehlt eine Angabe, fragt die Maske nach, bevor AZ-1 rechnet. |
| FZ-2 | **Fremdspannung aussortieren** | Sicherung gezogen **und** Abgangsseite | Messung als „eingekoppelte Spannung, sagt nichts über das Kabel“ kennzeichnen (Urteil `nicht_bewertbar`), nicht in AZ-1/AZ-2 verwenden. Hinweis H-AC-FREMDSPANNUNG: „Sicherung einsetzen (WR am UV aus) und erneut messen.“ |
| FZ-3 | **Ablesung bestätigen** | U L-N > `diagnose_fz_u_max` (1,1 Un = 253 V, bestätigt Andre 21.12.2026) oder U N-PE > `diagnose_fz_npe_max` (50 V, bestätigt Andre 21.12.2026) | Kein Urteil, sondern Rückfrage „Wert bestätigen oder neu messen, ggf. mit zweitem Messgerät“. Erst der bestätigte Wert geht in die Bewertung. Beide Schwellen als Maschinenfelder. |
| FZ-4 | **Ausfall ohne Befund an der Zuleitung: weiterfragen** | Anlass Fehlersuche/Ausfall und AZ-1 bis AZ-4 ohne Befund | Die Führung endet nicht mit „ohne Befund“. Sie stellt die Pflichtfragen F1–F4 und fordert die Unterlagen U1–U2 an (siehe unten). |

## FZ-4: Pflichtfragen an den Monteur
- F1: „Was zeigten die WR am UV vor dem Eingriff an?“ (Auswahl: kein Netz / Netzfehler / Isolationsfehler / dunkel / anderes, Freitext)
- F2: „Liefen die WR nach Aus- und Einschalten wieder an?“ (ja / nein / teilweise, welche)
- F3: „Gab es in den letzten Wochen Schalthandlungen am Trafo oder in der Übergabestation (Wartung, Prüfung, Netzbetreiber, Störung)?“ (ja / nein / unbekannt, Datum, wer)
- F4: „Wurde danach unter Last wieder eingeschaltet, also ohne die WR vorher abzuschalten?“ (ja / nein / unbekannt)

## FZ-4: Unterlagen anfordern und lesen lassen
- U1: **Logbuch / Betriebsbuch der Übergabestation anfordern** (beim Betreiber oder Netzbetreiber) und den Monteur auffordern, es zu lesen: Schalthandlungen, Abschaltungen, Prüfungen im Zeitraum vor dem Ausfall, jeweils Datum, Uhrzeit, wer. Eintrag des Monteurs: „Logbuch gelesen: ja / nein / nicht verfügbar“, gefundener Eintrag als Freitext mit Datum.
- U2: **Fehler-/Alarmspeicher der WR am UV auslesen** (Zeitpunkt und Code der Abschaltung). Eintrag je WR.
- Solange U1 nicht gelesen ist, steht in Tafel und PDF der offene Punkt „Logbuch der Übergabestation anfordern und lesen“. Das Protokoll kann trotzdem abgeschlossen werden, der Punkt bleibt sichtbar offen.

## Neue Ursache und Maßnahme
- **U-AC-NETZEREIGNIS** „WR nach Abschaltung und Wiederzuschaltung des Netzes (Trafo/Station) nicht selbsttätig wieder zugeschaltet, z. B. Wiedereinschalten unter Volllast“. Wird angeboten, wenn F1 = kein Netz/Netzfehler und F2 = ja und AZ-1 bis AZ-4 ohne Befund. Gilt als „bestätigt“, wenn F3 = ja oder U1 einen passenden Eintrag liefert oder U2 eine Netzabschaltung zum passenden Zeitpunkt zeigt. Sonst „Verdacht“.
- **M-AC-NETZEREIGNIS** „Vor Schalthandlungen am Trafo alle WR abschalten, danach einzeln zuschalten. Betreiber und Wartungsfirma darüber schriftlich informieren. WR-Alarmspeicher auf weitere Netzabschaltungen prüfen.“
- Hinweis zusätzlich bei AZ ohne Befund und geringer Last: „Zuleitung nur bei geringer Last geprüft; Messung unter hoher Last bei Sonne wiederholen.“ (Last < `diagnose_fz_last_gering`, Vorschlag 30 % des Nennstroms; Bestätigung offen.)

## Erwartung Referenzfall A, UV 3 (gemessene Werte vom 20.12.2026)
- Station, Abgang UV 3, Sicherungen gezogen, Abgangsseite: L1 120 V, L2 84 V, L3 69 V → FZ-2: `nicht_bewertbar`, nicht in AZ-1.
- Station, Abgang UV 3, Sicherungen eingesetzt: 237 / 237 / 238 V.
- UV 3 Eingang, WR aus: 237 / 237 / 238 V → AZ-1: ΔU 0 / 0 / 0 V, ohne Befund.
- UV 3 unter Last (8 WR): 236 / 236 / 236 V, I 8,62 / 10,65 / 10,87 A, I N 0,1 A, U N-PE 0 V → AZ-2 bis AZ-4 ohne Befund.
- Erste Ablesung U N-PE 690 V (altes Messgerät) → FZ-3: Rückfrage, Monteur verwirft den Wert, zweites Gerät 0 V.
- FZ-4 springt an. Monteur-Angaben: F1 kein Netz, F2 ja (alle 8), F3 ja (Trafo vor ca. 2 Wochen zur Prüfung ausgeschaltet), F4 ja. U1 nicht verfügbar, U2 offen.
- Ergebnis: Zuleitung ohne Befund; Ursache U-AC-NETZEREIGNIS „bestätigt“ (über F3); Maßnahme M-AC-NETZEREIGNIS; offene Punkte „Logbuch der Übergabestation anfordern und lesen“ und „WR-Alarmspeicher auslesen“; Hinweis geringe Last.
- Gegenprobe: Mit den Werten von UV 2 (Referenzfall A vor Reparatur) springt FZ-4 nicht an, weil AZ-1/AZ-2 einen Befund haben.
