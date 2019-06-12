This page provides an overview of devices which are supported by the deCONZ REST API.  If you would like support for another ZigBee device, please see [Request Device Support](Request-Device-Support).

**Note** Some devices listed here are only visible in the REST-API but not shown in the Phoscon App yet.

#### Sections

  * [Supported Sensors](#supported-sensors)
  * [Supported Wireless Switches](#supported-wireless-switches)
  * [Supported Smart Plugs / In-Wall Switches / Power Meters](#supported-smart-plugs--in-wall-switches--power-meters)

## Resources

The deCONZ REST API plugin knows two sorts of resources for ZigBee devices:
- `/lights` resources to control a device function from the gateway.  These "input/output" resources have read/write `state` attributes and no `config` attributes;
- `/sensors` resources for device functions that control other devices (directly or through the gateway), or provide input to the gateway.  These "input-only" resources have read-only `state` attributes and read/write `config` attributes.

Because of this setup, all device functions (clusters in ZigBee speak) that are controlled by the gateway are exposed as `/lights` resources: lights, smart plugs and wired switches (used to smartify traditional devices), vents, window covering devices, warning devices (sirens), door locks (once they'll be supported), etc.  Device clusters that only provide input to the gateway are exposed as `/sensors` resources: sensors, wireless switches (used to control smart devices).

The API might expose multiple resources for a single device: a `/lights` resource per supported ZigBee endpoint, combining the _On/Off_, _Level Control_, and _Color Control_ clusters, and a `/sensors` resource per supported ZigBee cluster per endpoint.  The `uniqueid` attribute of the resource is made up of the device's mac address, the ZigBee endpoint, and, for `/sensors` resources, the cluster id.

This might be confusing at first, especially for some wired switches that are used a) to let the gateway control traditional devices, as well as b) to control smart devices (directly or through the gateway).  For a), a `/lights` resource is provided; for b) a `/sensors` resource.

## Sensors

### Measured Values Legend
Sensors are supported through one or more `/sensors` resources.  The column *Measured Values* lists for each sensor which attributes the REST API supports on which resource type.

|   | Attribute              | Unit   | Resource Type
| - | ---------------------- | ------ | --------------
| A | `state.alarm`          | bool   | ZHAAlarm
| b | `config.battery`       | %      | (any battery-powered sensor)
| C | `state.carbonmonoxide` | bool   | ZHACarbonMonoxide
| d | `state.dark`           | bool   | ZHAPresence
| F | `state.fire`           | bool   | ZHAFire
| H | `state.humidity`       | 0.01%  | ZHAHumidity
| L | `state.lightlevel`<br>`state.lux`<br>`state.dark`<br>`state.daylight` | <br>lux<br>bool<br>bool | ZHALightLevel
| l | `state.lowbattery`     | bool   | (any IAS Zone sensor)
| M | `state.presence`       | bool   | ZHAPresence
| O | `state.open`           | bool   | ZHAOpenClose
| P | `state.pressure`       | hPa    | ZHAPressure
| T | `state.temperature`    | 0.01˚C | ZHATemperature
| T* | `state.temperature`<br>`state.on`<br>`config.heatsetpoint` | 0.01°C | ZHAThermostat
| t | `config.temperature`   | 0.01˚C | (any Xiaomi sensor)
| p | `state.tampered`       | bool   | (any IAS Zone sensor)
| W | `state.water`          | bool   | ZHAWater
| V | `state.vibration`      | bool   | ZHAVibration

### Supported Sensors

| Vendor  | Name                                | Measured Values    | Issues
| ------- | ----------------------------------- | -------------------|-----------
| Bitron  | AV2010/21B door/window sensor       | Ol                 | [1100](../issues/1100)
| Bitron  | 902010/22 motion sensor             | Mpl                |
| Bitron  | 902010/24 smoke sensor              | Fpl                |
| BOSCH   | Pro-Grade ISW-ZPR1-WP13 motion sensor  | MTblp           | [669](../issues/669)
| Climax  | IR-9ZBS motion sensor               | Mpl                 |
| Climax  | LMHT-1ZBS light sensor              | L, T, H, M         |
| Climax  | LM-1ZBS light sensor                | L                  |
| Climax  | DC-15ZBS door/window sensor         | Ol                 |
| Centralite  | Motion-Sensor-A                 | MTblp              | [881](../issues/881)
| Eurotronic | Spirit Zigbee smart thermostat   | T*                 | [1098](../issues/1098)
| Heiman  | HS1MS motion sensor                 | Mblp               |
| Heiman  | HS1DS door/window sensor            | Oblp               |
| Heiman  | HS1HT temperature/humidity sensor   | Tb, Hb             |
| Heiman  | HS1CA carbon monoxide sensor        | Cblp               |
| Heiman  | HS1CG combustible gas sensor        | Fblp               |
| Heiman  | HS1WL water leakage sensor          | Wblp               |
| Heiman  | HS1SA smoke sensor                  | Fblp               |
| Heiman  | Siren <sup>1</sup>                  | Ablp               |
| IKEA    | TRÅDFRI motion sensor               | Md                 |
| NYCE    | NCZ-3043-HA Ceiling motion Sensor   | MTHbl              | [548](../issues/548)
| NYCE    | NCZ-3011-HA Contact sensor          | Obl                |
| OSRAM   | Smart+ motion sensor                | MTblp              | [881](../issues/881)
| Keen Home | Vent <sup>2</sup>                 | Tb, Pb             |
| Philips | Hue motion sensor                   | Mb, Lb, Tb         |
| Trust   | ZPIR-8000 motion sensor             | Mbl                |
| Trust   | ZCTS-808 door/window sensor         | Obl                |
| Visonic | MCT-340 E motion/temperature sensor | MT                 | [978](../issues/978)
| Xiaomi  | Aqara motion sensor                 | Mbt, Lbt           |
| Xiaomi  | Aqara weather sensor                | Tb, Hb, Pb         |
| Xiaomi  | Aqara door/window sensor            | Obt                |
| Xiaomi  | Aqara vibration sensor              | Vbt                | [748](../issues/748)
| Xiaomi  | Mi motion sensor                    | Mbt                |
| Xiaomi  | Mi door/window sensor               | Obt                |
| Xiaomi  | Mi temperature/humidity sensor      | Tb, Hb             |
| Xiaomi  | Mi water leakage sensor             | Wbt                |

<sup>1&thinsp;</sup> The Heiman Siren is exposed as a light for controlling the siren, and as a ZHAAlarm sensor.<br>
<sup>2&thinsp;</sup> The Keen Home Vent is exposed as a light for controlling the level, and as a ZHATemperature and a ZHAPressure sensor.

### Unsupported Sensors

The following sensors are *proposed* for integration, for details please refer to the related GitHub issues.

| Vendor          | Name                                   | Issues
|-----------------|----------------------------------------|-----------------------
| Samsung         | Water Leak Sensor                      | [946](../issues/946)


## Wireless Switches

### Events Legend
Switches are supported as one or more `/sensors` resources of type ZHASwitch (or ZGPSwitch for ZigBee Green Power switches).  For most switches, the value of `state.buttonevent` indicates how the switch was operated (_x_ indicates the button):

|   | Value | Action
| - | ----- | -------
| 0 | x000  | Initial Press
| 1 | x001  | Hold
| 2 | x002  | Release (after press)
| 3 | x003  | Release (after hold)
| 4 | x004  | Double press
| 5 | x005  | Triple press
| 6 | x006  | Quadruple press
| 7 | x007  | Shake
| 8 | x008  | Drop
| 9 | x009  | Tilt
| 10 | x010 | Many press

### Supported Wireless Switches

| Vendor                    | Name                                  | Events | Issues
| ------------------------- | ------------------------------------- | -------|----------------
| Busch-Jaeger              | Control element, 1 gang               | |
| Busch-Jaeger              | Control element, 2 gang               | |
| Busch-Jaeger              | Control element, 4 gang               | |
| Busch-Jaeger              | Transmitter 1-channel                 | |
| Busch-Jaeger              | Transmitter 2-channel                 | |
| Busch-Jaeger              | Transmitter 4-channel                 | |
| dresden elektronik        | Scene Switch                          | 123, 123, 123, 123 |
| dresden elektronik        | Lighting Switch                       | 123, 123, 2, 2, 2, 2 |
| GIRA                      | Hand-held transmitter<br>Off, On, 1, 2, 3, 4, 5, 6 | <br>123, 123, 2, 2, 2, 2, 2 |
| GIRA                      | Wall transmitter 3-gang<br>Off, On, 1, 2, 3, 4     | <br>123, 123, 2, 2, 2, 2 |
| iCasa                     | Pulse 2<br>Off, On                    | <br>123, 123
| iCasa                     | Pulse 4S<br>Off, On, S1, S2           | <br>123, 123, 2, 2
| iCasa                     | Pulse 8S<br>Off, On, S1, S2, S3, S4, S5, S6 | <br>123, 123, 2, 2, 2, 2, 2, 2
| IKEA                      | TRÅDFRI remote control<br>On/Off, Up, Down, Left, Right | <br>12, 123, 123, 123,  123  |
| IKEA                      | TRÅDFRI dimmer                        | 2, 2, 2, 2  |
| IKEA                      | TRÅDFRI on/off switch                 | 123, 123    | [853](../issues/853) [779](../issues/779)
| JUNG                      | Hand-held transmitter                 | 123, 123, 2, 2, 2, 2, 2, 2 |
| JUNG                      | Transmitter module 4-gang             | 123, 123, 2, 2, 2, 2, 2, 2 |
| Philips                   | Hue Dimmer Switch<br>On, Up, Down, Off | <br>0123, 0123, 0123, 0123 |
| Philips                   | Hue Tap                               | custom <sup>1</sup> |
| ubisys                    | Control Unit C1, C1-R                 | 123, 123, 123, 123 |
| ubisys                    | Dimmer D1, D1-R                       | 123, 123 |
| ubisys                    | Switch S1                             | 123
| ubisys                    | Switch S1-R, S2, S2-R                 | 123, 123
| Trust                     | ZYCT-202<br>On, Up, Down, Off         | 2, 13, 13, 2 |
| Xiaomi                    | Aqara smart cube                      | custom <sup>1</sup>  | [138](../issues/138)
| Xiaomi                    | Mi round smart wireless switch<br>[WXKG01LM](../wiki/Xiaomi-WXKG01LM) | 0123456 10 |
| Xiaomi                    | Aqara smart wireless switch<br>[WXKG11LM 2016](../wiki/Xiaomi-WXKG11LM-2016) | 2456 |
| Xiaomi                    | Aqara smart wireless switch<br>[WXKG11LM 2018](../wiki/Xiaomi-WXKG11LM-2018) | 1234 | [917](../issues/917)
| Xiaomi                    | Aqara smart wireless switch<br>[WXKG12LM](../wiki/Xiaomi-WXKG12LM) | 12347 |
| Xiaomi                    | Aqara wall switch (single rocker)<br>[WXKG03LM 2016](../wiki/Xiaomi-WXKG03LM-2016)  | 2 |
| Xiaomi                    | Aqara wall switch (single rocker)<br>[WXKG03LM 2018](../wiki/Xiaomi-WXKG03LM-2018)  | 124 | [811](../issues/811) [915](../issues/915)
| Xiaomi                    | Aqara wall switch (double rocker)<br>[WXKG02LM 2016](../wiki/Xiaomi-WXKG02LM-2016)<br>Left, Right, Both | <br><br>2, 2, 2
| Xiaomi                    | Aqara wall switch (double rocker)<br>[WXKG02LM 2018](../wiki/Xiaomi-WXKG02LM-2018)<br>Left, Right, Both | <br><br>124, 124, 124| [811](../issues/811)
| Xiaomi                    | Aqara wall switch (single rocker)<br>[QBKG11LM](../wiki/Xiaomi-Aqara-QBKG11LM) | 24|
| Xiaomi                    | Aqara wall switch (double rocker)<br>[QBKG12LM](../wiki/Xiaomi-Aqara-QBKG12LM)<br>Left, Right, Both | <br><br>24, 24, 24|
| Xiaomi                    | Mi smart home cube                    | custom <sup>1</sup> | [138](../issues/138)

<sup>1&thinsp;</sup>  These switches use custom values for `state.buttonevent` please refer to the related GitHub issue pages for more information.

### Unsupported Switches

The following switches are *proposed* for integration, for details please refer to the related GitHub issues.

| Vendor          | Name                                  | Issues
|-----------------|---------------------------------------|-----------------------
| Innr            | Remote Control (RC 110)               | [635](../issues/635)
| OSRAM           | 4x Button Remote Control              | [374](../issues/374)

## Smart Plugs / In-Wall Switches / Power Meters

### Measured Values Legend
Plugs and in-wall switches/dimmers are exposed as light for On/Off and for dimming control.  Smart metering is supported by one or two additional sensor resources:

|   | Attribute           | Unit | Resource Type
| - | ------------------- | ---- | --------------
| C | `state.consumption` | Wh   | ZHAConsumption
| p | `state.power`       | W    | ZHAConsumption
| P | `state.power`       | W    | ZHAPower
| v | `state.voltage`     | V    | ZHAPower
| a | `state.current`     | mA   | ZHAPower

### Supported Smart Plugs / In-Wall Switches / Power Meters

| Vendor                 | Name                  | Measured Values | Issues
|------------------------| ----------------------| ----------------|---------------------
| Bitron                 | 902010/25             | Cp              |
| Bitron                 | 902010/26             |                 |
| Climax                 | PSM-29ZBS             | Cp              |
| Heiman                 | SmartPlug             | Cp, Pva         |
| innr                   | SP 120                | C, Pva          |
| IKEA                   | Trådfri Smart Plug    |                 | [779](../issues/779)
| OSRAM                  | Smart+ Plug           |                 |
| ubisys                 | Control Unit C4, C4-R | Cp, Pva         |
| ubisys                 | Dimmer D1, D1-R <sup>1</sup> | Cp, Pva  |
| ubisys                 | Switch S1, S1-R       | Cp, Pva         |
| ubisys                 | Switch S2, S2-R       | Cp, Pva         |
| Xiaomi                 | Smart Plug            | C, P            |
| Xiaomi <sup>2</sup>    | Wall Switch           | C, P            |

<sup>1&thinsp;</sup> I'm seeing funny values from my ubisys dimmer - under investigation with ubisys support.<br>
<sup>2&thinsp;</sup> Work in progress, currently works for model `lumi.ctrl_ln2`.

### Unsupported Smart Plugs / In-Wall Switches / Power Meters

The following smart plugs and switches are *proposed* for integration, for details please refer to the related GitHub issues.

| Vendor          | Name                                         | Issues
|-----------------|----------------------------------------------|-----------------------
| Orvibo          | In-wall switch (R11W2Z)                      | [794](../issues/794)
| Centralite      | 3-Series Smart Outlet (3200, also Samsung)   | [432](../issues/432) [819](../issues/819)
| Salus           | Smart Plug (SP600)                           | [812](../issues/812)
| Smartenit       | Metering Dual-Load 30A Controller (ZBMLC30)  | [792](../issues/792)