<h2>Making Docker Changes persistent</h2>
As described <a href="http://www.heise.de/developer/artikel/Anwendungen-mit-Docker-transportabel-machen-2127220.html?artikelseite=2">here</a> (german) and <a href="http://stackoverflow.com/questions/23735149/docker-image-vs-container">here</a> (english) you can't change the Docker Image, all changes take place in the Docker Container. It means when you restart the Docker Image everything is as before. Maybe you want this behaviour, because you want to restart with a clean Testenvironmet. If not, you need to transfer the actual Container to a new Docker Image.
<ul>
	<li>Type "docker ps" or "docker ps -a" to get the Docker Container ID like e267be9507c3</li>
	<li>Create a new Image with "docker commit e267be9507c3 steve/rtc:502"</li>
	<li>When you try to start the new Image with "docker run -it -p 9443:9443 steve/rtc" you get a message "Error: image steve/rtc:latest not found", because there is no lable "latest". Solution...put the label "502" at the end like "docker run -it -p 9443:9443 steve/rtc:502"</li>
</ul>
<h3>Moving a Docker Image</h3>
I moved (with the help of a USB Stick) the resulting Docker Container (1 GB) from one PC to another Linux PC and use it without problem.
C1 with Docker 1.0.1
<ul>
	<li>docker save steve/rtc &gt;  '/media/steve/CORSAIR/stevetc.tar'</li>
</ul>
PC2 with Docker 1.4.1
<ul>
	<li>docker load &lt; '/media/steve/CORSAIR/stevetc.tar'</li>
</ul>