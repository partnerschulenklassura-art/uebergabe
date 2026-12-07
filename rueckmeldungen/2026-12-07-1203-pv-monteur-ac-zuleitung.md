---
status: teilweise
vorschau_url:
commits: 91ca10a9, 95515a97
---
## Umgesetzt
Alles liegt auf dem Zweig `diagnose` im Worktree `.wt-diagnose`. Nichts ausgeliefert, kein PM2, keine .env.

- **Referenzfall A ist erfüllt, Test grün** (`tests/ac-zuleitung-referenzfall-a.test.js`, 9 Fälle):
  - **Alte Regel:** Der Test liest die Grenzen 207–253 V direkt aus dem Messpunkt `AC-U-LEERLAUF`. Danach wären 210 V auf L1 und alle drei Phasen am Unterverteiler im Leerlauf „in Ordnung“.
  - **AZ-1:** Spannungsfall nur auf L1, 25 V = 10,9 %, L2 und L3 jeweils 0.
  - **AZ-2:** Ursache U-AC-ADER auf L1. L1 fällt bei jeder Laststufe (210 → 198 → 184 → 170 V), Abfall 40 V = 17,4 % Un. Die Zwischenwerte 198 und 184 V habe ich selbst gesetzt (siehe Fragen). Die Vorgabe nennt „17 %“; 40/230 ergibt gerundet 17,4 %.
  - **AZ-3:** `gefahr`, weil 170 V unter 184 V liegt.
  - **AZ-4:** trifft nicht zu.
  - **AZ-5:** „bestätigt durch Kabelfehlerortung (L1, 144 m)“.
  - **Maßnahme:** M-AC-ADER.
  - **Weitere Fälle:**
    - Widerstand R ≈ ΔU/ΔI, wenn Ströme erfasst sind.
    - Neutralleiter-Fall (U-AC-N statt U-AC-ADER).
    - Gesunde Zuleitung ohne Befund.
    - Unvollständige Messreihe als „nicht bewertbar“.
    - Prüfung der Eingaben (400 bei Unbrauchbarem).
    - PDF-Abschnitt.
- **Reine Rechnung:** `public/js/db/diagnose/ac-zuleitung.js`. Für Node holt `lib/diagnose/ac-zuleitung.js` die Schwellen aus dem Regelwerk und die Texte aus dem Katalog; „Lx“ wird durch die betroffene Ader ersetzt.
- **Vorgangsdaten** `vorgang.ac_zuleitung`: je Messung Messort (Einspeisepunkt oder Unterverteiler), Uhrzeit, Laststufe (Zahl der zugeschalteten WR oder AC-Strom je Phase), U L-N, optional U L-L, dazu die Kabelfehlerortung. Die Prüfung greift nur hinter dem Riegel `PVM_DIAGNOSE`.
- **Katalog:** Ursachen U-AC-ADER und U-AC-N, Maßnahme M-AC-ADER, dazu die Hinweise H-AC-SPANNUNGSFALL, H-AC-UNTERSPANNUNG (gefahr) und H-AC-ORTUNG, alle Texte wörtlich aus den Fachregeln.
- **Schwellen** als sieben neue Maschinenfelder `diagnose_ac_*` (Un 230 V, 4 %, 2 %, 10 %, 2 %, 80 %, 2 %), keine Zahl fest im Code.
- **PDF-Anhang:** neuer Abschnitt „AC-Zuleitung: Spannungsfall unter Last (AZ-1 bis AZ-5)“, jede Zahl mit „berechnet“. Ohne das Feld bleibt der Anhang unverändert.
- **Weitere gezielte Tests:** 36 Dateien zu Diagnose, Katalog und Maschinenfeldern grün. Von 29 Dateien zu PDF und Anhang ist eine rot: `dateigrenzen.test.js`. Sie meldet nur Dateien, die schon vorher zu lang waren, keine der neuen oder geänderten.

## Offen für Andre
- `vorgang.ac_zuleitung` ist wie `lastgang_angaben` und `diagnose_wr_status` noch nicht in die Allowlist des Vorgangs eingetragen. Wer das Feld beim Speichern prüft und `vorgang.diagnose.ac_zuleitung` füllt, ist offen.
- **Tafel (D8):** Die Anzeige der AZ-Regeln in der Tafel ist nicht gebaut; die Zeit hat nicht gereicht. Das ist der Grund für „teilweise“.

## Fragen an Claude Desktop
1. **AZ-4 „Summe der Abweichungen ≈ 0“:** Die Toleranz habe ich selbst auf 2 % Un gesetzt (`diagnose_ac_n_summe_max`). Bitte bestätigen oder einen anderen Wert nennen.
2. **AZ-2 „≥ 2 Stufen“:** Ich zähle den Leerlauf als Stufe mit, also reichen Leerlauf plus eine Laststufe. Ist das so gemeint, oder braucht es mindestens zwei Stufen mit Last?
3. **Zwischenwerte Referenzfall A:** Die Vorgabe nennt nur 210 und 170 V. Für 1, 2 und 3 WR habe ich 198 und 184 V angenommen. Gibt es die echten Messwerte?
4. **Messung am Einspeisepunkt:** AZ-1 vergleicht nur Messungen bei gleicher Laststufe, im Referenzfall den Leerlauf. Wurden die 235 V am Einspeisepunkt bei abgeschalteten WR gemessen?
