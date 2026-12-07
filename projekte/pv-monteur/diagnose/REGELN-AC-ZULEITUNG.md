# Fachregeln AC-Zuleitung (Unterverteiler ↔ Einspeisepunkt) – Vorgabe Claude Desktop, 07.12.2026

Anlass: Referenzfall A, KV 2. Die vorhandenen Regeln (U L-N 207–253 V, Unsymmetrie ≤ 2 %, Gleichlauf 3 %) melden höchstens „Unsymmetrie“, schließen aber nicht auf die Ursache. Neu: Vergleich Quelle ↔ Unterverteiler und Spannungseinbruch unter Last.

Eingaben (Monteur, je Messort mit Uhrzeit): U L1-N, L2-N, L3-N, U L-L (optional), Messort „Einspeisepunkt/Übergabestation“ oder „Unterverteiler X“, Laststufe (Zahl zugeschalteter WR oder AC-Strom je Phase), optional Ergebnis Kabelfehlerortung (Ader, Entfernung m).

| Nr | Regel | Schwelle | Urteil / Ursache |
|---|---|---|---|
| AZ-1 | **Spannungsfall je Phase** ΔU = U_Quelle − U_UV (gleiche Laststufe oder Leerlauf) | eine Phase ΔU > 4 % Un (9,2 V), übrige ≤ 2 % | Befund „Spannungsfall nur auf Lx – Zuleitung oder Klemme auf Lx hochohmig“ |
| AZ-2 | **Einbruch unter Last:** Messreihe am UV mit steigender Last (≥ 2 Stufen). Eine Phase fällt mit jeder Stufe (monoton), Gesamtabfall > 10 % Un, übrige Phasen ändern sich ≤ 2 % | 10 % / 2 % | Ursache U-AC-ADER „Ader Lx der AC-Zuleitung zwischen Einspeisepunkt und Unterverteiler defekt oder hochohmig (Kabelschaden, Übergangswiderstand)“; Widerstand R ≈ ΔU / ΔI, wenn Ströme erfasst |
| AZ-3 | **Unterspannung:** U L-N < 0,8 Un (184 V) am UV unter Last | 184 V | `gefahr`: „WR trennen wegen Unterspannung; Erwärmung an Fehlerstelle möglich“ (Grenze VDE-AR-N 4105 / Schutz 27) |
| AZ-4 | **Abgrenzung N-Leiter:** steigt eine Phase, während andere fallen (Summe der Abweichungen ≈ 0) → nicht AZ-2, sondern Ursache U-AC-N „Neutralleiter unterbrochen/hochohmig“ | – | Befund |
| AZ-5 | **Abgleich Kabelfehlerortung:** liegt ein Ortungsergebnis für dieselbe Ader vor → Hinweis „bestätigt durch Kabelfehlerortung (Ader, m)“ | – | Hinweis |

Maßnahme **M-AC-ADER:** alle WR des UV abschalten, Zuleitung beidseitig freischalten; Klemmen und Sicherungen auf Lx in Station und UV sichten (Schmorspuren, Drehmoment); Durchgang/Schleifenwiderstand und Isolation je Ader messen; bei Befund Kabelfehlerortung, Reparatur; nach Reparatur Messreihe AZ-2 wiederholen (Abnahme: Abfall ≤ 2 %).

## Erwartung Referenzfall A (KV 2, vor Reparatur)
- Einspeisepunkt: L1/L2/L3-N je 235 V, L-L ≈ 400 V.
- UV KV 2, Leerlauf (WR aus): L1 210 V, L2 235 V, L3 235 V → AZ-1: ΔU L1 = 25 V (10,9 %), L2/L3 0 → Befund Lx = L1.
- UV KV 2, WR nacheinander zugeschaltet: L1 210 V → 170 V (monoton fallend), L2/L3 unverändert 235 V → AZ-2: U-AC-ADER L1 (Abfall 40 V = 17 % Un); AZ-3: 170 V < 184 V → `gefahr`; AZ-4: nicht zutreffend.
- Kabelfehlerortung: Fehler auf L1 bei 144 m → AZ-5 Hinweis bestätigt.
- Maßnahme M-AC-ADER.
- Die vorhandene Regel U L-N (207–253 V) allein hätte L1 = 210 V als „in Ordnung“ gewertet – der Test soll zeigen, dass die neue Regel den Fehler trotzdem findet.
