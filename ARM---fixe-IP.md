## Wenn das Netzwerk mit statischen IPs konfiguriert ist

Das wichtigste bei statischen IPs ist das Einstellen der Netzwerkparameter. Dazu rufen wir mit dem Befehl:

`nano /etc/network/interfaces`

die entsprechende Datei auf. 
Diese sieht in etwa so aus:
* # interfaces(5) file used by ifup(8) and ifdown(8)
* auto lo
* iface lo inet loopback
* auto eth0
* allow-hotplug eth0
* iface eth0 inet static
* address 192.168.1.234
* netmask 255.255.255.0
* gateway 192.168.1.1
* dns-nameservers 192.168.1.1 8.8.8.8


* \#        hwaddress ether 00:01:43:a0:5e:06 # if you want to set MAC manually
* \#        pre-up /sbin/ifconfig eth0 mtu 3838 # setting MTU for DHCP, static just: mtu 3838
* \#auto wlan0
* \#allow-hotplug wlan0
* \#iface wlan0 inet dhcp
* \#    wpa-ssid SSID 
* \#    wpa-psk xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
* \# to generate proper encrypted key: wpa_passphrase yourSSID yourpassword


Im ersten Block steht in der 5. Zeile jedoch standardmäßig als letztes dhcp. Bei statischen IP müssen wir dies in static ändern, sowie die übrigen Netzwerkparameter für den Einplatinencomputer eingeben.

Dazu müssen die folgenden Zeilen 7-10 (natürlich an das eigenen Netzwerk angepasst) hinzugefügt werden.  
Der zweite Block ist hier auskommentiert. Wer das integrierte WLAN nutzen will muss hier entsprechend ändern.

Die Konfiguration wird gesichert mit CTRL-O und der Editor verlassen mit CTRL-X

Obwohl wir hier schon die DNS-Adressen eingeben müssen wir sie noch einmal ändern und zwar mit:

`nano /etc/resolv.conf`

hier steht ggf. eine falsche IP. Diese muss gegen die IP des Routers ausgetauscht werden.

Damit wären die Netzwerkparameter eingestellt, und der Einplatinencomputer wird mit dem Befehl `reboot` neu gestartet, damit diese Parameter wirksam werden.

Da jetzt das Netzwerk konfiguriert wird können alle weiteren Schritte auch über einen SSH-Zugang, z.B. [puTTY](http://www.chip.de/downloads/PuTTY_12997392.html) bearbeitet werden.

Das hat den Vorteil, dass man die Befehle aus diesem Tutorial kopieren kann und nicht neu eingeben muss.