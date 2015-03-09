Der dwd-Adapter lädt Wetterwarnungen vom Server des Deutschen Wetterdiensts herunter und schreibt sie in Datenpunkte. Diese enthalten die Intensität, die Dauer und den Text der Wetterwarnung.

Um den Adapter nutzen zu können benötigt man ein kostenloses Benutzerkonto für die Grundversorgung beim DWD über ftp. Dieses erhält man [hier](http://www.dwd.de/bvbw/appmanager/bvbw/dwdwwwDesktop?_nfpb=true&_pageLabel=dwdwww_wetter_warnungen&T174800148261285830600274gsbDocumentPath=Navigation/Oeffentlichkeit/Homepage/Wetter__Ihre__Website/ftp-Zugriff__node.html?__nnn=true&_state=maximized&_windowLabel=T174800148261285830600274).

Die Zugangsdaten erhält man dann per eMail. Aus Sicherheitsgründen wird der Zugang aber erst nach einer Stunde freigeschaltet.

### Konfiguration:

![ioBroker Adapter DWD konfig](https://github.com/Homoran/ioBroker_Wiki/blob/master/ioBroker_Adapter_DWD_Konfig.jpg)
Die Zugangsdaten (Benutzer, Passwort), die man nach der Anmeldung beim DWD erhalten hat, werden hier eingegeben.
Um eine regionale Vorhersage zu bekommen gibt man noch Bundesland aus dem pulldown-Menü sowie das Autokennzeichen des Kreises oder der Stadt ein.
Die Daten im Konfigurationsfenster speichern und das Fenster schließen.

In der Liste die Zeile mit dem DWD-Adapter doppelklicken, dort wo bisher false stand einen Haken in die Checkbox setzen und mit Enter bestätigen. 
![ioBroker Adapter DWD](https://github.com/Homoran/ioBroker_Wiki/blob/master/ioBroker_DWD.jpg)
Dann noch die Zeitplanung einstellen. Diese wird im Format eines Cronjobs angegeben, so bedeutet z.B.: `0,15,30,45 ****`, dass zu jeder Stunde hh:00; hh:15; hh:30; und hh:45 die Daten abgerufen werden.

### Bedienung: 
eine manuelle Bedienung des Adapters findet nicht statt. Anhand des Zeitschemas werden die Daten über ftp vom Server des DWD heruntergeladen und in die Datenpunkte geschrieben.

Anmeldung zur Grundversorgung des DWD, freier Direktzugriff
Zur Anmeldung beim DWD zur Datenbank geht es [hier](http://www.dwd.de/bvbw/appmanager/bvbw/dwdwwwDesktop?_nfpb=true&_pageLabel=dwdwww_wetter_warnungen&T174800148261285830600274gsbDocumentPath=Navigation/Oeffentlichkeit/Homepage/Wetter__Ihre__Website/ftp-Zugriff__node.html?__nnn=true&_state=maximized&_windowLabel=T174800148261285830600274)