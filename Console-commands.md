# Console commands for ioBroker
There is a possibility to do some operations like start, stop or update over console (windows and linux). Here is the description of them.


## npm install iorboker.adapterName
This command must be called from root directory of ioBroker (Normally ´´´/opt/iobroker´´´ or ´´´C:\Program Files\ioBroker´´´). It uses the npm manager to install or update given adapter or js-controller. It works always, even if the "admin" or "js-controller" have the problems.
 


    .usage('Commands:\n' +
        '$0 setup [--objects <host>] [--states <host>] [custom]\n' +
        '$0 start\n' +
        '$0 stop\n' +
        '$0 start <adapter>\n' +
        '$0 stop <adapter>\n' +
        '$0 restart\n' +
        '$0 restart <adapter>\n' +
        '$0 add <adapter> [--enabled] [--host <host>] [--port <port>]\n' +
        '$0 install <adapter>\n' +
        '$0 del <adapter>\n' +
        '$0 del <adapter>.<instance>\n' +
        '$0 update <repository url>\n' +
        '$0 upgrade <repository url>\n' +
        '$0 upgrade self <repository url>\n' +
        '$0 upgrade <adapter> <repository url>\n' +
        '$0 object get <id>\n' +
        '$0 state get <id>\n' +
        '$0 state getplain <id>\n' +
        '$0 state set <id> <value>\n' +
        '$0 state setplain <id> <value>\n' +
        '$0 clean\n' +
        '$0 backup\n' +
        '$0 restore <backup name or path>')
    .default('objects',   '127.0.0.1')
    .default('states',   '127.0.0.1')
    .default('lang',    'en')