Der ping-Adapter führt in regelmäßigen Abständen einen Ping-Befehl zu den dort aufgeführten IP-Adressen aus.
Die Antwort wird in jeweils einem Datenpunkt gespeichert

### Konfiguration:
![ioBroker Adapter ping](https://github.com/Homoran/ioBroker_Wiki/blob/master/ioBroker_Adapter_ping_Konfig.jpg)
Das Ping-Intervall ist die Zeit, in welchen Abständen die Ping-Abfrage gestartet werden soll. Der Mindestabstand ist 5msec je konfigurierter IP-Adresse.

Mit dem (+) in der unteren rechten Ecke können weitere devices hinzugefügt werden. In der neuen Zeile werden dann der Name für das Gerät, die Ip-Adresse und der Raum angegeben.

Das Ganze wird mit Anklicken des Hakens bestätigt, und die Konfiguration mit „Speichern“ gesichert.

Das Konfigurationsfenster kann dann geschlossen werden.

### Bedienung:
eine manuelle Bedienung des Adapters findet nicht statt. Gemäß dem Ping-Intervall werden die konfigurierten Geräte zyklisch abgefragt und der aktuelle Zustand in die Datenpunkte geschrieben.