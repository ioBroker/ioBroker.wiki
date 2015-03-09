Der rpc-Adapter ist die Grundlage um Daten der CCU-Interfaceprozesse (BidCos, Homegear und CuxD) in ioBroker zu übernehmen. Er übernimmt diese Daten mittels XML-RPC oder BIN-RPC
### Konfiguration:
![ioBroker Adapter hm-rpc konfig](https://github.com/Homoran/ioBroker_Wiki/blob/master/ioBroker_hm_rpc20150114.jpg)
**HomeMatic Adresse:** Hier wird die IP-Adresse der CCU eingegeben, deren Daten in ioBroker übernommen werden sollen. Es können mit mehreren Instanzen des Adapters auch mehrere CCU eingebunden werden. Das Format dieser Adresse muss 192.168.xxx.yyy sein

**Adapter-Adresse:** Hier wird die IP-Adresse des Servers, auf dem ioBroker läuft eingegeben. Es stehen verschiedene Möglichkeiten mit ipv4 und ipv6 über das pulldown-Menü zur Verfügung. Standard ist ipv4 0.0.0.0; allerdings muss hier eine von außen erreichbare Adresse wie 192.168.xxx.yyy eingegeben werden.

**Daemon:** Der zu überwachende Daemon

**HomeMatic Port:** Der Port in der CCU über den die Daten abgerufen werden können. Standasrd ist 2001

**Protokoll:** Das Protokoll über das die Daten aus der CCU abgefragt werden sollen.

**Init:** 

**Check init: **

**Check init interval:** Zeitabstand der Datenabfrage in Sekunden (?)

**Check init trigger:** Virtuelle Taste der CCU, die bei Aktivierung eine datenabfrage auslöst (?)


###Bedienung:
eine manuelle Bedienung des Adapters findet nicht statt. Gemäß dem init-Intervall wird die CCU zyklisch abgefragt und die aktuellen Werte in die Datenpunkte geschrieben.
