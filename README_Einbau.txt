Stocking Station 2.20

Enthalten: index.html und stocking-station-logo.jpg.

Einbau:
1. ZIP entpacken.
2. index.html und stocking-station-logo.jpg in das GitHub-Projekt Stocking-Station hochladen und die vorhandenen Dateien ersetzen.
3. Änderungen veröffentlichen.
4. Seite mit https://stocking-station.github.io/Stocking-Station/?v=220 neu laden.

Bedienung 2.20:
- Der große Button „Scannen“ ist der einzige Scan-Auslöser.
- Artikel-QR-Codes werden der Sammelliste hinzugefügt. Die Kamera bleibt für weitere Scans geöffnet.
- Ein ORT-QR-Code wird automatisch als Lagerort erkannt. Wenn Artikel gesammelt wurden, werden gültige Artikel diesem Lagerort zugeordnet. Ohne Sammelliste wird die Artikelübersicht des Lagerorts geöffnet.
- Doppelte Artikel werden orange markiert und nicht doppelt gebucht. Unbekannte Artikel werden rot markiert und blockieren die Einlagerung.
- Die manuelle Artikelsuche kann ausgewählte Treffer in dieselbe Sammelliste übernehmen.

Hinweis: Die Zuordnung nutzt weiterhin das vorhandene Datenmodell mit einem Standort pro Artikel. Getrennte Teilmengen desselben Artikels an mehreren Lagerorten sind noch nicht umgesetzt. Offline-Synchronisierung zwischen Geräten ist nicht enthalten. QR-Kamera und Erkennung müssen auf dem Zielgerät getestet werden.
