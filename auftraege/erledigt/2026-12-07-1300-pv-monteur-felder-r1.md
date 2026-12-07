---
projekt: pv-monteur
ziel: vorschau
bezug: 2026-12-07-1204-pv-monteur-lastgang-speicher
---
# Was soll passieren
Weiter auf Zweig `diagnose` (Worktree `.wt-diagnose`). Gesamtlimit 30 min, Rückmeldung spätestens nach 22 min, nach jedem grünen Teil committen. Gezielte Tests mit `timeout 300`. Nichts ausliefern, kein PM2, keine .env. Shell: keine verketteten Befehle, kein `cd`; `git -C`, absolute Pfade, `node --test <datei>`.

## Antworten
- **R1-Verstoß beheben (zuerst!):** Im AZ-Referenzfall die selbst gesetzten Zwischenwerte 198/184 V entfernen. Die Messreihe enthält nur gemessene Werte: Leerlauf 210 V, alle WR zugeschaltet 170 V; L2/L3 235 V. Der Leerlauf zählt als Stufe (Leerlauf + eine Laststufe reicht für AZ-2; „monoton“ ist bei zwei Werten erfüllt). Testdaten dürfen nie erfundene Messwerte enthalten – lieber eine Regel `nicht_bewertbar` als ein ausgedachter Wert.
- AZ-4 Toleranz 2 % Un: bestätigt. Einspeisepunkt 235 V: Laststand unbekannt – AZ-1 darf dann mit dem Leerlauf am UV vergleichen, Hinweis „Laststand am Einspeisepunkt nicht erfasst“.
- Allowlist hinter `PVM_DIAGNOSE` (Variante a): `diagnose_wr_status`, `lastgang_angaben`, `ac_zuleitung` am Vorgang; `verschattung` (true/false/Text) je WR und je Eingang in `wr_belegung`. Freitext wird nicht ausgewertet (so richtig).
- Neubewertung beim normalen Speichern (PUT) mit Lastgang: ja, nachziehen (nur Lesezugriff).
- Lastgang-Übernahme: nur Rolle Leitung. HTTP-Test für die Route: ja.
- `lib/firma-loeschung.js`: `lastgaenge` mitlöschen, Test.
- PDF „WR null“: beheben (Text „Anlage“ wie in der Tafel).
- Promille-Führung: in Ordnung, keine Ausnahme an S-1.
- S37/Webseiten-Text: zurück auf **65**; der Test zählt die Messpunkte ohne `D4_MENGE` (die Display-Ablesungen sind nicht öffentlich beworben, solange der Riegel zu ist).

# Abnahmekriterien
- Tests grün; in der Rückmeldung bestätigen, dass in `tests/daten/` kein Messwert steht, der nicht aus `projekte/pv-monteur/diagnose/` stammt.
