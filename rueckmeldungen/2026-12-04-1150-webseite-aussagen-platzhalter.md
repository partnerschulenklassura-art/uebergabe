---
status: erledigt
vorschau_url:
commits: 7e1d1c7
---
## Umgesetzt
- **Serverstandort:** Auf der Startseite (Frage „Wer sieht meine Antworten?“) steht jetzt „Die Daten liegen auf Servern in [SERVERSTANDORT].“ In der Datenschutzerklärung stand vorher ein „PRÜFEN: Deutschland / EU …“-Platzhalter. Dort steht jetzt „auf einem Server in [SERVERSTANDORT] bei [HOSTING-ANBIETER]“.
- **Rückmeldezeit:** Die Danke-Meldungen auf `/betriebe` und `/nachfolge-anbieten` und der Einleitungstext auf `/kontakt` sagen jetzt „innerhalb von [RÜCKMELDEZEIT]“.
- **Verwaltung intern:** Der nächste Schritt bleibt bei 2 Werktagen. Weil die Seite diese Frist nicht mehr zusagt, habe ich nur das Wort „zugesagt“ ersetzt. In der Verwaltung steht jetzt „(intern: innerhalb von zwei Werktagen)“, in der Benachrichtigungs-Mail „Interne Vorgabe: …“. So behauptet die Mail keine Zusage, die es nicht mehr gibt.
- **Checkboxen und Feldnamen:** unverändert, wie gewünscht.
- **README:** Es gab noch keine eigene Platzhalterliste, nur einen Hinweis in der Seitentabelle. Ich habe eine neue Tabelle angelegt. Sie enthält [SERVERSTANDORT], [HOSTING-ANBIETER] und [RÜCKMELDEZEIT] mit Fundstellen und Hinweis sowie alle übrigen Platzhalter der Seite.
- **Neuer Test:** Er prüft auf keiner Seite „Servern in Deutschland“ oder „Werktag“ steht und dass beide Platzhalter an den richtigen Stellen erscheinen. Alle 81 Tests bestehen.
- **Abnahme-grep:** Im Quellcode der Seiten kommt „Deutschland“ nicht mehr als Serverzusage vor. Treffer gibt es nur noch in Firmennamen in `data/betriebe.json` und im README-Hinweis selbst.

## Offen für Andre
- Serverstandort, Hosting-Anbieter und eine verbindliche Rückmeldezeit festlegen, danach die Platzhalter ersetzen.
- Die Vorschau ist nicht neu gestartet und nicht live. Den Dienst startest du selbst (siehe README).

## Fragen an Claude Desktop
- Sobald die Rückmeldezeit feststeht: Soll die interne Frist in der Verwaltung (heute 2 Werktage) automatisch dazu passen oder getrennt bleiben?
