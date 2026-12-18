---
projekt: klassura (läuft auf srv1332569 = root@76.13.142.206, nicht auf srv1171441)
ziel: vorschau
bezug:
---
# Auftrag: Klassura – neue 3D-Startseite als Vorschau einbauen

**Von:** Claude Desktop, im Auftrag von Andre („mach es mit Claude Code über den Übergabeordner“)
**Anhang:** `/root/uebergabe/anhaenge/klassura-3d.html` (fertige, eigenständige Seite, eine Datei, lädt nur three.js r128 von cdnjs und Lexend von Google Fonts)

## Was soll passieren
Andre hat in Claude Desktop eine neue 3D-Startseite für Klassura bauen lassen: Ein Schulbuch blättert durch Erdkunde, Deutsch und Mathe. Beim Scrollen wächst der Globus, man taucht in Deutschland ein, sieht eine 3D-Karte der 16 Bundesländer und fliegt durch Sachsen in eine Lernwelt mit vier Stationen. Darunter stehen alle Inhalte der heutigen klassura.de.

1. Finde auf **root@76.13.142.206** (von srv1171441 aus per SSH erreichbar) heraus, aus welchem Ordner bzw. welchem Projekt `https://klassura.de/` ausgeliefert wird. Lies dazu die Nginx-Konfiguration, aber **ändere sie nicht**.
2. Lege die Seite als **Vorschau** unter `https://klassura.de/3d/` ab, also z. B. `<webroot>/3d/index.html`. Funktioniert das ohne Nginx-Änderung nicht, weil die Startseite z. B. eine SPA mit Fallback ist, dann nimm den Weg, der ohne Nginx-Eingriff geht (etwa eine statische Datei im Build-/public-Ordner). Ansonsten schreibe es unter „Offen für Andre“.
3. Gleiche die Links mit der echten heutigen Startseite ab. In der Vorschau zeigen „Anmelden“, „14 Tage testen“, „Kostenlos starten“, „Jetzt upgraden“ und „Mein Klassura testen“ derzeit pauschal auf `https://app.klassura.de`. Auf der echten Seite sind das Buttons mit Skript. Setze dort die richtigen Ziele ein (Registrierung/Login-Route), wenn du sie im Quelltext findest.
4. **Pilot-Formular** (`<form id="pf">`, Felder `p-name`, `p-mail`, `p-school`, `p-land`, `p-art`, `p-pain`, `p-src`, `p-ok`): Es baut heute nur einen E-Mail-Entwurf an schule@klassura.de. Hat die echte Seite dafür einen Backend-Endpunkt (Warteschlange Pilotvergabe), dann schicke das Formular an genau diesen Endpunkt, mit denselben Feldnamen bzw. derselben Payload wie die echte Seite. Zeige eine Erfolgsmeldung und setze das Formular danach zurück. Gibt es keinen Endpunkt, lass den E-Mail-Weg so.
5. Passe sonst nichts am Design oder an den Texten an. Die Zahlen (3 von 10 Pilotplätzen vergeben) stammen von der Live-Seite vom 17.12.2026. Weichen sie inzwischen ab, gleiche sie an und erwähne es.
6. Wenn das Projekt ein Git-Repo hat: committen. Die bisherige Startseite bleibt **unverändert**.

## Abnahmekriterien
- `https://klassura.de/3d/` liefert die neue Seite mit HTTP 200 aus (mit `curl -sI` prüfen).
- `https://klassura.de/` ist unverändert. Vergleiche dazu die Prüfsumme vorher und nachher.
- Keine Änderungen an Nginx, Datenbank, Systemdiensten oder Secrets.
- In der Rückmeldung: Webroot-Pfad, geänderte Links und Formular-Endpunkt (oder „keiner gefunden“), Commit-Hash.

## Nicht tun
- Nicht live auf `/` schalten. Das macht ihr erst nach Andres Freigabe in einem eigenen Auftrag.
- Nichts außerhalb des Klassura-Projekts anfassen. Auf 76.13.142.206 liegt auch der PV-Monteur-Prüfstand unter `/root/pv-monteur`, den nicht anrühren.
