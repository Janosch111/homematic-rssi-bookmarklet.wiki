+++ Javascript Bookmarklet für die Web-Adminoberfläche der HomeMatic Zentrale CCU2/3 und baugleiche (z.B. RaspberryMatic) +++

    Nutzen / Zweck: Anzeigen der RSSI Werte aller "HomeMatic IP" Komponenten um die Funk-Signalstärke übersichtlich in einer Tabelle zu visualisieren

    Autor: Jan Just (homematic@schmerzbefreit.de)

    Entwickelt und getestet mit folgender RaspberryMatic Firmwareversion: 2.35.16.20180715

    Getestet mit folgenden Geräten: HmIP-eTRV-2, HMIP-PSM, HmIP-STHO

    Hinweis: Dieses Bookmarklet setzt eine aktive Internetverbindung voraus!

    Tipp zum Anlegen eines Bookmarklet-Lesezeichens im Browser: https://www.stichpunkt.de/bookmarklets/

    Relevante Parse URLS:
        Homematic WebUI Startseite:  https://xxx.meine-homematic.de/pages/index.htm?sid=@xxx@&client=3
        Device Startseite: https://xxx.meine-homematic.de/tools/devconfig.cgi?sid=@xxx@
        Device Übersicht: https://xxx.meine-homematic.de/tools/devconfig.cgi?cmd=list_devices&sid=@xxx@
        Beispiel URL fuer Maintanance Details: https://xxx.meine-homematic.de/tools/devconfig.cgi?cmd=config&device=000A1709AF5E94:0&iface=HmIP-RF&sid=@xxx@
        Quelle für Originale Geräte-Bilder: https://xxx.meine-homematic.de/tools/devicetypes.html

    Tools:
        aus diesem JS-Code Bookmarklet erzeugen mit:
        - https://mrcoles.com/bookmarklet/ (inkl. Kommentare)
        - http://bookmarklets.org/maker/ (ohne Kommentare und maximal komprimiert)

        ein beliebiges Bookmarklet in leserlichen JS-Code zurückverwandeln:
        - http://jsbeautifier.org/

   letzte Änderung:
        - 30.08.2018: JJ: initiale Version
