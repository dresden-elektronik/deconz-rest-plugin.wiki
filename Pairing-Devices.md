Pairing devices to deCONZ typically involves four steps:
1. Joining the ZigBee network formed by the RaspBee or ConBee;
2. Creating the REST API resources to expose the device;
3. Configuring the device;
4. Setting up the device in your applications (Phoscon, old web app, plugin for homebridge, Home Assistant, Domotic, ...).

## 1. Joining the ZigBee network
How devices participate a ZigBee network depends on the type of device:
- ZigBee _routers_ (typically mains-powered devices) connect to multiple neighbouring routers, forming the mesh network.  The coordinator (RaspBee or ConBee) is a router (with additional functionality).  Routers are coloured yellow in the deCONZ GUI (the coordinator is blue).  The radio of a router is always on (as long as the device is powered);
- ZigBee _end devices_ (typically battery-powered devices) connect to a single parent router (or the coordinator). End-devices are coloured grey in the deCONZ GUI.  Typically, the radio of an end-device is off most of the time.  Requests to the device are sent to its parent, who caches the request (for like 7 seconds).  When the device wakes, it polls its parent for any pending requests.  Some devices (e.g. the Hue motion sensor) poll their parent very often, appearing to be reachable all the time, others (e.g. most Xiaomi end devices) only poll once an hour.  Some devices poll shortly after sending a report, some (again, most Xiaomi end devices) only poll at fixed intervals.  See [End Device Polling](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/End-device-Polling) for more details.



## 2. Creating the REST API resources

## 3. Configuring the device

## 4. Setting up the device in your applications