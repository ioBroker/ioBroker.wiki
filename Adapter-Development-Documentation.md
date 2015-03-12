# Guide for adapter developers (javascript/NodeJS)

## Data structure - Objects and states

Adapter in ioBroker is independent process, that read and writes objects and states in central data storage.
Data storage can be represented as database(redis/couchDB) or just text file, but the connection way is always the same - via API. That means, the developer should not care about what the database it is and how the data will be stored and delivered there.

There are two types of data in the storage:

- Objects
- States

Objects are static description of some data point. States are the dynamic values of data points. So normally for every state there is a object with description. (But not vice versa).

Objects additionally describes 
- configuration of hosts, 
- description of adapters, 
- configuration of adapter instances, 
- content of configuration HTML files, 
- content of WEB files, 
- enumerations, 
- users
- hierarchies of states (channels and devices)

You can explore the objects in admin adapter on the "Objects"-tab. 

The states can be found on "States"-tab.

The name of object consists of different parts. Every part is divided by "." from each other. 
There is a system objects (name starts with _ or "system.") and adapter objects (name starts with _adapterName_).

**Note:** here and forth **adapterName** is the name of adapter that developer wants to create.

The states can be grouped in channels and the channels in devices. Here is a example of Homematic groups and channels:

- hm-rpc.0.IEQ1234567 - device
  - hm-rpc.0.IEQ1234567.0 - channel
    - hm-rpc.0.IEQ1234567.0.INFO - state
    - hm-rpc.0.IEQ1234567.0.RSSI - state
  - hm-rpc.0.IEQ1234567.0 - channel
    - hm-rpc.0.IEQ1234567.0.STATE - state
    - hm-rpc.0.IEQ1234567.0.BATTERY - state

The state ID must always start with channel name and channel name with device name. E.g. in the state name **hm-rpc.0.IEQ1234567.0.INFO** - **hm-rpc.0.IEQ1234567.0** is channel name and **hm-rpc.0.IEQ1234567** is device name.

It is used by build the coordination of device, channels and states in hierarchy.

**Note:** If adapter is not so complex, the devices and even channels can be omitted. 

**Adapter** is just the package of files and placed in _node_modules_ directory. 
For every adapter can be found the description of this adapter in object "_system.adapter.adapterName_". It is just the fields "common" and "native" from the io-package.json file. This entry is created automatically when _iobroker install adapterName_ or _iobroker add adapterName_ called. If the adapter was installed with _npm install iobroker.adapterName_ no entry will be created till first instance creation. But it is not so important. The required for "updates" information will be read from _io-package.json_ directly.
Full list of common settings for adapter can be found [here](https://github.com/ioBroker/ioBroker/blob/master/doc/SCHEMA.md#adapter)

**Instance** is an instance of adapter. Depends on type of adapter it can be created more than one instances, but for some adapters there is no use to create more, e.g. vis or rickshaw and the instances of them can be created only once. This behavior is controlled by flags in _io-package.json_. 

For every created instance can be found the configuration object in the data storage under "_system.adapter.adapterName.X_" ID, where X is the adapter instance number. It contains the settings for this instance of the adapter. Normally it consist of "common" and "native" settings. Common settings are:

- enabled: true/false;
- host: host name where this instance must run;
- mode: none, daemon, subscribe, schedule, once;

Description can be found [here](https://github.com/ioBroker/ioBroker/blob/master/doc/SCHEMA.md#instance)

"Native" settings consist of **specific** configuration for this adapter, e.g.: IP address of device, device settings and so on.

**Note:** Instances can run on different hosts (in multi-hosts systems) and the adapters can have different version on different hosts.

All adapter instance object IDs starts with _adapterName.X_, where X is number of adapter instance.

Objects have different [types](https://github.com/ioBroker/ioBroker/blob/master/doc/SCHEMA.md#object-types) for different purposes.

For every adapter (not the instance) following objects will be created automatically:

- system.adapter.adapterName: Description of adapter (like name, version number, ...)
- adapterName: Object that consists of HTML/JS/CSS files from "www" directory of adapter. This object wil lbe created only if "www" directory is found in adapter package.
- adapterName.admin: Object that consists of HTML/JS/CSS files from "admin" directory of adapter package.


For every adapter instance X following objects will be created automatically:

- system.adapter.adapterName.X: configuration of adapter instance
- system.adapter.adapterName.X.alive: indication if instance alive (send messages every 30 seconds)
- system.adapter.adapterName.X.connected: indication if instance is connected to data storage, because it can be connected, but because of deadlock can not send alive messages.
- system.adapter.adapterName.X.memHeapTotal: memory usage
- system.adapter.adapterName.X.memHeapUsed: memory usage
- system.adapter.adapterName.X.memRss: memory usage
- system.adapter.adapterName.X.uptime: How many seconds adapter runs.

Explanation of memory states can be found [here](http://stackoverflow.com/questions/12023359/what-do-the-return-values-of-node-js-process-memoryusage-stand-for).

If adapter has mode 'none', then alive, uptime, ... objects will not be created.

## Directory structure of adapter
Adapter package must have some mandatory directories and files:

- admin (mandatory directory)
    - index.html
    - xxx.png - optional, better if it has name adapterName.png (any image formats are supported: jpeg, jpg, svg, bmp, ...)
- www - (optional directory)
- lib - (mandatory directory, because of utils.js)
  - utils.js
- package.json - mandatory
- io-package.json - mandatory
- main.js - mandatory (can be adapterName.js)

**Note**: lib/utils.js is common for all adapters file and used to detect the position of js-controller and accordingly path to iobroker.js-controller/lib/adapter.js. Most actual utils.js can be downloaded [here](https://github.com/ioBroker/ioBroker.build/blob/master/adapters/utils.js). _Do not change this file._

## File naming
Adapter must must follow some naming convention to be accepted and started by ioBroker controller.

1. On github (or somewhere else) it must have name _io**B**roker.adapterName_. 
2. If the adapter will be available on npm it must have name _io**b**roker.adapterName_, because npm doe snot allow capital letters in package names. It can be defined in in _package.json_
3. GUI html file for configuration of adapter must have name admin/index.html. It can be more files in the "admin" directory, but index.html must exist.
3. The start file of adapter must have name _main.js_ or _adapterName.js_.  
4. Name of adapter must be unique, lowercase, with no special characters and without spaces. "-", "_" are allowed in the name of adapter.

## Structure of io-package.json
io-package.json is used by js-controller to show information about adapter and to know how to treat it.
Complete description of all fields in common part can be found [here](https://github.com/ioBroker/ioBroker/blob/master/doc/SCHEMA.md#adapter)

io-package.json will be read by "admin" to find out the online version of adapter.

### Common fields
Most important fields in **common** are:

- name: mandatory. Name of adapter without "ioBroker.", like adapterName and not "ioBroker.adapterName"
- version: mandatory. Must be same as in package.json.
- title: mandatory. Short name of adapter, like "Adapter name"
- desc: mandatory. Description of adapter. It can be a string like, "This adapter do this and that" or can be an object like: 

```
{
   "en": "This adapter do this and that",
   "de": "Dieser Aadpter mach das und jenes",
   "ru": "Этот драйвер делает то и это"
}
```
If no entry exist for current language the description in English will be shown.

- platform: mandatory. Actual only "Javascript/Node.js" is supported.
- mode: mandatory. Mode how the adapter must be started.
- enabled: optional. It can be defined to true so the instance will be activated after addition.
- license": license name under what the adapter is licensed;
- loglevel": initial log level that will be set after creation of instance. Can be "debug", "info", "warn" or "error"
- readme": link to readme page in internet. Used by admin adapter to show the link if "?" button clicked.
- icon": icon name (not the path) of adapter icon. This icon must be in admin directory of adapter.
- extIcon: icon path in internet to show the icon for adapter if the adapter is not yet installed.
- keywords: key words as array to enable search in admin adapter.
- localLink: link to adapter "www" files (or adapter server). "http://192.168.0.100"
- type: following types are possible: hardware, social, storage, visual, api, scripting, weather, other, connection.

**Note:** localLink can have special keys, that will be replaced by real values. 

- %ip%: will be replaced with IP address defined in first "web" instance.
- %field%, where field is attribute from "native" part of configuration of adapter instance. 

E.g. "http://%ip%:%port%" will be shown as "http://192.168.0.1:8080", where "192.168.0.1" is IP address from "web" adapter and 8080 is value from "system.adapter.adapterName.X => native.port".


### Object fields
objects - static objects for all instances of adapter (xxx.object)
By installation of adapter (not the instance creation) some predefined objects (normally that describe something) can be created automatically. These objects must not depend on some specific instance and are common for all instances of this adapter. For example [hm-rpc](https://github.com/ioBroker/ioBroker.hm-rpc/blob/master/io-package.json) adapter has the structure description of all HomeMatic devices. 

Additionally the new views can be defined. In SQL they are called ["stored procedure"](http://en.wikipedia.org/wiki/Stored_procedure) and in couchDB - [views](http://guide.couchdb.org/editions/1/en/views.html). 

**Note**: do not mix with "vis" views.

For view definitions the javascript language is used. Here is the sample:
```
{
	"_id": "_design/hm-rpc",
	"language": "javascript",
	"views": {
		"listDevices": {
			"map": "function(doc) {\n  if (doc._id.match(/^hm-rpc\\.[0-9]+\\.\\*?[A-Za-z0-9_-]+(\\.[0-9]+)?$/)) {\n   emit(doc._id, {ADDRESS:(doc.native?doc.native.ADDRESS:''),VERSION:(doc.native?doc.native.VERSION:'')});\n  }\n}"
		},
		"paramsetDescription": {
			"map": "function(doc) {\n  if (doc._id.match(/^hm-rpc\\.meta/) && doc.meta.type === 'paramsetDescription') {\n   emit(doc._id, doc);\n  }\n}"
		}
	}
}
```

Here are two views defined for hm-rpc adapter: "listDevices" and "paramsetDescription". They returns the set of filtered by view condition objects from data store. It can effective (if CouchDB used) request the specified list of objects.

To use view:

```
adapter.objects.getObjectView('hm-rpc', 'listDevices', 
     {startkey: 'hm-rpc.' + adapter.instance + '.', endkey: 'hm-rpc.' + adapter.instance + '.\u9999'}, 
     function (err, doc) {
	if (doc && doc.rows) {	
		for (var i = 0; i < doc.rows.length; i++) {
			 var id  = doc.rows[i].id;
			 var obj = doc.rows[i].value;
			 console.log('Found ' + id + ': ' + JSON.stringify(obj));
		}
                if (!doc.rows.length) console.log('No objects found.');
	} else {
		console.log('No objects found: ' + err);
	}
});
```

Usage of _startkey_ and _endkey_ can be found on the [same page](http://guide.couchdb.org/editions/1/en/views.html) too.

**Note:** usage of views is optional and demands from developer basic knowledge level about CouchDB.

### Instance object fields
Some specific objects or objects with type states can be defined in _instanceObjects_ of io-package.json.

For every created instance all entries from _instanceObjects_ field will be created.

For instance adapter _hm-rpc_ creates state "updated" for every instance to give a signal to other adapter, that some new devices are appeared in the data store and that they must be processed by hm-rega.
```
"instanceObjects": [
	{
		"_id": "updated",
		"type": "state",
		"common": {
			"name": "Some new devices added",
			"type": "bool",
			"read":  true,
			"write": true
		}
	}
]
```
There is no need to give the full path of object and it cannot be done, because adapter instance is unknown. You can use special word "%INSTANCE%" in _common.name_ to show the it in the name of object. For instance:

```
"name": "Some new devices added in hm-rpc.%INSTANCE%",
```

Will be expanded to 

```
"name": "Some new devices added in hm-rpc.0,
```

by creation of first instance.

## package.json
package.json is the npm packet standart description file and the full description can be found under [https://docs.npmjs.com/files/package.json](https://docs.npmjs.com/files/package.json).

Short structure of package.json:
```
{
  "name": "iobroker.adapterName",
  "version": "0.0.1",
  "description": "Adapter XXX",
  "author": "myName<myemail@mail.com>"
  "homepage": "https://github.com/yourgit/ioBroker.adapterName",
  "readme": "https://github.com/yourgit/ioBroker.adapterName/blob/master/README.md",
  "keywords": ["ioBroker", "adapterName"],
  "repository": {
    "type": "git",
    "url": "https://github.com/yourgit/ioBroker.adapterName"
  },
  "dependencies": {
      "myPacket1": "~0.3.1",
      "myPacket2": "~2.1.0"
  },
  "devDependencies": {
    "grunt": "~0.4.4",
    "grunt-replace": "~0.7.6",
    "grunt-contrib-jshint": "~0.10.0",
    "grunt-jscs": "~0.6.1",
    "grunt-http": "~1.4.1",
    "grunt-contrib-clean": "~0.5.0",
    "grunt-contrib-compress": "~0.8.0",
    "grunt-contrib-copy": "~0.5.0",
    "grunt-exec": "~0.4.5"
  },
  "bugs": {
    "url": "https://github.com/yourgit/ioBroker.adapterName/issues"
  },
  "main": "main.js",
  "license": "MIT"
}
```
- All fields are mandatory. devDependencies should be inside too to enable the grunt tasks.

### Deploying
- How to publish on npm (Create account, npm init, npm publish)
- Wait with the publish, till the version is really stable.
- You cannot publish twice the same version. Increase version number to publish the changes.

## How to create own adapter
Take example => rename all example into xxx in all files

## Structure of main.js
- var utils = require(__dirname + '/lib/utils'); // Get common adapter utils - mandatory
- var adapter = utils.adapter('example'); - mandatory
- var myPacket1= require('myPacket1'); // add own module 
- Most important events:
<pre><code>
adapter.on('objectChange', function (id, obj) {
    adapter.log.info('objectChange ' + id + ' ' + JSON.stringify(obj));
});
</code></pre>
<pre><code>
adapter.on('stateChange', function (id, state) {
    adapter.log.info('stateChange ' + id + ' ' + JSON.stringify(state));

    // you can use the ack flag to detect if state is desired or acknowledged
    if (!state.ack) {
        adapter.log.info('ack is not set!');
    }
});
</code></pre>

- Entry point. Make all initialisations in main, because befor "ready" there is no configuration.
<code><pre>
adapter.on('ready', function () {
    main();
});
</code></pre>
- Configuration can be read in adapter.config (it is equal to "naitve" of adapter)
- How to read state
- How to write state
- Difference between ack = true or false
- Structure of state (val, akc, ts, lc[, expire, from])
- Logging: console.log, adapter.log.[info, warn, error, debug] 

## Functions
setObject = function setObject(id, obj, callback)
extendObject = function extendObject(id, obj, callback)
setForeignObject = function setForeignObject(id, obj, callback)
extendForeignObject = function extendForeignObject(id, obj, callback)
getEnum = function getEnum(_enum, callback)
getEnums = function getEnums(_enumList, callback)
getForeignObjects = function getForeignObjects(pattern, type, enums, callback)
findForeignObject = function findForeignState(id, type, callback)
getForeignObject = function getForeignObject(id, callback)
delObject = function delObject(id, callback) 
delForeignObject = function delForeignObject(id, callback)
subscribeObjects = function subscribeObjects(pattern) 
subscribeForeignObjects = function subscribeObjects(pattern) 
setObjectNotExists = function setObjectNotExists(id, object, callback)
setForeignObjectNotExists = function setForeignObjectNotExists(id, obj, callback) 
_DCS2ID = function (device, channel, state) 
createDevice = function createDevice(deviceName, common, _native, callback) 
createChannel = function createChannel(parentDevice, channelName, roleOrCommon, _native, callback) 
createState = function createState(parentDevice, parentChannel, stateName, roleOrCommon, _native, callback) 
deleteDevice = function deleteDevice(deviceName, callback) 
addChannelToEnum = function addChannelToEnum(enumName, addTo, parentDevice, channelName, callback) 
deleteChannelFromEnum = function deleteChannelFromEnum(enumName, parentDevice, channelName, callback) 
deleteChannel = function deleteChannel(parentDevice, channelName, callback) 
deleteState = function deleteState(parentDevice, parentChannel, stateName, callback) 
hat.deleteStateFromEnum('', parentDevice, parentChannel, stateName);
f (parentDevice) {
	if (that._namespaceRegExp.test(parentDevice)) {
		parentDevice = parentDevice.substring(that.namespace.length + 1);
	}

	parentDevice  = parentDevice.replace(/[.\s]+/g, '_');


f (parentChannel) {
	if (that._namespaceRegExp.test(parentChannel)) {
		parentChannel = parentChannel.substring(that.namespace.length + 1);
	}
	if (parentDevice && parentChannel.substring(0, parentDevice.length) == parentDevice) {
		parentChannel = parentChannel.substring(parentDevice.length + 1);
	}

	parentChannel = parentChannel.replace(/[.\s]+/g, '_');


f (that._namespaceRegExp.test(stateName)) {
	stateName = stateName.substring(that.namespace.length + 1);

f (parentDevice && stateName.substring(0, parentDevice.length) == parentDevice) {
	stateName = stateName.substring(parentDevice.length + 1);

f (parentChannel && stateName.substring(0, parentChannel.length) == parentChannel) {
	stateName = stateName.substring(parentChannel.length + 1);

tateName = stateName || '';
tateName = stateName.replace(/[.\s]+/g, '_');

ar _name = that._DCS2ID(parentDevice, parentChannel, stateName);
hat.delState(_name, function () {
	that.delObject(_name, callback);
);

getDevices = function getDevices(callback) 
getChannelsOf = function getChannelsOf(parentDevice, callback) 
getStatesOf = function getStatesOf(parentDevice, parentChannel, callback) 
addStateToEnum = function addStateToEnum(enumName, addTo, parentDevice, parentChannel, stateName, callback) 
deleteStateFromEnum = function deleteStateFromEnum(enumName, parentDevice, parentChannel, stateName, callback) 
rmDir = function rmDir(path, callback) 
mkDir = function mkDir(path, mode, callback) 
readDir = function readDir(adapter, path, callback) 
unlink = function unlink(adapter, name, callback) 
rename = function rename(adapter, oldName, newName, callback) 
mkdir = function mkdir(adapter, dirname, callback) 
readFile = function readFile(adapter, filename, options, callback) 
writeFile = function writeFile(adapter, filename, data, mimeType, callback) 
formatDate = function formatDate(dateObj, isSeconds, _format) 

sendTo = function sendTo(objName, command, message, callback) 
sendToHost = function sendToHost(objName, command, message, callback) 
setState = function setState(id, state, callback) 
setForeignState = function setForeignState(id, state, callback) 
getState = function getState(id, callback) 
getStateHistory = function getStateHistory(id, start, end, callback) 
getForeignStateHistory = function getStateHistory(id, start, end, callback) 
idToDCS = function idToDCS(id)
getForeignState = function getForeignState(id, callback) 
delForeignState = function delForeignState(id, callback) 
delState = function delState(id, callback) 
getStates = function getStates(pattern, callback) 
getForeignStates = function getForeignStates(pattern, callback) 
subscribeForeignStates = function subscribeForeignStates(pattern) 
unsubscribeForeignStates = function unsubscribeForeignStates(pattern) 
subscribeStates = function subscribeStates(pattern) 
pushFifo = function pushFifo(id, state, callback) 
trimFifo = function trimFifo(id, start, end, callback) 
getFifoRange = function getFifoRange(id, start, end, callback) 
getFifo = function getFifo(id, callback) 
lenFifo = function lenFifo(id, callback) 
subscribeFifo = function subscribeFifo(pattern) 
getSession = function getSession(id, callback) 
hat.states.getSession(id, callback);

setSession = function setSession(id, ttl, data, callback) 
hat.states.setSession(id, ttl, data, callback);

destroySession = function destroySession(id, callback) 
hat.states.destroySession(id, callback);

getMessage = function getMessage(callback) 
hat.states.getMessage('system.adapter.' + that.namespace, callback);

lenMessage = function lenMessage(callback) 
setBinaryState = function setBinaryState(id, binary, callback) 
getBinaryState = function getBinaryState(id, callback) 

getPort = function adapterGetPort(port, callback) 
checkPassword = function checkPassword(user, pw, callback) 
setPassword = function setPassword(user, pw, callback)
checkGroup = function checkGroup(user, group, callback) 

stop   (common.mode: subscribe, schedule, once)

log.debug(msg)
log.info(msg)
log.warn(msg)
log.error(msg)

stop   (common.mode: subscribe, schedule, once)


name
namespace
config
systemConfig (if options.systemConfig= true)
adapterDir
ioPack - io-package.json
pack   - package.json


EVENTS:
ready
objectChange(id, obj) (Warning obj can be null if deleted)
message(obj)
stateChange(id, state) (Warning state can be null if deleted)
unload



## How to create instance
Before published to npm: copy into ioBroker/node_modules, go to "admin" and add instance
After published at npm: go to ioBroker/ and write "npm install iobroker.xxx --production", go to "admin" and add instance

## How to debug
Start ioBroker
Add instance of adapter
Disable instance of adapter
Start WebStorm
Create Configuration for Debug with node.js
Flags for application: --force, instance, log level (you can start the adapter as "node xxx.js 1 debug --force", 1 is instance index (by default 0, debug is log level and --force means ignore "enabled: false" settings) 

## admin.html
function showMessage(message, title, icon) 
function getObject(id, callback) 
function getState(id, callback) 
    socket.emit('getState', id, function (err, res) {
        if (!err && res) {
            if (callback) callback(err, res);
        } else {
            if (callback) callback(null);
        }
    });
}

function getEnums(_enum, callback) 
function getIPs(host, callback) 
    if (typeof host == 'function') {
        callback = host;
        host = null;
    }

    socket.emit('getHostByIp', host || common.host, function (ip, _host) {
        if (_host) {
            host = _host;
            var IPs4 = [{name: '[IPv4] 0.0.0.0', address: '0.0.0.0', family: 'ipv4'}];
            var IPs6 = [{name: '[IPv6] ::',      address: '::',      family: 'ipv6'}];
            if (host.native.hardware && host.native.hardware.networkInterfaces) {
                for (var eth in host.native.hardware.networkInterfaces) {
                    for (var num = 0; num < host.native.hardware.networkInterfaces[eth].length; num++) {
                        if (host.native.hardware.networkInterfaces[eth][num].family != "IPv6") {
                            IPs4.push({name: '[' + host.native.hardware.networkInterfaces[eth][num].family + '] ' + host.native.hardware.networkInterfaces[eth][num].address + ' - ' + eth, address: host.native.hardware.networkInterfaces[eth][num].address, family: 'ipv4'});
                        } else {
                            IPs6.push({name: '[' + host.native.hardware.networkInterfaces[eth][num].family + '] ' + host.native.hardware.networkInterfaces[eth][num].address + ' - ' + eth, address: host.native.hardware.networkInterfaces[eth][num].address, family: 'ipv6'});
                        }
                    }
                }
            }
            for (var i = 0; i < IPs6.length; i++) {
                IPs4.push(IPs6[i]);
            }
            callback(IPs4);
        }
    });
}

function fillSelectIPs(id, actualAddr, noIPv4, noIPv6) 
function sendTo(_adapter_instance, command, message, callback) 
function sendToHost(host, command, message, callback) 
// fills select with names of the certificates and preselect it
function fillSelectCertificates(id, type, actualValued) 
function getAdapterInstances(_adapter, callback) 
function getIsAdapterAlive(_adapter, callback) 
// Adds one entry to the created with editTable table
//  tabId - the id of the table used by editTable
//  value - is one object to add in form {ip: '3.3.3.3', room: 'enum.room.bla3', desc: 'Bla3'}
// $grid  - [optional] - object returned by editTable to speed up the addition
// _isInitial - [optional] - if it is initial fill of the table. To not trigger the onChange
function addToTable(tabId, value, $grid, _isInitial) 
    $grid = $grid || $('#' + tabId);
    var obj  = {_id: $grid[0]._maxIdx++};
    var cols = $grid[0]._cols;

    for (var i = 0; i < cols.length; i++) {
        if (cols[i] == 'room') {
            obj[cols[i]] = ($grid[0]._rooms[value[cols[i]]]) ? $grid[0]._rooms[value[cols[i]]].common.name : value[cols[i]];
        } else {
            obj[cols[i]] = value[cols[i]];
        }
    }
    obj._commands =
        '<button data-' + tabId + '-id="' + obj._id + '" class="' + tabId + '-edit-submit">'                        + _('edit')   + '</button>' +
        '<button data-' + tabId + '-id="' + obj._id + '" class="' + tabId + '-delete-submit">'                      + _('delete') + '</button>' +
        '<button data-' + tabId + '-id="' + obj._id + '" class="' + tabId + '-ok-submit" style="display:none">'     + _('ok')     + '</button>' +
        '<button data-' + tabId + '-id="' + obj._id + '" class="' + tabId + '-cancel-submit" style="display:none">' + _('cancel') + '</button>';

    $grid.jqGrid('addRowData', tabId + '_' + obj._id, obj);

    _editInitButtons($grid, tabId, obj._id);

    if (!_isInitial && $grid[0]._onChange) $grid[0]._onChange('add', value);
}



// converts "enum.room.Sleeping_room" to "Sleeping room"
// As input gets the list from getEnum
function enumName2Id(enums, name) 
// Creates edit table for any configuration array
//   tabId  - is id of table where the jqGrid must be created. E.g: <table id="devices"></table><div id="pager-devices"></div>
//   cols   - array with names of the properties of entry. E.g: ['ip', 'room', 'desc']
//           if column has name room, for that will be automatically the room enums loaded and shown
//   values - array with values in form [{ip: '1.1.1.1', room: 'enum.room.bla1', desc: 'Bla1'},  {ip: '2.2.2.2', room: 'enum.room.bla2', desc: 'Bla2'}
//   top    - top position of the table to set the height of the table automatically. Table must be always as last on the page.
//   onChange - callback called if something is changed in the table
//
// returns the jquery object of $('#tabId')
// To extract data from table
function editTable(tabId, cols, values, top, onChange) 
// Extract edited array from table
//   tabId  - is id of table where the jqGrid must be created. E.g: <table id="devices"></table><div id="pager-devices"></div>
//   cols   - array with names of the properties of entry. E.g: ['ip', 'room', 'desc']
//
// Returns array with values
function getTableResult(tabId, cols) 


## Best practice
...