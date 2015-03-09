![ioBroker Adapter Sayit](https://github.com/Homoran/ioBroker_Wiki/blob/master/ioBroker_Adapter_Sayit01.jpg)

Der SayIt Adapter kann Text in Sprache konvertieren und auf einigen Geräten abspielen:

**Browser:** Der Text wird von dem Browser abgespielt, auf dem .vis geöffnet ist. Dies geht mit nahezu allen Desktop-Browsern und einigen mobilen Browsern.

**Home24- MediaPlayer (Link):** Der Text wird an ein Android-Gerät geschickt, auf dem der Home24 Mediaplayer installiert ist und dort abgespielt. Dabei wird die Android TTS Engine benutzt. Der port Kann nicht geändert werden und ist fest auf 50000 eingestellt.

**Home24 - MediaPlayer and FTP Server (Link):** Der Text wird an ein Android-Gerät geschickt, auf dem der Home24 Mediaplayer installiert ist und dort abgespielt. Dafür wird die Google text to speech engine benutzt. Das erzeugte mp3 file wird mittels FTP auf das Android-Gerät kopiertund mit dem Home24 – MediaPlayer abgespielt. Beide Apps müssen das selbe home Verzeichnis (z.B. das root directory der \"sd card\") haben.

**System:**  Der Text wird von dem Betriebssystem, auf dem der SayIt-Adapter läuft abgespielt. Folgende Betriebssysteme werden unterstützt: Windows, linux, Mac OSx.

**Windows engine:** Der Text wird von windows, auf dem der Sayit-Adapter läuft abgespielt. Dafür wird die Winndows text to speech engine benutzt, die durch den Anwender konfiguriert werden muss. Setup-Hinweise gibt es hier.

**Sonos:** spielt den Text auf einem Sonos-Gerät ab.


###Konfiguration:
je nach ausgewähltem Gerät erscheinen unterschiedliche Konfigurationsmöglichkeiten:
![ioBroker Adapter Sayit konfig](https://github.com/Homoran/ioBroker_Wiki/blob/master/ioBroker_Adapter_Sayit02.jpg)
###Bedienung: