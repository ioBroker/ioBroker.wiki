# Console commands for ioBroker
There is a possibility to do some operations like start, stop or update over console (windows and linux). Here is the description of them. 

Note: all commands that start with ```iobroker``` can be called from any directory where iobroker command is available. ```npm install``` command must be called from ioBroker root directory.

Following commands are possible:

- npm install iorboker.adapterName
- iobroker start
- iobroker stop
- iobroker restart
- iobroker start adapterName.instance
- iobroker stop adapterName.instance
- iobroker restart adapterName.instance
- iobroker add adapterName [--enabled] [--host \<host\>] [--port \<port\>]
- iobroker install adapterName 
- iobroker setup
- iobroker setup custom
- iobroker setup first
- iobroker del adapterName 
- iobroker del adapterName.instance
- iobroker update \[repository url\]
- iobroker upgrade \[repository url\]
- iobroker upgrade self \[repository url\]
- iobroker upgrade adapterName \[repository url\]
- iobroker object get objectId
- iobroker state get objectId
- iobroker state getplain objectId
- iobroker state set objectId newValue
- iobroker state setplain objectId newValue
- iobroker setup
- iobroker clean
- iobroker backup
- iobroker restore \<backup name or path\>

***

## npm install iorboker.adapterName
This command must be called from root directory of ioBroker (Normally ```/opt/iobroker``` or ```C:\Program Files\ioBroker```). It uses the npm manager to install or update given adapter or js-controller. It works always, even if the "admin" or "js-controller" have the problems.

Usage examples:

- ```npm install iobroker.admin``` - update or install "admin" adapter
- ```npm install iobroker.js-controller``` - update or install js-controller itself
- ```npm install https://github.com/husky-koglhof/ioBroker.hmm/tarball/master/``` - install adapter direct from github or from some other place. It must be a ZIP or GZ package and must content package.json.

If the adapter was installed, after call of ```npm install ..``` the restart of specified adapter or whole js-controller should be done so the changes will be active. 

This can be done with ```iobroker restart adapterName``` or just ```iobroker restart```. See [here](#restart) for details.

***Note:*** only packages with name **ioBroker.zzz** can be so installed.

##iobroker start
Starts the iobroker as a daemon. If the ioBroker yet started you will get the warning:

```ioBroker controller daemon already running. PID: xx```

***Note for Windows:*** normally the ioBroker under Windows is started as service. This command will start second instance of ioBroker and this will lead to conflict. Use ```serviceIoBroker.bat start``` from ioBroker directory instead of ```iobroker start``` command. You should have administrator rights to startthe service.

##iobroker stop
Stops the iobroker if it runs as a daemon. If the ioBroker not started you will get the warning:

```ioBroker controller daemon is not running```

***Note for Windows:*** normally the ioBroker under Windows is started as service. This command will have no effect. Use ```serviceIoBroker.bat stop``` from ioBroker directory instead of ```iobroker stop``` command. You should have administrator rights to stop the service.

## iobroker restart
Just the stop and start commands together. See above.

## iobroker start adapterName.instance
You can start the specified adapter from console. It will automatically enabled and started.

If adapter was started it will be restarted.

You can control in "admin" that adapter instance is now enabled. 

Usage:

- ```iobroker start email``` - enables and starts adapter ioBroker.email

##iobroker stop adapterName.instance
You can stop the specified adapter from console. It will disabled and stopped. It will not be restarted automatically later.

You can control in "admin" that adapter instance is now disabled.

Usage:

- ```iobroker stop email``` - enables and starts adapter ioBroker.email

##iobroker restart adapterName.instance
Just restarts the specified adapter. If it was disabled it will be enabled.

## iobroker add adapterName [--enabled] [--host \<host\>] [--port \<port\>]
Installs if not installed and creates the instance of specified adapter. If instance of adapter yet exists the next instance number will be used.

There are some additional parameters:

- enabled: Adapter instance will be automatically enabled after creation, elsewise the adapter predefined value will be use for that. 
- host: Host name where the adapter instance must be created. You can get the list of host with ```iobroker list hosts``` command.(Not yet implemented)
- port: if adapter has settings native.port it will be set to desired value after installation.

Usage:
- ```iobroker add dwd``` - Install and create instance of dwd adapter. 
- ```iobroker add admin --enabled --port 80``` - Create second (normally) instance of admin adapter on port 80 and enable it.

If this command does not work, you can always use ```npm install iobroker.adapterName``` command to force the update or install. No instance will be created, you should call ```iobroker add iobroker.adapterName``` command after that one more time.

## iobroker install adapterName 

