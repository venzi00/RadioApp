# Radio-App (PWA)

Dateien: index.html, manifest.webmanifest, sw.js, icons/

## Aufs Handy bringen
Die App muss über **https://** ausgeliefert werden (nicht als lokale Datei),
sonst gibt es keinen Vollbild-Start und kein Installieren. Einfache Wege:
- GitHub Pages, Netlify Drop (Ordner per Drag & Drop) oder Cloudflare Pages
- eigener Webserver / NAS mit HTTPS

## Installieren
- Android (Chrome): Seite öffnen → Menü ⋮ → „App installieren“ / „Zum Startbildschirm“
- iPhone (Safari): Teilen → „Zum Home-Bildschirm“

## Hinweise
- Stream-Links müssen mit https:// beginnen (http-Streams blockiert der Browser auf https-Seiten).
- Wiedergabe läuft im Hintergrund weiter; Steuerung über Sperrbildschirm,
  Benachrichtigung und Kopfhörertasten (Weiter/Zurück = Senderwechsel).
- Bei Android ggf. Akku-Optimierung für Chrome deaktivieren, falls der Stream nach langer Zeit abbricht.
- Sendersuche (Einstellungen) nutzt radio-browser.info und zeigt nur https-Streams.
- Titelanzeige erscheint nur, wenn der Sender-Server die Infos für Web-Apps freigibt
  (klappt z. B. bei Antenne Bayern, nicht bei den ARD-Sendern).
- Senderliste lässt sich in den Einstellungen exportieren/importieren (JSON).
