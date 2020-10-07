On this page we will show how to install and setup an ioBroker development environment. WebStorm is used for the main development, maybe Nodeclipse is an alternative IDE. This documentation is like a "cook book" but without explanation about Javascript, NodeJS, HTML5 etc. 

Feel free to extend the following information.


### Download and install WebStorm on Ubuntu (>= 17.04)

Install WebStorm from the Ubuntu Software Store Applikation or any other prefered Web Editor.

**Install NodeJS:**

1. sudo apt install nodejs (don't do a "sudo apt-get install node" because node is not nodejs)

**Install NPM:**

1. sudo apt install npm

**Install curl:**

1. sudo apt install curl


### Download of the newest ioBroker Sources and import into a WebStorm Project

1. Open a terminal and go to the /opt directory.
1. Create a new directory with "mkdir iobroker" and then execute "cd iobroker" (Change the folder permissions if needed)
1. Install iobroker with "curl -sL https://iobroker.net/install.sh | bash -"
1. Open your Browser with "http://localhost:8081" you should see the ioBroker welcome screen.
![](https://github.com/sthufnagl/iobrokerWiki/blob/master/images/WelcomeScreen.png)
1. Go to the terminal window and type "ctrl + c" to interupt iobroker


### Config WebStorm to run and debug the ioBroker

1. Open WebStorm with "./webstorm.sh" 
1. Click File->"New Project"
1. Select a Node.js Project - Location is /opt/iobroker/ (node interpreter and Package manager should be correct)
1. Your new WebStorm- project should look like this...
1. ![test](https://github.com/sthufnagl/iobrokerWiki/blob/master/images/NewProject01.png)



**Create the "Run Configuration" ioBroker**

Go to Run->"Edit Configuration..."
![](https://github.com/sthufnagl/iobrokerWiki/blob/master/images/RC01.png)
Select the "+" and add a NodeJS Config like on the picture below...
![](https://github.com/sthufnagl/iobrokerWiki/blob/master/images/RunConfigIoBroker.png)



### How to start ioBroker from WebStorm

1. Start ioBroker with selecting...
1. ![](https://github.com/sthufnagl/iobrokerWiki/blob/master/images/RunIobroker01.png)
1. You may ask yourself how to stop ioBroker? Open a Terminal inside WebStorm and type ...
1. ![](https://github.com/sthufnagl/iobrokerWiki/blob/master/images/TerminalRun01.png)





### How to debug an ioBroker Adapter 

In this chapter we will see how to debug a ioBroker Adapter like "iobroker.hmm".
First start ioBroker like mentioned before, please don't use the "debug mode". Use for ioBroker only the "run mode".
Install an Adapter like ioBroker.hmm from the commandline like this 
![](https://github.com/sthufnagl/iobrokerWiki/blob/master/images/CLIinstallHMM01.png)
Configure the WebStorm "Debug settings" ...
![](https://github.com/sthufnagl/iobrokerWiki/blob/master/images/DebugSettingsHMM01.png)
Goto to the ioBroker Webpage http://localhost:8081 and install the iobroker.hmm Adapter:
![](https://github.com/sthufnagl/iobrokerWiki/blob/master/images/InstallHMMfromWeb01.png)
After installing the adapter we have to disable the adapter instance...
![](https://github.com/sthufnagl/iobrokerWiki/blob/master/images/DisableHMMWeb011.png)
...next
![](https://github.com/sthufnagl/iobrokerWiki/blob/master/images/DisableHMMWeb01.png)
...at the end you should see this result:
![](https://github.com/sthufnagl/iobrokerWiki/blob/master/images/DisableHMMWeb02.png)

Now back to WebStorm let us open the hmm.js file and set a breakpoint like this one:
![](https://github.com/sthufnagl/iobrokerWiki/blob/master/images/WebstormBreakpointsHMM01.png)

Start bebugging the iobroker.hmm adapter:
![](https://github.com/sthufnagl/iobrokerWiki/blob/master/images/WebstormDebugHMM01.png)

When you stop at the first breakpoint you can control the next steps with 1) resume the program 2) step over:
![](https://github.com/sthufnagl/iobrokerWiki/blob/master/images/DebugHMM02.png)






### How to create the first own Adapter like HMM (Homematic Manager Integration?)