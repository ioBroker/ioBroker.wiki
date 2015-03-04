# Installation von ioBroker auf verschiedenen Systemen
**Übersicht:**

Die Installation von ioBroker ist auf verschiedenen Systemen möglich.
Einzige Voraussetzung ist eine funktionierende Installation von node.js

Daher ist das übliche Vorgehen:
- Installation von node.js [http://nodejs.org/](http://nodejs.org/)http://nodejs.org/
- Erstellen eines Installationsordners für ioBroker.
- Wechsel dorthin und Aufruf von ```npm install iobroker```


## Installation unter Windows:
Zuerst muss node.js installiert werden (Download: [http://nodejs.org/download/](http://nodejs.org/download/))

**Vereinfacht geht das mit der Installationsroutine von Bluefox: 
(Download: [ioBrokerInstaller.0.5.0.exe](http://download.iobroker.org/ioBrokerInstaller.0.5.0.exe))**

Zielordner erstellen und darin als Administrator mit der Eingabeaufforderung ```npm install iobroker``` aufrufen.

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

Die (Micro)-SD Karte wird jetzt am besten mit dem SD-Formatter mit der Option Size Adjustment „ON“ formatiert. 
[Download SD Formatter](https://www.sdcard.org/downloads/formatter_4/)
Das Image wird nun entpackt und anschließend mit Hilfe des Programms Win32_Diskimager auf die SD-Karte geschrieben.
[Win32 DiskImager download](http://www.heise.de/download/win32-disk-imager-1192033.html)

Dazu wählt man die Datei nach anklicken des Ordnersymbols aus. Achtung, die Voreinstellung zeigt nur *.img-Dateien, diese Einstellung muss bei Images von Igor geändert werden auf *.*, da die entpackte Datei eine *.raw-Datei ist. Bei den Images von Igor befindet sich jetzt noch der imagewriter dabei, der findet jedoch nur die *.raw Dateien.

Jetzt wird die SD-Karte aus dem PC genommen und in den Einplatinencomputer gesteckt. Dort sollten Tastatur und Maus an die beiden USB-Anschlüsse und ein Monitor an den entsprechenden Anschluß. Weiterhin gehe ich davon aus, dass der LAN-Anschluss genutzt wird.

Nun versorgen wir den Einplatinencomputer mit Strom. Dieser bootet jetzt das Betriebssystem von der SD-Karte, was beim ersten mal etwas länger (ca. 1 Minute, später nur wenige Sekunden) dauert.

Bei den Images von Igor erscheint auf dem Bildschirm dementsprechend „firstrun“, bei Raspbian erscheint das Programm raspi-config, mit dem auch die weiteren Parameter geändert werden können.

Als erstes wird der Speicherplatz auf der SD-Karte erweitert, so dass sie vollständig zur Verfügung steht, bei Igors Images geschieht das automatisch, bei Raspbian wählen wir dazu den Menüpunkt „expand filesystem“. 
Dann wird das komplette Wheezy konfiguriert. Zwischendurch wird ggf. neu gebooted. 

Wenn alles fertig ist erscheint das login. Username bei Igors Images ist root und das passwort ist 1234, bei raspbian ist der Username „pi“ und das passwort „raspberry“

Das Passwort MUSS bei Igors images als erstes geändert werden.

Da die Installation von ioBroker als root durchgeführt werden muss, muss bei raspbian noch der root-Zugang freigeschaltet werden. Dazu loggen wir uns zunächst als user pi mit dem Passwort raspberry ein. Dann rufen wir auf:

`_**sudo passwd root**_`

Anschließend wird nach einem passwort und dessen Bestätigung gefragt. Danach verlassen wir die Konsole mit 

`_**exit**_`

und loggen uns wieder als root ein.

**ACHTUNG! root heißt auch root!!**
