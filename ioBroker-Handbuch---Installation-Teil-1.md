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