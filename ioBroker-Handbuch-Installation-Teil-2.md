### Vorbereitung der ioBroker Installation

ioBroker benötigt zwingend nodejs. Funktionierend auf ARM-Einplatinencomputern ist die Version 0.10.22, auch wenn es schon neuere Versionen gibt, ist das im Moment die empfohlene Version. Mit anderen Versionen kann es zu Problemen kommen.

(jeden Block kopieren (STRG-C in Windows – dann zu putty wechseln – rechte Maustaste klicken und mit Enter bestätigen):

`wget http://download.iobroker.org/nodejs_0.10.22-1_armhf.deb`

`dpkg -i nodejs_0.10.22-1_armhf.deb`

`rm nodejs_0.10.22-1_armhf.deb`


### Die ioBroker Installation
Es gibt verschiedene Möglichkeiten ioBroker zu installieren. 

**Die empfohlene Methode ist es als npm-Paket zu installieren** 

Dazu den Ordner /opt/iobroker anlegen:

`mkdir /opt/iobroker`

und dahin wechseln:

`cd /opt/iobroker`

dann installieren wir iobroker mit:

`npm install iobroker`

Die Installation endet mit der Info:
_Auto-start was enabled. Write "update-rc.d -f iobroker.sh remove" to disable auto-start_

_iobroker is started. Go to "http://ip-addr:8081" to open the admin UI._
   
   
   
   
Es gibt auch ein nicht mehr ganz aktuelles Debian-Paket (der aktuelle Stand ist [im Forum](http://forum.iobroker.org/viewtopic.php?f=12&t=277) zu finden). Die Nutzung wird jedoch nicht empfohlen

`wget http://download.iobroker.org/ioBroker-0.4.2.deb`

`dpkg -i ioBroker-0.4.2.deb`

###Konfiguration der WebUI von ioBroker (admin)

Jetzt kann man jetzt unter der <IP des ioBroker Servers>:8081 den Administrator von ioBroker im Browser aufrufen.

Als erstes öffnet sich ein Fenster mit der Lizenzvereinbarung.

Dieses natürlich mit ok quittieren.

Sieht man bei dem Reiter „hosts“, dass die Schrift in grün angezeigt wird, ist dies ist ein Zeichen dafür, dass es ein Update für den js-controller gibt. 

**Bei Installation mit npm ist alles auf dem neuesten Stand.**

Sollte dies nicht der Fall sein, muss der Cache von npm geleert werden mit:

`npm cache clean`

Anschließend nochmals 

`npm install IRGENDWAS`

aufrufen.

Es wird die verfügbare Version in grün und dahinter die installierte Version angezeigt.
Nach einem Klick auf den Button „Update“ wird der Controller auf den neuesten Stand gebracht.


![Update nach Installation](https://github.com/Homoran/ioBroker_Wiki/blob/master/ioBroker_controller_update.jpg)

Ist das Update durchgelaufen wechselt man auf den Reiter „Adapter“. 

**Nach einer npm Installation wird dieser Reiter als erstes angezeigt.**

![Admin nach Installation](https://github.com/Homoran/ioBroker_Wiki/blob/master/ioBroker_Admin_UI20150114.jpg)

Die bisher verfügbaren Adapter werden hier mit ihren verfügbaren (und installierten) Versionen angezeigt. Zur Übersicht ist der Entwicklungsstand farblich gekennzeichnet.

Die Adapter werden in der Anleitung in einzelnen Kapiteln näher beschrieben.

Als erstes sollte man den hm-rega-Adapter installieren, wenn man die Daten aus der CCU übernehmen will. Der dazu notwendige  hm-rpc-Adapter wird automatisch mit installiert.

Dazu klickt man in der letzten Spalte auf das (+).

Ein kleines Fenster mit dem Installations-Log erscheint und beendet sich selbst.

Die bereits installierten Instanzen werden in den oberen Bereich der Liste verschoben.

Zur Konfiguration der Adapter wechselt man auf den Reiter „Instanzen“:

![Instances](https://github.com/Homoran/ioBroker_Wiki/blob/master/ioBroker_instances_UI20150114.jpg)

Zur Konfiguration der Instanz wird das zweite Icon von links angeklickt und im aufspringenden Konfigurationsfenster konfiguriert.

Nach der Konfiguration wird das Konfigurationsfenster mit „Speichern und zumachen“ geschlossen.

Noch ist die Instanz in der Tabelle als false gekennzeichnet.

Dort bitte doppelt klicken, oder das ändern Icon (den Bleistift) anklicken es erscheint eine Checkbox, diese anhaken und mit dem Haken rechts bestätigen!

![Instanz aktivieren](https://github.com/Homoran/ioBroker_Wiki/blob/master/iobroker_instance_admin_instances03.jpg)

Jetzt ist der Adapter aktiv

###Der Multihost Modus

ioBroker ist in der Lage die Aufgaben auf mehrere Server zu verteilen. Dadurch kann man die Rechenlast auf mehrere hosts verteilen, man kann aber auch systemspezifische Erweiterungen eines Einplatinencomputers nutzen (GPIO von einem RaspberryPi, obwohl der „Hauptrechner“ ein leistungsfähigerer BananaPi ist.

Dazu installiert man zuerst auf allen verwendeten hosts ganz normal ioBroker. Auf den untergeordneten hosts führt man nach der Installation in dem entsprechenden Installationsverzeichnis den folgenden Befehl aus:

`./iobroker setup custom`

in dem nun folgenden Dialog wird wie folgt eingegeben:

Type of objects DB [file, couch, redis], default [file]: ENTER

Host of objects DB(file), default[127.0.0.1]: < IP ADRESSE>  vom Hauptsystem

Port of objects DB(file), default[9001]: ENTER

Type of states DB [file, redis], default [file]: ENTER

Host of states DB (file), default[cubie]: ENTER

Port of states DB (file), default[9000]: ENTER

Nun das untergeordnete System neu starten.

Auf dem Hauptsystem erscheint danach unter Hosts auch der neu angelegte Host.

Nun gibt es zwei Möglichkeiten die Aufgaben zu verteilen.

Ist es eine Neuinstallation wählt man bei dem Reiter Adapter in dem pulldown-Menü über der Adapterliste den Host aus, auf dem die Instanz des Adapters installiert werden soll:

![Multihost-Admin](https://github.com/Homoran/ioBroker_Wiki/blob/master/ioBroker_multihost_Adapter.jpg)

anschließend fügt man dort die Instanz hinzu, indem man auf das (+) in der rechten Spalte klickt.

Hat man bereits vorher viele Adapter auf einem Host installiert, kann man die Zuordnung der bereits installierten Instanzen nachträglich auf dem Reiter Instanzen ändern:

![Multihost-Instances](https://github.com/Homoran/ioBroker_Wiki/blob/master/ioBroker_multihost_instances.jpg)

### Update und Upgrade der Adapter und des Controllers

Im Reiter Adapter oder hosts wird das update ausgelöst, indem unten links in der Ecke das update-Icon angeklickt wird:

![Adapter-Update](https://github.com/Homoran/ioBroker_Wiki/blob/master/ioBroker_Adapter_Update03.jpg)

Es erscheint dann die Beschriftung des Reiters Adapter, bzw. Hosts bei einer neuen Version des controllers, in grüner Schrift.
Jetzt kann man über das Upgrade-Icon den jeweiligen Adapter bzw. den js-controller upgraden.

Alternativ kann man über die Konsole wird das Installationsverzeichnis aufgerufen. Darin wird der Befehl:

`./iobroker update`

aufgerufen. Es erscheint eine Auflistung der zur Verfügung stehenden Adapter und deren Versionen sowie die installierten Versionen. Sollte es eine neue Version geben, ist dies mit updateable gekennzeichnet.

Bei erneuten Aufruf der WebUI erscheint dann die Beschriftung des Reiters Adapter, bzw hosts bei einer neuen Version des controllers, in grüner Schrift.

Sollte es bei diesem Vorgehen zu Problemen kommen kann man ggf. mit:

`npm install iobroker.adaptername`

`./iobroker restart`

die alte Version überschreiben, wobei _adaptername_ durch den Namen des gewünschten Adapters zu ersetzen ist.


### Deinstallation von ioBroker

ioBroker kann restlos entfernt werden mit:

`update-rc.d iobroker.sh remove`

`rm /etc/init.d/iobroker.sh`

`rm /opt/iobroker/* -R`

In diesem Fall bleibt der Ordner /opt/iobroker bestehen. Falls dieser auch noch entefrnt werden soll kann das mit `rmdir /opt/iobroker/` geschehen.