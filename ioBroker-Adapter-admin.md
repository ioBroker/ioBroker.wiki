##admin
Der Adapter admin dient der Bedienung der gesamten ioBroker-Installation. Er stellt ein Webinterface zur Verfügung. Dieses wird unter der \<IP-Adresse des Servers\>:8081 aufgerufen.

Dieser Adapter wird direkt bei der Installation von ioBroker angelegt.


###Konfiguration:
Das Konfigurationsfenster des Adapters admin bietet folgende Einstellungen:

![ioBroker Adapter admin Konfig](https://github.com/Homoran/ioBroker_Wiki/blob/master/iobroker_instance_admin_konfig.jpg)

**IP:** Hier wird die IP-Adresse unter der der Adapter erreichbar ist eingegeben. Verschiedene Ipv4 und Ipv6 Möglichkeiten stehen zur Auswahl. Default ist 0.0.0.0. Dies sollte auch so stehen bleiben.

**Port:** Hier wird der Port, unter der der Administrator aufgerufen werden kann eingestellt. Falls auf dem Server mehrere Webserver laufen muss dieser Port angepasst werden, damit es nicht zu Problemen wegen doppelter Portvergabe kommt.

**Verschlüsselung:** Soll das sichere Protokoll https verwendet werden ist hier ein Haken zu setzen.
Authentifikation: Soll eine Authentifizierung erfolgen ist hier ein Haken zu setzen.

**Puffer:** @todo@

### Bedienung:
Die Hauptseite des Administrators besteht aus mehreren Reitern:

**Adapter:** Hier können die Instanzen eines Adapters installiert und gelöscht werden. Außerdem kann mit dem Update Icon links unten auf neue Versionen abgefragt werden.
![ioBroker Adapter admin adapter](https://github.com/Homoran/ioBroker_Wiki/blob/master/ioBroker_Admin_UI20150114.jpg)
Die verfügbare und die installierte Version des Adapters wird angezeigt. Zur Übersicht wird der Entwicklungsstand eines Adapters farblich hinterlegt. (rot = in Planung; orange = Alpha; gelb = Beta).

Ebenso können hier updates auf eine neuere Version des Adapters durchgeführt werden. Liegt eine neue Version vor, erscheint die Beschriftung des Reiters in grüner Farbe. 

Ist das Fragezeichen-Icon in der letzten Spalte aktiv, gelangt man von dort aus mit einem Klick auf eine weiterführende Seite mit Informationen zu dem Adapter.

Die verfügbaren Adapter sind alphabetisch sortiert. Bereits installierte Instanzen rücken in den oberen Bereich der Liste.

**Instanzen:** Hier werden die bereits installierten Instanzen aufgelistet und können entsprechend konfiguriert werden.
![ioBroker Adapter admin instances](https://github.com/Homoran/ioBroker_Wiki/blob/master/ioBroker_instances_UI20150114.jpg)
Wenn die Bezeichnung der Instanzen unterstrichen sind, kommt man direkt beim Anklicken der Bezeichnung auf die entsprechende Seite.

**Objekte:** die verwalteten Objekte (z.B. die Geräte/Variablen/Programme der CCU)
![ioBroker Adapter admin objects](https://github.com/Homoran/ioBroker_Wiki/blob/master/iobroker_instance_admin_objects.jpg)

**Zustände:** Die aktuellen Zustände der Objekte
![ioBroker Adapter admin states](https://github.com/Homoran/ioBroker_Wiki/blob/master/iobroker_instance_admin_states.jpg)
Hat man auch noch den Adapter history installiert, kann man ausgewählte Datenpunkte loggen. Die geloggten Datenpunkte werden rechts ausgewählt und erscheinen dann mit einem grünen Logo.

**Skripte** Dieser Reiter ist nur aktiv, wenn auch der javascript-Adapter installiert ist.
@todo@

**Node-red** Dieser Reiter ist nur sichtbar, wenn auch der nodered-Adapter installiert ist.
@todo@

**hosts:** der Rechner, auf dem ioBroker installiert ist. Hier kann die aktuelle Version des js-Controllers upgedated werden. Liegt eine neue Version vor, erscheint die Beschriftung des Reiters in grüner Farbe.
![ioBroker Adapter admin hosts](https://github.com/Homoran/ioBroker_Wiki/blob/master/ioBroker_admin_Hosts_update.jpg)
um nach einer neuen Version zu suchen, klickt man auf das update-Icon am unteren linken Bildrand.

**Aufzählungen:** Hier werden die Favoriten, Gewerke und Räume aus der CCU aufgelistet.
![ioBroker Adapter admin enum](https://github.com/Homoran/ioBroker_Wiki/blob/master/iobroker_instance_admin_enums.jpg)

**Benutzer:** Hier können Benutzer angelegt werden. Dazu links unten auf das (+) klicken. Standardmäßig ist der Administrator angelegt.
![ioBroker Adapter admin user](https://github.com/Homoran/ioBroker_Wiki/blob/master/iobroker_instance_admin_user.jpg)

**Gruppen:** Hier können durch den Klick auf das (+) am unteren linken Bildrand Usergruppen angelegt werden. 
![ioBroker Adapter admin groups](https://github.com/Homoran/ioBroker_Wiki/blob/master/iobroker_instance_admin_groups.jpg)
Über das Pulldownmenü werden die angelegten User den Gruppen (auch mehreren) zugeordnet.

**Ereignisse:** eine Liste der laufenden Aktualisierung der Zustände
![ioBroker Adapter admin events](https://github.com/Homoran/ioBroker_Wiki/blob/master/iobroker_instance_admin_events.jpg)

**log:** hier wird das log angezeigt. 
![ioBroker Adapter admin log](https://github.com/Homoran/ioBroker_Wiki/blob/master/iobroker_instance_admin_log.jpg)

Im Reiter Instanzen kann bei den einzelnen Instanzen der zu loggende Loglevel eingestellt werden. In dem Auswahlmenü wird der anzuzeigende Mindest-Loglevel ausgewählt.
Sollte ein Error auftreten, erscheint die Beschriftung des Reiters in roter Farbe.  