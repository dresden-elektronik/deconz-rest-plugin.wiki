## deCONZ Core
In essence, deCONZ is a graphical application to configure and control Zigbee devices.

deCONZ is highly configurable: the user interface is created dynamically.
The supported Zigbee clusters, commands, and attributes are configured through a configuration file, `general.xml`, which can be modified by the user.

Normally deCONZ runs with the graphical user interface (GUI) enabled, but it can also run without displaying the GUI.
While not recommended, this might be needed on "light" operating system installations, that don't provide a graphical environment, like Raspbian Lite, without the Raspbian Desktop.
Note that deCONZ runs perfectly fine with the GUI enabled on a headless system (without monitor, keyboard or mouse), as long as the system provides and has started the graphical environment.
In that case, use remote desktop or screen sharing software, like VNC, to access the GUI remotely.

The standard distribution of deCONZ includes the definition for two services: `deconz-gui` and `deconz`.
Both these services start the same deCONZ programme, but `deconz` starts it without enabling the GUI.
Only one of these services can be started at a time.

Note that the deCONZ core is **not** open source.

## Radio Device
deCONZ uses a [RaspBee](https://phoscon.de/en/raspbee), [ConBee](https://phoscon.de/en/conbee), [ConBee II](https://phoscon.de/en/conbee2), or [RaspBee II](https://phoscon.de/en/raspbee2) as Zigbee radio device.
The radio device provides the Zigbee coordinator function in firmware; deCONZ provides the Zigbee application on top of that.
The ConBee and ConBee II provide a USB serial port for communication; the RaspBee and RaspBee II connect to the serial port on the Raspberry Pi using GPIO pins.
deCONZ communicates with the radio device over the [serial protocol](https://github.com/dresden-elektronik/deconz-serial-protocol).

Note that deCONZ needs to have permissions to access the serial port.
On Raspbian buster, the user running deCONZ needs to be member of the `dialout` group.

Note that the device firmware is **not** open source.
Also note the device firmware version, 0x26xx0500 (for Raspbee and ConBee) or 0x26xx0700 (for ConBee II and RaspBee II), versus the deCONZ version: 2.05.xx.
The device firmware is updated by the `GCFFlasher_internal` programme.
Type `GCFFlasher_internal -h` for help.
The latest released firmware is published on [dresden-elektronik.de](http://deconz.dresden-elektronik.de/deconz-firmware/?C=M;O=A).

The endpoints and clusters advertised by the coordinator can be configured through the _Endpoints_ tab of the _deCONZ Network Settings_ popup window in the GUI.
The implementation of these clusters, however, needs to be handled by a plugin, see below.

## Plugins
deCONZ is extensible: plugins provide additional functionality, on top of the basic configuration and control of Zigbee devices.

The table below gives an overview of known plugins, whether they're open source (**O**) and whether they're bundled (**B**) with the deCONZ distribution:

Plugin | Description | O | B
------ | ----------- | ----------- | -------
[REST API plugin](https://github.com/dresden-elektronik/deconz-rest-plugin) | Gateway providing the [REST API](http://dresden-elektronik.github.io/deconz-rest-doc/) to Zigbee devices. | Y | Y
[STD OTAU plugin](https://github.com/dresden-elektronik/deconz-ota-plugin) | Over-the-Air-Upgrade (OTAU) server. | Y | Y
Signal Monitor Plugin | Test signal strength. | N | Y
[Basic APS plugin](https://github.com/dresden-elektronik/basic-aps-plugin) | Example for plugin developers, showing the use of the C++ interface. | Y | N
[CLI plugin](https://github.com/ma-ca/deconz-cli-plugin) | Gateway providing a command-line interface to Zigbee devices. | Y | N
[XBee plugin](https://github.com/ebaauw/deconz-xbee-plugin) | Experimental support for the [XBee](https://www.digi.com/products/embedded-systems/digi-xbee). | Y | N

Technically, these plugins are shared libraries, loaded by the deCONZ core programme on startup.
They communicate with the core programme using the C++ interface.
Unfortunately, the documentation for this interface has gone missing while changing the web site from [dresden-elektronik.de](https://www.dresden-elektronik.de) to [phoscon.de](https://phoscon.de).
Fortunately, the header files for this interface do contain in-line documentation.
These are installed to `/usr/include/deconz` by the `deconz-dev` package.

To use a plugin that isn't included in the deCONZ distribution, or to use a developer version of a plugin, you need to compile it yourself.
Compiling plugins is supported on Linux systems only.
See the [instructions](https://github.com/dresden-elektronik/deconz-rest-plugin#install-deconz-development-package-optional-linux-only) in the README of the REST API plugin.

## Phoscon
Phoscon is a user-friendly web application to control Zigbee devices.
It comes with extensive [user documentation](https://phoscon.de/en/app/doc).

Phoscon runs in a web browser.
Technically, it's a bunch of HTML5 and client-side Javascript files.
These use the REST API to communicate with the REST API plugin, which, in turn, communicates with the deCONZ core, which, in turn, communicates with the Zigbee radio device.
Phoscon is bundled with deCONZ, installed to `/usr/share/deCONZ/webapp/pwa`, and served from the same web server as the REST API.
Even so, it's not linked to the server it loads from.

Phoscon is **not** open source.
The latest developer version can be run from [phoscon.de](https://phoscon.de/app).

## REST API
Most apps (including Phoscon) and home automation integrations with "deCONZ" are based on the REST API provided by the REST API plugin.
However, some home automation systems integrate directly with the radio device over the serial protocol, bypassing deCONZ and the REST API altogether.

The deCONZ REST API is very similar to the [Hue API](http://www.developers.meethue.com/documentation/getting-started), so most apps and integrations for the Hue bridge tend to work with deCONZ as well.
The APIs are not exactly the same, though, so some functionality might not work.

The deCONZ core supports out-of-the-box "all" Zigbee 3.0, Zigbee Home Automation (ZHA), and Zigbee Light Link (ZLL) devices.
These devices should be able to join the Zigbee network formed by the radio device, showing up in the GUI.
The ZCL configuration file, `general.xml`, might need to be extended with not yet supported clusters.

The REST API plugin provides basic out-of-the-box support for most "light-like" functionality (lights, plugs, wired switches, window coverings, exposed as `/lights` resources).
Support must be added explicitly for advanced configuration and for sensor-like functionality (sensors, wireless switches, exposed as `/sensors` resources).

Once a device is supported by the REST API, it doesn't necessarily mean it's supported by apps (including Phoscon) or home automation integrations.
Some devices might be supported out-of-the-box; others might need changes by the app and/or integration.
To request support, please contact the provider of the app or integration.

Documentation how to access the REST API is found [here](https://dresden-elektronik.github.io/deconz-rest-doc/).

## ZShark
[ZShark](https://github.com/dresden-elektronik/deconz-rest-plugin/issues/405) is a tool for capturing (sniffing) the packets sent over a Zigbee network.
It integrates with [WireShark](https://www.wireshark.org) to analyse the packets.
It communicates directly with the radio device, by passing deCONZ, so you need a second device to sniff the network formed by the device connected to deCONZ.

ZShark is **not** open source.
The latest version can be obtained from [phoscon.de](https://phoscon.de/downloads/zshark/).
It comes bundled with special sniffer firmware for the RaspBee and ConBee.
The ConBee II and RaspBee II are not yet supported.

## deCONZ GUI
The deCONZ GUI is far less user-friendly than Phoscon, as it exposes Zigbee in a raw fashion.
It does provide some essential functionality that isn't available over the REST API.
To understand the GUI, please read the deCONZ User Manual, available under the _Help_ menu.
It's rather old, but then so is deCONZ.

Below is some information missing from the user manual:

### Node Status "LED"
I'm pretty sure Manuel posted a comment explaining the meaning of the colours of the status "LED" somewhere, but I cannot find it.
Below an overview of what I've been able to find.

Colour | Meaning | Source
------ | ------- | -----
Grey | No activity
Blue | Message has been received from node, or from intermediary node en route to the node. | [#849](https://github.com/dresden-elektronik/deconz-rest-plugin/issues/849#issuecomment-433379864)
Green | Poll request received from end-device connected to coordinator. | [#871](https://github.com/dresden-elektronik/deconz-rest-plugin/issues/871#issuecomment-430273106)
Yellow | Message has been sent, but no ACK received | [#82](https://github.com/dresden-elektronik/deconz-rest-plugin/issues/82#issuecomment-320285085)
Red | Timeout: no response received to message sent. |

### Keyboard Shortcuts
The deCONZ GUI supports the following keyboard shortcuts:

Key | Meaning
--- | -------
`0` | Send a _Network Address Request_ for the selected node.
`1` | Send a _Node Descriptor Request_ to the selected node.
`2` | Send a _Power Descriptor Request_ to the selected node.
`5` | Send a _Match Descriptor Request_ to the selected node for the _On/Off_ cluster.<br>Not documented, but discovered while sniffing.
`7` | Send an _Active Endpoint Request_ to the selected node.
`8` | Send a _Simple Descriptor(s) Request_ to the selected node.
`9` | Send a _Discover Attributes_ to the selected node, for the previously selected cluster.<br>You need to select a cluster, then select the node, and then press `9`.<br>Not documented, but discovered while sniffing.  Doesn't seem to work for manufacturer-specific clusters that require a _Manufacturer Code_, though.
`A` | Send Device Announcement for the coordinator.
ctrl-`B` | Send a _Binding Table Request_ to the selected node (as of v2.05.81).
`L` | Request Management Leave (with rejoin) for the selected node.<br>Don't use with innr lights, for they won't rejoin.
`R` | Request Routing Table of selected node.<br>This will also colour the lines corresponding to these routes blue.
F5 | Refresh selected node, i.e. send _Node Descriptor Request_, _Active Endpoint Request_, and _Simple Descriptor(s) Request_.
Del | Delete selected node<br>Note that this does not (yet) reset the node - it will be back.  See [#2377](https://github.com/dresden-elektronik/deconz-rest-plugin/issues/2377#issuecomment-609091215).

Source: [#1261](https://github.com/dresden-elektronik/deconz-rest-plugin/issues/1261#issuecomment-570556496)

