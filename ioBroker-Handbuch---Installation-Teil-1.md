#  **!!! Anleitung ist nicht mehr aktuell. Bitte [hier](https://forum.iobroker.net/topic/22866/aufruf-iobroker-f%C3%BCr-windows-version-1-5-11) nachschauen.**

## Installation von ioBroker auf verschiedenen Systemen
**Übersicht:**

Die Installation von ioBroker ist auf verschiedenen Systemen möglich.
Einzige Voraussetzung ist eine funktionierende Installation von node.js

Daher ist das übliche Vorgehen:
- Installation von node.js [https://nodejs.org/](https://nodejs.org/)
- Erstellen eines Installationsordners für ioBroker.
- Wechsel dorthin und Aufruf von ```npm install iobroker```


***


## Installation unter Windows:
ioBroker wird unter Windows als Windows-Dienst ausgeführt. Damit ist sichergestellt das er als Service läuft und z.B. bei einem Neustart des Systems automatisch wieder gestartet wird.

ioBroker verwendet Node.js als Plattform und setzt diese voraus. (Download: [http://nodejs.org/download/](http://nodejs.org/download/))

### Automatische Installation

Am einfachsten kann ioBroker über die **Installationsroutine von Bluefox:** (Download: [ioBrokerInstaller.0.5.0.exe](http://download.iobroker.org/ioBrokerInstaller.0.5.0.exe)) installiert werden.

Die Installationsroutine benötigt eine aktive Internetverbindung. Sie installiert zuerst node.js, anschliessend wird ioBroker installiert und als Dienst eingerichtet und gestartet.

Nach der Installation steht die ioBroker-Administrationsseite unter `http://localhost:8081` zur Verfügung.

### Manuelle Installation

Alle Schritte, die von der Installationsroutine der automatischen Installation durchgeführt werden können auch manuell ausgeführt werden:

Zuerst muss node.js auf dem System installiert werden (Download: [http://nodejs.org/download/](http://nodejs.org/download/))

Dann erstellt man sich einen Zielordner für die ioBroker-Installation,
startet eine Eingabeaufforderung mit Administratorrechten, wechselt dort in den Zielordner und ruft dann auf:

`npm install iobroker `

`npm install iobroker.js-controller`

Nun kann man unter Dienste ioBroker starten und die ioBroker-Administrationsseite steht unter `http://localhost:8081` zur Verfügung


***


## Installation auf einem ARM-Einplatinencomputer
Die wahrscheinlich verbreitetste Möglichkeit wird die Installation auf einem Einplatinencomputer mit ARM - Prozessor (wie z.B. Raspberry Pi und seine Nachfolger, jedoch auch diverse NAS-Systeme sein. Deswegen wird in der Anleitung darauf auch etwas ausführlicher eingegangen werden.

Getestet wurde die Installation auf:
- Raspberry Pi
- Raspberry Pi 2
- Cubieboard 3 (cubietruck)
- Banana Pi
- CuBox i4
- ODROID-U3

Zuerst besorgt man sich eine ausreichend große und schnelle micro-SD-Karte (Class 10).

Dann lädt man das Debian-Wheezy Image für Cubox von Igor Pecovnik herunter: 

[CuBox_WheezyDownload](http://www.igorpecovnik.com/2014/08/19/cubox-i-hummingboard-debian-sd-image/)
![Cubieboard Debian SD Image](https://github.com/Homoran/ioBroker_Wiki/blob/master/Igor_Cubietruck.jpg)

für den BananaPi lädt man natürlich das entsprechende [Image](http://www.igorpecovnik.com/2014/09/07/banana-pi-debian-sd-image/).
![Banana Image](https://github.com/Homoran/ioBroker_Wiki/blob/master/Igor_BananaPi.jpg)

für den Cubietruck ebenfalls das entsprechende Image: [CuBox_Wheezy
Download](http://www.igorpecovnik.com/2013/12/24/cubietruck-debian-wheezy-sd-card-image/)
![cubietruck-debian-wheezy-sd-card-image](https://github.com/Homoran/ioBroker_Wiki/blob/master/Igor_Cubox.jpg)

Und für einen Raspberry Pi oder Raspberry Pi2 findet man das Betriebssystem-Image Raspbian [hier](http://www.raspberrypi.org/downloads/)
![Raspbian](https://github.com/Homoran/ioBroker_Wiki/blob/master/RaspBian.jpg)

Die (Micro)-SD Karte wird jetzt am besten mit dem [SD Formatter](https://www.sdcard.org/downloads/formatter_4/) mit der Option Size Adjustment „ON“ formatiert.

Das Image wird nun entpackt und anschließend mit Hilfe des Programms [Win32 DiskImager](http://www.heise.de/download/win32-disk-imager-1192033.html) auf die SD-Karte geschrieben.

Dazu wählt man die Datei nach anklicken des Ordnersymbols aus. Achtung, die Voreinstellung zeigt nur *.img-Dateien, diese Einstellung muss bei Images von Igor geändert werden auf *.*, da die entpackte Datei eine *.raw-Datei ist. Bei den Images von Igor befindet sich jetzt noch der imagewriter dabei, der findet jedoch nur die *.raw Dateien.

Jetzt wird die SD-Karte aus dem PC genommen und in den Einplatinencomputer gesteckt. Dort sollten Tastatur und Maus an die beiden USB-Anschlüsse und ein Monitor an den entsprechenden Anschluß. Weiterhin gehe ich davon aus, dass der LAN-Anschluss genutzt wird.

Nun versorgen wir den Einplatinencomputer mit Strom. Dieser bootet jetzt das Betriebssystem von der SD-Karte, was beim ersten mal etwas länger (ca. 1 Minute, später nur wenige Sekunden) dauert.

Bei den Images von Igor erscheint auf dem Bildschirm dementsprechend „firstrun“, bei Raspbian erscheint das Programm raspi-config, mit dem auch die weiteren Parameter geändert werden können.

Als erstes wird der Speicherplatz auf der SD-Karte erweitert, so dass sie vollständig zur Verfügung steht, bei Igors Images geschieht das automatisch, bei Raspbian wählen wir dazu den Menüpunkt „expand filesystem“. 
Dann wird das komplette Wheezy konfiguriert. Zwischendurch wird ggf. neu gebooted. 

Wenn alles fertig ist erscheint das login. Username bei Igors Images ist root und das passwort ist 1234, bei raspbian ist der Username „pi“ und das passwort „raspberry“

Das Passwort MUSS bei Igors images als erstes geändert werden.

Da die Installation von ioBroker als root durchgeführt werden muss, muss bei raspbian noch der root-Zugang freigeschaltet werden. Dazu loggen wir uns zunächst als user pi mit dem Passwort raspberry ein. Dann rufen wir auf:

`sudo passwd root`

Anschließend wird nach einem passwort und dessen Bestätigung gefragt. Danach verlassen wir die Konsole mit 

`exit`

und loggen uns wieder als root ein.

**ACHTUNG! root heißt auch root!!**


### Installation auf Harddisk
Da es bei einigen SD-Cards bei vielen Schreibzugriffen (z.B. der Archivierung vieler Datenpunkte) zu Fehlern im Dateisystem kommen kann, bietet es sich bei Einplatinencomputern mit SATA-Anschluß (Cubietruck, BananaPi, Cubox) an, das gesamte System auf einer Harddisk zu installieren.  

Igors images bieten dazu ein fertiges Script an. Dieses befindet sich im Ordner `/root` mit der Bezeichnung `sata-install.sh`

Ist eine mit Ext4 formatierte Festplatte an die SATA Buchse angeschlossen, lässt sich der Rest ganz einfach bewerkstelligen.

Wenn wir nicht bereits im Ordner `/root` sind wechseln wir dahin:

`cd /root`


Die Datei ist standardmäßig für die Ausführung gesperrt, das ändern wir mit:

`chmod +x sata-install.sh`

Anschließend führen wir die Datei aus mit:

`./sata-install.sh`

Nach einer Sicherheitsabfrage läuft die Installation auf der Festplatte jetzt automatisch ab. Nach einem reboot steht die ganze Partition für das weitere Arbeiten zur Verfügung. 

Die Installation benutzt die erste Partition der Festplatte. Ist nur eine Partition auf der HD steht die gesamte Harddiskt als rootfs zur Verfügung.

Als SD-Karte reicht in diesen Fällen eine minimale Größe, da diese nur noch für den Bootvorgang benötigt wird.

### Weitere Installation
Bei statischen IPs muss man die Netzwerkparameter noch am Einplatinencomputer einstellen. [Hier](https://github.com/ioBroker/ioBroker/wiki/ARM---fixe-IP)

Ansonsten können wir mit einer Fernkonsole z.B. [putty](http://www.chip.de/downloads/PuTTY_12997392.html) vom PC aus arbeiten.

Putty aufrufen, die IP-Adresse des Einplatinenrechners und Port 22 eingeben und starten. Jetzt haben wir ebenso eine Konsole, wie ansonsten auf dem Rechner selbst.

Die Ländereinstellungen (Sprache/Tastaturlayout/Zeitzone) müssen ggf. noch [angepasst werden](https://github.com/ioBroker/ioBroker/wiki/ARM---regionale-Einstellungen).

### Update der Linux-Module
Anschließend bringen wir das System auf den neuesten Stand mit den Befehlen:

`apt-get update`

`apt-get upgrade -y`

[Weiter](https://github.com/ioBroker/ioBroker/wiki/ioBroker-Handbuch-Installation-Teil-2)