## Directory structure:
admin
index.html
xxx.png - optional
www - optional
lib - optional
package.json - mandatory
io-package.json - mandatory
main.js - mandatory (can be xxx.js)

## Naming
ioBroker.xxx (on git), 
iobroker.xxx for npm in package.json, 
main.js/xxx.js as start file, 
name of adapter must be unique and lowercase. 

## Structure of io-package.json
common - https://github.com/ioBroker/ioBroker/bl ... md#adapter - common settings for all instances(adapters) 
native - instance specific settings 
objects - static objects for all instances of adapter (xxx.object)
instanceObjects - static objects for one instance (xxx.0.object)

## Short strucutre of [package.json](https://docs.npmjs.com/files/package.json) with link to full list
<pre><code>
{
  "name": "iobroker.xxx",
  "version": "0.0.1",
  "description": "Adapter XXX",
  "author": "myName<myemail@mail.com>"
  "homepage": "https://github.com/yourgit/ioBroker.xxx",
  "readme": "https://github.com/yourgit/ioBroker.xxx/blob/master/README.md",
  "keywords": ["ioBroker", "xxx"],
  "repository": {
    "type": "git",
    "url": "https://github.com/yourgit/ioBroker.xxx"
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
    "url": "https://github.com/yourgit/ioBroker.xxx/issues"
  },
  "main": "main.js",
  "license": "MIT"
}
</code></pre>

- All fields are mandatory. devDependencies should be inside too.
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

## Best practice
...
