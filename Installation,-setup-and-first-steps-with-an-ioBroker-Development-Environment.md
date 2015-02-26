On this page we will show how to install and setup an ioBroker development environment. Webstorm is used for the main development, maybe Nodeclipse is an alternative IDE. This documentation is like a "cook book" but without explanation about Javascript, NodeJS, HTML5 etc. 

Feel free to extend the following information.


### Download and install Webstorm on Ubuntu 14.04

Goto the the Webpage from [Jetbrains](https://www.jetbrains.com/webstorm/download/) and download Webstorm for your OS. We will focus on Ubuntu 14.04.
Go to the download directory and move the file to /opt directory with "mv WebStorm-9.0.3.tar.gz /opt/". Unzip/untar it "tar xvzf WebStorm-9.0.3.tar.gz. Open the  "WebStorm-139.1112/bin" and type "./webstorm.sh". Maybe you have to install the Java JDK...

**Install Java JDK:**

1. sudo apt-add-repository ppa:webupd8team/java
1. sudo apt-get update
1. sudo apt-get install oracle-java8-installer


**Install NodeJS:**

1. sudo apt-get install nodejs (don't do a "sudo apt-get install node" because node is not nodejs)
1. Create an alias "node" with the help of "sudo ln -s /usr/bin/nodejs /usr/bin/node"


**Install NPM:**

1. sudo apt-get install npm




### Download of the newest ioBroker Sources and import into a Webstorm Project

1. Open a terminal and go to the /opt directory.
1. Create a new directory with "mkdir iobroker" and then call "cd iobroker"
1. Install iobroker with "npm install iobroker.js-controller"
1. Test it with "cd  node_modules/iobroker.js-controller/" and type "chmod +x iobroker" and later "node controller.js"
1. Open your Browser with "http://localhost:8081" you should see the ioBroker welcome screen.
1. ![](https://github.com/sthufnagl/iobrokerWiki/blob/master/images/WelcomeScreen.png)
1. Go to the terminal window and type "ctrl + c" to interupt iobroker



### Config Webstorm to run and debug the ioBroker

1. Open Webstorm with "./webstorm.sh" 
1. Click File->"New Project from existing files..."
1. Select the following...
1. ![](https://github.com/sthufnagl/iobrokerWiki/blob/master/images/CreateNewProject01.png)
1. Choose your ioBroker directory...(right mouse click on directory to set the project root)
1. ![](https://github.com/sthufnagl/iobrokerWiki/blob/master/images/CNP03.png)
1. Your new Webstorm- project should look like this...
1. ![test](https://github.com/sthufnagl/iobrokerWiki/blob/master/images/NewProject01.png)



**Create the "Run Configuration" ioBroker**

Go to Run->"Edit Configuration..."
![](https://github.com/sthufnagl/iobrokerWiki/blob/master/images/RC01.png)
Select the "+" and add a NodeJS Config like on the picture below...
![](https://github.com/sthufnagl/iobrokerWiki/blob/master/images/RunConfigIoBroker.png)



### How to start ioBroker from Webstorm

1. Start ioBroker with selecting...
1. ![](https://github.com/sthufnagl/iobrokerWiki/blob/master/images/RunIobroker01.png)
1. You may ask yourself how to stop ioBroker? Open a Terminal inside Webstorm and type ...
1. ![](https://github.com/sthufnagl/iobrokerWiki/blob/master/images/TerminalRun01.png)





### How to debug ioBroker from Webstorm


### How to debug ioBroker Adapter from Webstorm.


### How to create the first own Adapter like HMM (Homematic Manager Integration?)