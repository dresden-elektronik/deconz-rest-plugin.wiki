
# Supported Devices

This page provides an overview of devices which are supported by the deCONZ REST-API.

**Note** Not all devices listed here are also visible in the Phoscon App yet.

## Sensors

**Measured values legend**

Each sensor reports one or multiple values, the column *Measured values* lists the ones which are supported by the REST-API.

`M` Motion<br>
`L` Light level<br>
`T` Temperature<br>
`H` Humidity<br>
`A` Air pressure<br>
`C` Contact<br>
`G` Gas<br>
`W` Water<br>
`S` Smoke<br>
`B` Battery

|   | Attribute              | Unit   | Resource Type
| - | ---------------------- | ------ | --------------
| A | `state.alarm`          | bool   | ZHAAlarm
| b | `config.battery`       | %      | battery-powered sensor
| C | `state.carbonmonoxide` | bool   | ZHACarbonMonoxide
| F | `state.fire`           | bool   | ZHAFire
| H | `state.humidity`       | 0.01%  | ZHAHumidity
| L | `state.lightlevel`<br>`state.lux`<br>`state.dark`<br>`state.daylight` | <br>lux<br>bool<br>bool | ZHALightLevel
| M | `state.presence`       | bool   | ZHAPresence
| O | `state.open`           | bool   | ZHAOpenClose
| P | `state.pressure`       | hPa    | ZHAPressure
| T | `state.temperature`    | 0.01˚C | ZHATemperature
| t | `config.temperature`   | 0.01˚C | Xiaomi sensors
| W | `state.water`          | bool   | ZHAWater
| p | `state.tampered`       | bool   | IAS Zone sensors
| l | `state.lowbattery`     | bool   | IAS Zone sensors

| Vendor        | Name                      | Measured values  |
| ------------- |:--------------------------| :-------------|
| Climax        | IR-9ZBS motion sensor     | M B             |
| Climax        | LMHT-1ZBS light sensor    | L T H M |
| Climax        | LM-1ZBS light sensor      | L              |
| Climax        | DC-15ZBS door/window sensor | C B |
| Heiman        | HS1MS motion sensor | M |
| Heiman        | HS1DS door/window sensor | C |
| Heiman        | HS1HT temperature/humidity sensor| T H |
| Heiman        | HS1CA carbon monoxide sensor| G |
| Heiman        | HS1CG combustible gas sensor| G |
| Heiman        | HS1WL water leakage sensor| W |
| Heiman        | HS1SA smoke sensor| S |
| IKEA          | TRÅDFRI motion sensor | M |
| Philips | Hue motion sensor | L T M B |
| Xiaomi | Aqara motion sensor |L T M B |
| Xiaomi | Aqara weather sensor | T H A B |
| Xiaomi | Aqara door/window sensor | C T B |
| Xiaomi | Mi motion sensor | M |
| Xiaomi | Mi door/window sensor | C |
| Xiaomi | Mi temperature/humidity sensor | T H B |
| Xiaomi | Mi water leakage sensor | T W B |



## Switches

| Vendor                    | Name                      |
| ------------------------- |:--------------------------|
| Busch-Jaeger              | Control element, 1 gang |
| Busch-Jaeger              | Control element, 2 gang |
| Busch-Jaeger              | Control element, 4 gang |
| Busch-Jaeger              | Transmitter 1-channel |
| Busch-Jaeger              | Transmitter 2-channel |
| Busch-Jaeger              | Transmitter 4-channel |
| dresden elektronik        | Scene Switch              |
| dresden elektronik        | Lighting Switch              |
| GIRA                      | Hand-held transmitter |
| GIRA                      | Wall transmitter 3-gang |
| IKEA                      | TRÅDFRI remote control |
| IKEA                      | TRÅDFRI dimmer |
| JUNG                      | Hand-held transmitter |
| JUNG                      | Transmitter module 4-gang |
| Philips                   | Hue Dimmer Switch |
| Philips                   | Hue Tap |
| Xiaomi                    | Aqara smart wireless switch |
| Xiaomi                    | Aqara wall switch (single key) |
| Xiaomi                    | Aqara wall switch (double key) |
| Xiaomi                    | Aqara remote wall switch (single key) |
| Xiaomi                    | Aqara remote wall switch (double key) |
| Xiaomi                    | Mi wireless switch |
| Xiaomi                    | Mi smart home cube |

## Smart Plugs

Plugs and in-wall switches/dimmers are exposed as light for On/Off and for dimming control.  Smart metering is supported by one or two additional sensor resources:

|   | Attribute           | Unit | Resource Type
| - | ------------------- | ---- | --------------
| C | `state.consumption` | Wh   | ZHAConsumption
| p | `state.power`       | W    | ZHAConsumption*
| P | `state.power`       | W    | ZHAPower
| v | `state.voltage`     | V    | ZHAPower
| c | `state.current`     | 0.1A | ZHAPower

*) Note that `state.power` for the ZHAConsumption sensors is not yet working.

| Vendor  | Name             | Measured Values
|---------| ---------------- | ---------------
| Bitron  | 902010/25        | Cp
| Heiman  | SmartPlug        | Cp, Pva
| OSRAM*  | Lightify Plug    | P
| OSRAM*  | Smart+ Plug      | P
| ubisys**| Dimmer D1        | Cp Pva
| Xiaomi  | Smart Plug       | C, P

*) The OSRAM plugs report 40W when switched on and 0W when switched off, regardless of the attached load.<br>
**) I'm seeing funny values from my ubisys dimmer - under investigation with ubisys support.
