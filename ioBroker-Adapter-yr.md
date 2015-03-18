##yr

Der yr-Adapter lädt Wettervorhersagen vom Server des norwegischen Anbieters yr herunter und schreibt sie in Datenpunkte. Diese enthalten die wichtigsten Daten für den aktuellen und die folgenden 2 Tage.

###Konfiguration:

![ioBroker Adapter Yr konfig](/Homoran/ioBroker_Wiki/blob/master/ioBroker_adapter_yr_konfig01.jpg)

**Ort:** Hier werden die ersten Buchstaben des gewünschten Ortes eingegeben, bis der gewünschte Ort in der Auswahlliste auftaucht. Diesen dann anklicken.

Es ist auch die deutsche Schreibweise möglich. Sollte der gewünschte Ort dann nicht auftauchen, bitte mit englischer Schreibweise versuchen.

**Sprache:** Hier die Sprache eingeben, in der das widget erscheinen soll.

Mit Speichern und Schließen die Konfiguration abschließen

In der Liste die Zeile mit dem yr-Adapter das Edit-Icon (Bleistift) anklicken, die Checkbox unter „aktiviert“ anhaken. Dann noch die Zeitplanung einstellen. Diese wird im Format eines Cronjobs angegeben, so bedeutet z.B.: 0,15,30,45 ****, dass zu jeder Stunde hh:00; hh:15; hh:30; und hh:45 die Daten abgerufen werden. Anschließend mit dem Haken-Icon bestätigen. 

###Bedienung: 
eine manuelle Bedienung des Adapters findet nicht statt. Anhand des Zeitschemas werden die Daten vom yr-Server heruntergeladen und in die Datenpunkte geschrieben.

Eine Darstellung in ioBroker.vis erfolgt mit weather-adapter - yr.no Weather