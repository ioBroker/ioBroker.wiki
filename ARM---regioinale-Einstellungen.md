## Anpassen der Konsole an regionale Einstellungen
(Unter Raspbian werden die folgenden Einstellungen mit dem Programm raspi-config unter dem Menüpunkt „Internationalisation Options“ interaktiv vorgenommen)

Nach einer neuen Installation des Betriebssystems glaubt der Einplatinencomputer noch, dass wir mit einer amerikanischen Tastatur arbeiten. Daher muss statt y ein z eingegeben werden, für „-“ und „/“ die Zahlentastatur verwenden. Die Zehnertastatur ist jedoch standardmäßig deaktiviert und muss mit der NUM-LOCK Taste erst aktiviert werden.

Der Unterstrich „_“ befindet sich über P und Ü und wird mit SHIFT-ß eingegeben. 

Die Spracheinstellungen werden auf deutsch umgestellt mit:

`dpkg-reconfigure locales`

und die Standardeinstellung ändern. Ich nehme immer de-de UTF8

Anschließend noch das Tastaturlayout auf deutsch umstellen mit:

apt-get install keyboard-configuration


Als letztes noch die Zeitzone mit:

`dpkg-reconfigure tzdata`

_Europe – Berlin_

`Nun wiederum das unvermeidliche `reboot.