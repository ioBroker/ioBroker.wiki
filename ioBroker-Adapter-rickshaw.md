Der Adapter dient der grafischen Darstellung von Meßwerten. Er wird unter anderem zur grafischen Darstellung bei dem history-Adatpter benötigt, kann jedoch auch als eigenständige Applikation zur gleichzeitigen Darstellung mehrerer Datenpunkte benutzt werden.

### Konfiguration: 
![ioBroker Adapter rickshaw Konfig](https://github.com/Homoran/ioBroker_Wiki/blob/master/ioBroker_Adapter_rickshaw01.jpg)
Eine Konfiguration ist nicht nötig


### Bedienung:
Der Adapter wird über \<IPdesServers\>:8082/rickshaw/ oder über den Hyperlink im Reiter Instanzen des admin-Adapter aufgerufen.
![ioBroker Adapter rickshaw](https://github.com/Homoran/ioBroker_Wiki/blob/master/ioBroker_Adapter_rickshaw00.jpg)

Die Eingabefelder gliedern sich in 5 Blöcke:

####Input data

**Datapoints:** Die Anzahl der darzustellenden Datenpunkte. Je nach eingegebener Zahl öffnen sich entsprechend viele Menüpunkte lines

**Line xx:** über das Auswahl-Icon wird hier der darzustellende Datenpunkt ausgewählt. In dem aufspringenden Auswahlmenü kann gefiltert werden (z.B. Name) um den gewünschten Datenpunkt schneller zu finden. 

**Range:** Die gewünschte Zeitachse der Darstellung

**Width:** Die gewünschte Breite der Grafik in Pixel

**Height:** Die gewünschte Höhe der Grafik in Pixel

**Chart Type:** die gewünschte Darstellungsweise (Line, Area, Balken, usw..)

####Legend and Axes

**Show Axis Bottom:** Darstellung der X-Achse an der Unterseite der Grafik.

**Show Axis left:** Darstellung der Y-Achse an der linken Seite der Grafik. Die Skalierung bezieht sich auf die erste Datenreihe.

**Show Axis right:** Darstellung der Y-Achse an der rechten Seite der Grafik. Die Skalierung bezieht sich auf die zweite Datenreihe

**Show Legend:** die Positionierung der Legende

**Title:** Titel der Grafik
**Title Position:** Angabe der Position des Grafiktitels

####Names

**User defined names:** Nach Anhaken dieses Felds erscheinen gemäß der Anzahld Datenreihen weitere Felder.
Line xx: Hier kann eine Bezeichnung für die entsprechende Datenreihe eingegeben werden. Diese erscheint dann auch in der Legende.

####Colors

**predefined Background:** hier stehen verschiedene vordefinierte Hintergründe zur Verfügung. Wird die Option user defined ausgewählt, erscheint ein weiteres Feld, in dem die Hintergrundfarbe eingegeben werden kann.

**Palette:** hier stehen verschiedene vordefinierte Farbpaletten zur Darstellung der Datenpunkte zur Verfügung. Wird die Option user defined ausgewählt, erscheint für jede Datenreihe ein weiteres Feld, in dem die Farbe für den entsprechenden Datenpunkt eingegeben werden kann.

####Options

**Line thick:** Dicke der Linen

**Hover details:** Ist dieser Punkt angehakt, werden die Daten der Messpunkte angezeigt, wenn man mit der Maus über die Kurve geht.

**Time format:** Hier kann das Format des Timestamps angegeben werden. Default ist das Format des Betriebssystems.
Smoothing: Angabe, ob die Kurve über mehrere Punkte geglättet werde soll. Je höher der Wert, desto „runder“ wird die Kurve.

**Interpolation:** Art der Berechnung der Kurve zwischen zwei Punkten

**preview:** erzeugt zwei Buttons an der Zeitachse, mit der der Zeitbereich eingegrenzt, bzw. gezoomt werden kann

**After comma:**  gibt die Genauigkeit der Datenpunkte mit der Anzahl der Dezimalstellen an.

Anhand der gemachten Einstellungen wird eine Grafik erstellt. Gleichzeitig wird ein Link mit allen Parametern erstellt, den man durch Anklicken des Buttons `open` im Browser öffnet.
![ioBroker Adapter rickshaw02](https://github.com/Homoran/ioBroker_Wiki/blob/master/ioBroker_Adapter_rickshaw05.jpg)

Wenn man diese Seite bookmarked kann man jederzeit diese Darstellung mit aktuellen Daten aufrufen.