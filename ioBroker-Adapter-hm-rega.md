### Konfiguration:
![ioBroker Adapter hm-rega konfig](https://github.com/Homoran/ioBroker_Wiki/blob/master/ioBroker_hm_rega20150114.jpg)
**Zuerst muss mindestens ein hm-rpc Adapter konfiguriert werden und aktiv sein!**
**Mit der Installation von hm-rega wird auch ein hm-rpc installiert**

**HomeMatic CCU Adress:** Hier wird die IP-Adresse der CCU aus einem pulldowan-Menü ausgewählt, deren Daten in ioBroker übernommen werden sollen. Die verfügbaren IP-Adressen entsprechen den bisher konfigurierten hm-rpc Adaptern

**rfd:** Aktiviert die Übernahme der Daten des CCU-Funkdienstes (unter Angabe der entsprechenden hm-rpc Instanz)

**hs485d (Wired):** Aktiviert die Übernahme der Daten des CCU-wired Dienstes (unter Angabe der entsprechenden hm-rpc Instanz)

**CuxD:** Aktiviert die Übernahme der Daten des CuxD Dienstes (unter Angabe der entsprechenden hm-rpc Instanz)

**Polling interval:** Abstand in Sekunden in der die Daten von der CCU geladen werden sollen

**Polling trigger:**  Virtuelle Taste der CCU, die bei Aktivierung eine Datenabfrage auslöst

**Sync variables:** Aktiviert die Übernahme der Systemvariablen von der CCU

**Sync programs:** Aktiviert die Übernahme der Programmbezeichnungen von der CCU

**Sync names:** Aktiviert die Übernahme der Klartextnamen der Datenpunkte von der CCU

**Sync favorites:** Aktiviert die Übernahme der Favoriten und einer Auflistung derselben

**Sync rooms:** Aktiviert die Übernahme der Räume und einer Auflistung derselben

**Sync functions:** Aktiviert die Übernahme der Gewerke und einer Auflistung derselben


### Bedienung:
eine manuelle Bedienung des Adapters findet nicht statt. Gemäß dem init-Intervall wird die CCU zyklisch abgefragt und die aktuellen Werte in die Datenpunkte geschrieben.