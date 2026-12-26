# NEXUS AI v0.1

Ein kostenloser iPhone-first PWA-Prototyp.

## Enthalten
- Live-Uhrzeit und Datum
- Begrüßung passend zur Tageszeit
- Live-Wetter für Eltville am Rhein via Open-Meteo
- Aufgabenliste mit Erledigt-Status und Löschen
- Einfache Terminliste mit Uhrzeit
- Schnellnotiz
- Lokale Speicherung im Browser (localStorage)
- Installierbare PWA-Grundstruktur und einfacher Offline-App-Shell-Cache

## Lokal testen
`index.html` in einem Browser öffnen. Wetter benötigt Internet.

## Auf dem iPhone installieren
Eine PWA muss über HTTPS ausgeliefert werden, damit Service Worker und Installation zuverlässig funktionieren.

Kostenloser Weg mit GitHub Pages:
1. Neues öffentliches GitHub-Repository anlegen.
2. `index.html`, `manifest.json` und `sw.js` hochladen.
3. Repository Settings → Pages → Deploy from a branch → `main` / root.
4. Die erzeugte HTTPS-Adresse in Safari auf dem iPhone öffnen.
5. Teilen → Zum Home-Bildschirm.

## Hinweise
- Es gibt kein kostenpflichtiges Backend und keine KI-API in v0.1.
- Aufgaben, Termine und Notizen bleiben lokal auf diesem Browser/Gerät. Sie werden nicht synchronisiert und können beim Löschen von Website-Daten verloren gehen.
- Wetterdaten kommen von Open-Meteo; bei fehlender Internetverbindung ist das Wetter nicht verfügbar.
- Kalenderbereich ist in v0.1 eine einfache lokale Terminliste, noch keine iCloud-/Google-Kalender-Synchronisierung.
- Der KI-Bereich ist bewusst als späteres Modul gekennzeichnet.
