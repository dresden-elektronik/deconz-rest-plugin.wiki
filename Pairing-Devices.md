Pairing devices to deCONZ typically involves the following steps:
1. Joining the ZigBee network;
2. Reading the device config;
3. Creating the REST API resources to expose the device;
4. Configuring the device;
5. Setting up the device in the application(s): Phoscon, the old web app, or a plugin for homebridge, Home Assistant, Domotic, ...

Steps 1 and 2 are done by the deCONZ core programme; steps 3 and 4 are done by the deCONZ REST API plugin; step 5 is done by the application.

## 1. Joining the ZigBee network
How a device connects to the ZigBee network depends on the type of device:
- ZigBee _routers_ (typically mains-powered devices) connect to multiple neighbouring routers, forming the mesh network.  The coordinator (the RaspBee or ConBee) is a router (with additional functionality).  Routers are coloured yellow in the deCONZ GUI, the coordinator is blue.  The radio of a router is always on;
- ZigBee _end devices_ (typically battery-powered devices) connect to a single parent router. End-devices are coloured grey in the deCONZ GUI.  Typically, the radio of an end-device is off most of the time, so it cannot receive requests.  Requests to the device are sent to its parent, who caches the request (for like 7 seconds).  When the device wakes, it needs to poll its parent to receive any pending requests.  Some devices (e.g. the Hue motion sensor) poll their parent very often, appearing to be reachable all the time; others (e.g. most Xiaomi end devices) only poll once an hour.  Some devices poll shortly after sending a command or report, some (again, most Xiaomi end devices) only poll at fixed intervals.  See [End Device Polling](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/End-device-Polling) for more details.

Joining the network requires two steps:
a) One or more routers in the network need to accept new devices.  On opening the network, the coordinator sends a broadcast request to all routers to accept new devices;
b) The device needs to be searching for a network to join, i.e. for a router that accepts new connection.  Typically, the device needs to be factory reset for this.  How this is done, depends on the device: holding a reset button for several seconds, cycling the power in a certain pattern, or using touchlink.  Touchlink typically only works for a limited time after the device is powered.  Some devices need to be power-cycled after they are reset.

After the device has joined the network, the corresponding node becomes visible in the deCONZ GUI.  Sometimes the new node is hidden behind an existing node - you might want to check the _Node List_ panel.

If no new node becomes visible in the deCONZ GUI, power down all you ZigBee routers (except the coordinator), and move the device close to coordinator.  If you cannot move the device, use a USB extension cable to move the ConBee, or use a USB power bank to move the Raspberry Pi with the RaspBee.

You can still run the deCONZ GUI over VNC or SSH, when you run deCONZ on a headless server, see [Access deCONZ GUI in headless setup](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Access-deCONZ-GUI-in-headless-setups).

## 2. Reading the device config
After the device has joined the network, the deCONZ core programme reads the device capabilities: its IEEE and NWK address, the Node Descriptor (with the list of endpoints), the Simple descriptor per endpoint.  You can force reading these in the deCONZ GUI, from the dropdown under the left of the two grey circles in the node.  The IEEE and NWK address appear in the deCONZ GUI in the node; the Node Descriptor can be viewed in the _Node Info_ panel.  When the _Simple Descriptors_ are read, a list of endpoints and clusters per endpoint appear in the deCONZ GUI under the dropdown of the right of the two grey circles.

If the endpoints and clusters don't appear, seem incomplete or incorrect, make sure you run a recent version of deCONZ.  A lot of improvements in this area were introduced in version 2.05.42.

For battery-powered end devices, there's a critical time window in which the config needs to be read.  Typically they have an extended polling window after joining a new network, where their radio remains on.  After that, they become unresponsive.  You might need to trigger the device (pressing a button on switch, moving the magnet of a door sensor, waiving in front of a motion sensor, briefly pressing the reset button) to make sure it remains awake.

## 3. Creating the REST API resources

## 4. Configuring the device

## 5. Setting up the device in your applications