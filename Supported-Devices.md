This page provides an overview of devices which are supported by the deCONZ REST API.  If you would like support for another ZigBee device, please see [Request Device Support](Request-Device-Support). See also [Community Device Reports](Community-Device-Reports) for information about devices that are not officially supported.

**Note** The [DDF Supported Devices](https://dresden-elektronik.github.io/deconz-rest-doc/devices) is a new compatibility list and is generated automatically for DDF based devices.

**Note** Some devices listed here are only visible in the REST-API but not shown in the Phoscon App yet.

#### Sections

  * [Supported Lights](#lights)
  * [Supported Sensors](#supported-sensors)
  * [Supported Wireless Switches](#supported-wireless-switches)
  * [Supported Smart Plugs / In-Wall Switches / Power Meters](#supported-smart-plugs--in-wall-switches--power-meters)
  * [Other supported devices](#other-supported-devices)

## Resources

The deCONZ REST API plugin knows two sorts of resources for ZigBee devices:
- `/lights` resources to control a device function from the gateway.  These "input/output" resources have read/write `state` attributes and no `config` attributes;
- `/sensors` resources for device functions that control other devices (directly or through the gateway), or provide input to the gateway.  These "input-only" resources have read-only `state` attributes and read/write `config` attributes.

Because of this setup, all device functions (clusters in ZigBee speak) that are controlled by the gateway are exposed as `/lights` resources: lights, smart plugs and wired switches (used to smartify traditional devices), vents, window covering devices, warning devices (sirens), door locks (once they'll be supported), etc.  Device clusters that only provide input to the gateway are exposed as `/sensors` resources: sensors, wireless switches (used to control smart devices).

The API might expose multiple resources for a single device: a `/lights` resource per supported ZigBee endpoint, combining the _On/Off_, _Level Control_, and _Color Control_ clusters, and a `/sensors` resource per supported ZigBee cluster per endpoint.  The `uniqueid` attribute of the resource is made up of the device's mac address, the ZigBee endpoint, and, for `/sensors` resources, the cluster id.

This might be confusing at first, especially for some wired switches that are used a) to let the gateway control traditional devices, as well as b) to control smart devices (directly or through the gateway).  For a), a `/lights` resource is provided; for b) a `/sensors` resource.

## Lights
First, just for information, nearly all lights are supported out-of-the-box, since lights are most of the time supported by the generic implementation.   
Wired switches are reconized as light too.

| Vendor  | Product            | Description  | Remark/Issues  
| - | ---------------------- | ------ | --------------
|3A Smart Home DE | LXT56-LS27LX1.7 | RGBW LED light strip controller | |
|click-licht.de | Bulb SHYNE Edison E27 ST58 amber 650lm| Color temperature light |
|dresden elektronik | FLS-PP lp | Ballast for 12/24V RGBW LED Stripe |
|dresden elektronik | FLS-CT lp | Ballast for 12/24V Color temperature LED Stripe |
|dresden elektronik | FLS-A/AE lp | Ballast for 1–10V Lights |
|dresden elektronik | FLS-H lp | Ballast for 12/24V Color temperature LED Stripe |
|Enbrighten/GE | 43076 | US decora wall switch | |
|Enbrighten/GE | 43080 | US decora dimmer wall switch | |
|Enbrighten/GE | 43113 | US decora dimmer wall switch | |
|Enbrighten/GE | 45857 | US decora dimmer wall switch | [1058](https://github.com/dresden-elektronik/deconz-rest-plugin/issues/1058) Switch works same as 43080, but no energy monitoring |
|eWeLink | ZB-CL01 Bulb E27 RGBCW 800lm | Color temperature light | |
|GLEDOPTO | GL-C-007 | RGBW LED light strip controller | |
|GLEDOPTO | GL-C-008P | 5 in 1 Mini LED light strip controller | |
|iCasa | ICZB-IW11D | Dimmable switch module|[1124](../issues/1124)
|IKEA TRÅDFRI | Bulb E27 opal 1000lm | Dimmable light |
|IKEA TRÅDFRI | Bulb E27 WS clear 806lm | Color temperature light |
|IKEA TRÅDFRI | Bulb E27 WS opal 980lm | Color temperature light |
|IKEA TRÅDFRI | Bulb E27 WS opal 1000lm | Color temperature light |
|IKEA TRÅDFRI | Bulb E27 CWS opal 806lm | Color light |
|IKEA TRÅDFRI | Bulb E27 CWS opal 980lm | Color light |
|IKEA TRÅDFRI | Bulb E14 CWS opal 470lm | Color light |
|IKEA TRÅDFRI | Bulb E14 WS opal 400lm | Color temperature light |
|IKEA TRÅDFRI | Bulb E12 W op/ch 400lm |  |
|IKEA TRÅDFRI | Spot GU10 WS 400lm | Color temperature light |
|IKEA TRÅDFRI | LED ceiling/wall lamp GUNNARP | Color temperature light |
|IKEA TRÅDFRI | LED Power Supply (30W/10W) | Dimmable light | [466](../issues/466)
|IKEA TRÅDFRI | LED recessed spotlight LEPTITER| Color temperature light |
|Ksentry Electronics | KS-SM001 | Zigbee on/off controller|[1090](../issues/1090)
|LEDVANCE SMART+ | Adjustable White BR30 Bulb | Color temperature light |
|LEDVANCE SMART+ | Adjustable White RT 5/6 | Color temperature light |
|LEDVANCE SMART+ | Adjustable White Edge-Lit Under Cabinet Light | Color temperature light |
|LEDVANCE SMART+ | Adjustable White Convertible Under Cabinet Light | Color temperature light |
|LEDVANCE SMART+ | Adjustable White MR16 Bulb |	Color temperature light |
|LEDVANCE SMART+ | Adjustable White Surface Light Fixture | Color temperature light |
|LEDVANCE SMART+ | Adjustable White 15" Flush Mount Fixture | Color temperature light |
|Legrand Netatmo | Switch without neutral (0 677 71)| Dimmable light | Need to use channel 11, read [883](../issues/883)
|Legrand Netatmo | Switch with neutral (0 677 97)| Dimmable light  | Need to use channel 11, read [883](../issues/883)
|Legrand Netatmo | Micro module (0 648 88) | On/Off switch  | Need to use channel 11, read [883](../issues/883)
|Legrand Netatmo | Cable Outlet 3000W (0 648 79) | Cable outlet | Need to use channel 11, read [883](../issues/883)
|Legrand Netatmo | Connected contactor DIN (0 648 79) | Relay | Need to use channel 11, read [883](../issues/883)
|Legrand Netatmo | Modular Remote Control Switch DIN (0 648 79) | Teleruptor | Need to use channel 11, read [883](../issues/883)
| LIDL/Melinera | Xmas light strip | Color dimmable light | See [3716](https://github.com/dresden-elektronik/deconz-rest-plugin/issues/3716#issuecomment-735467996).
|LIDL (Livarno Lux) | HG06492C CT Light (E27) |   |
|LIDL (Livarno Lux) | HG06106C RGB Light (E27) |   |
|LIDL (Livarno Lux) | HG06492A CT Light (GU10) |   |
|LIDL (Livarno Lux) | HG06106A RGB Light (GU10) |   |
|LIDL (Livarno Lux) | HG06492B CT Light (E14) |   |
|LIDL (Livarno Lux) | HG06106B RGB Light (E14) |   |
|LIDL (Livarno Lux) | HG06104A LED Light Strip |   |
|Müller Licht tint | Dimming Retro 470 lm E27 | Dimmable light |
|Müller Licht tint | White 806 lm  E27 | Color temperature light |
|Müller Licht tint | Dimming 806 lm E27 | Dimmable light |
|Müller Licht tint | White+color 806 lm E27 | Color light |
|Müller Licht tint | White candle 470 lm E14 | Color temperature light |
|Müller Licht tint | White+color candle 470 lm E14 | Color light |
|Müller Licht tint | White Retro 350 lm GU10 | Color temperature light |
|Müller Licht tint | White 350 lm GU10 | Color temperature light |
|Müller Licht tint |White+color 350 lm GU10 | Color light |
|Nordtronic | Box Dimmer 2.0 | Dimmable light |
|Orvibo |T10W1ZW In-wall Switch  | On/Off switch |
|Orvibo |T10D1ZW Dimmable In-Wall Switch | Dimmable light |
|Osram |Smart+ Classic E27  Dimmable (8.5W, 810lm, 2700K) | Dimmable light |
|Philips Hue | White GU10 Spot | Dimmable light |
|Philips Hue | White and Ambiance GU10 Spot | Color temperature light |
|Philips Hue | White and Color Ambiance GU10 | Color light |
|Philips Hue | White E27 | Dimmable light |
|Philips Hue | White and Ambiance E27 |	Color temperature light |
|Philips Hue | White and Color Ambiance E27 | Color light |
|Philips Hue | Go | Color light spot |
|ROBB smarrt | ROB_200-011-0 | Dimmable light | [2829](../issues/2829)
|Sengled | E1G-G8E | Led Strip |
|Sengled | E13-N11WA | Dimmable light |
|Sengled | E13-A21 | Dimmable light |
|SONOFF | BASICZBR3 | Zigbee on/off controller|[1950](../issues/1950)
|SONOFF | S31 Lite zb | Smart Plug |
|Sunricher | Micro Smart Dimmer | Dimmable light | [2829](../issues/2829)
|Unbranded | E27 18W ZigBee LED bulb RGB | RGB+Warm+Cool Light| Often sold on eBay, but good quality/colors |
|Usee Link/Tuya| TS0115 | Smart Power Strip 4 outlet / 1 USB bank | US/EU/UK/Brazil versions available. |
|Xiaomi| ZNLDP12LM | Color temperature light | [1057](../issues/1057), [3442 (no Color Temperature in a Scene)](../issues/3442)
|Yagusmart | TS0011 | No Neutral Wire Required. | |

## Sensors

### Measured Values Legend
Sensors are supported through one or more `/sensors` resources.  The column *Measured Values* lists for each sensor which attributes the REST API supports on which resource type.

|   | Attribute              | Unit   | Resource Type
| - | ---------------------- | ------ | --------------
| Q | `state.airquality`     | ppb    | ZHAAirQuality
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
| Aurora  | AONE Smart PIR sensor               | bdLlMTp            | [3503](../issues/3503)
| Bitron  | AV2010/21B door/window sensor       | Ol                 | [1100](../issues/1100)
| Bitron  | 902010/22 motion sensor             | Mpl                |
| Bitron  | 902010/24 smoke sensor              | Fpl                |
| Bitron  | 902010/24A smoke sensor             | Fpl                |
| BOSCH   | Pro-Grade ISW-ZPR1-WP13 motion sensor  | MTblp           | [669](../issues/669)
| BOSCH   | RFDL-ZB-MS <sup>3</sup>             | bdT                | [2289](../issues/2289)
| BOSCH   | ~~BWA-1 water sensor (RBSH-WS-ZB-EU)~~ <sup>4</sup>| blpW               | [5190](../issues/5190)~/https://forum.phoscon.de/t/bosch-water-sensor-bwa-1-how-to-set-up-using-install-code/1698| Centralite  | Motion-Sensor-A                 | MTblp              | [881](../issues/881)
| Centralite  | Door/window sensor (3300)       | blOTp              | [3441](../issues/3441)
| Centralite  | Motion sensor (3305-S)          | blMTp              | [2529](../issues/2529)
| Centralite  | Motion sensor (3325-S)          | blMT               |
| Centralite  | Motion sensor (3326-L)          | blMT               | [1731](../issues/1731)
| Centralite  | Door/window sensor (3320-L)     | blOT               | [2632](../issues/2632)
| Centralite  | Door/window sensor (3321-S)     | blOT               |
| Centralite  | Water sensor (3315)             |                    | [2944](../issues/2944)
| Centralite  | Contact sensor (3323-G)         |                    | [2783](../issues/2783)
| Climax  | IR-9ZBS motion sensor               | Mpl                |
| Climax  | LMHT-1ZBS light sensor              | L, T, H, M         |
| Climax  | LM-1ZBS light sensor                | L                  |
| Climax  | DC-15ZBS door/window sensor         | Ol                 |
| Climax  | SD-8SCZBS Smoke Detector            | bFl                | [4117](../issues/4117)
| D-Link  | DCH-B122 Motion sensor              | blMp               | [4575](../issues/4575)
| D-Link  | DCH-B112 Open/close sensor          | blOp               | [4576](../issues/4576)
| Develco/frient  | AQSZB-110 air quality sensor       | QbHT               | [3542](../issues/3542)
| Develco/frient  | SMSZB-120 smoke detector           | AbFlT              | [1534](../issues/1534)
| Develco/frient  | HESZB-120 heat sensor              | AbFlT              | [2100](../issues/2100)
| Develco/frient  | HMSZB-110 Temp/hum sensor          | bHT                | [3986](../issues/3986)
| Develco/frient  | WISZB-120 window/door sensor       | blOTp              |
| Develco/frient  | FLSZB-110 water leakage sensor     | AblTW              | [1960](../issues/1960)
| Develco/frient  | MOSZB-13X/140X motion sensor       | bdLlMTp            | [2011](../issues/2011)
| Ecolink | 4655BC0-R Contact sensor            | bOlTp               | [3284](../issues/3284)
| Elko    | thermostat ESH Plus Super TR RF PH  | T*                 | [1291](../issues/1291)
| Eurotronic | Spirit Zigbee smart thermostat   | T*                 | [1098](../issues/1098)
| eWeLink  | Door/window sensor (DS01)       | blOTp              |
| Feibit  | SCA01ZB (FNB56-COS06FB1.7)           | Fblp              | [3168](../issues/3168)
| Feibit  | SGA01ZB (FNB56-GAS05FB1.4)           | Fblp              | [3169](../issues/3169)
| Feibit  | SSA01ZB (FNB56-SMF06FB1.6)           | Fblp              | [3923](../issues/3923)
| Feibit  | AMIKO SMART DOOR SENSOR (FB56-DOS06HM1.3) | blOp              | [4400](../issues/4400)
| GamaBit | GMB-HAS-WL-B01 water leak sensor    | blW                | [4188](../issues/4188)
| GamaBit | GMB-HAS-VB-B01 vibration sensor     | blV                | [4187](../issues/4187)
| GamaBit | GMB-HAS-WD-B01 Open/close sensor    | bOl                | [4189](../issues/4189)
| Heiman  | HS1MS motion sensor                 | Mblp               |
| Heiman  | HS1MS-E motion sensor               | Mblp               | [1974](../issues/1974)
| Heiman  | HS1DS door/window sensor            | Oblp               |
| Heiman  | HS1HT temperature/humidity sensor   | Tb, Hb             |
| Heiman  | HS1CA carbon monoxide sensor        | Cblp               |
| Heiman  | HS1CG combustible gas sensor        | Fblp               |
| Heiman  | HS1WL water leakage sensor          | Wblp               |
| Heiman  | HS1SA smoke sensor                  | Fblp               |
| Heiman  | Siren <sup>1</sup>                  | Ablp               |
| Hive    | Motion sensor                       | bTLM               | [2606](../issues/2606)
| Hive    | Contact sensor                      | Obl                |
| IKEA    | TRÅDFRI motion sensor               | Md                 |
| iHorn   | LH05121 smoke detector              | Flp                | [3413](../issues/3413)
| iHorn   | Temperature and Humidity Sensor<sup>3&thinsp;</sup>      | bHT                | [2406](../issues/2406)
| Immax NEO  | 07047L 4in1 sensor<sup>3</sup>      | bdHLlMT            | [2819](../issues/2819)
| Immax NEO  | 07045L open/close sensor         | blOp               | [5034](../issues/5034)
| iris    | Contact Sensor v3 1116-S            | blOTp              | [2548](../issues/2548)
| iris    | Motion Sensor v3 1117-S             | bHlMT              | [2460](../issues/2460)
| Keen Home | Vent <sup>2</sup>                 | Tb, Pb             |
| Keen Home | Vent v2<sup>2</sup>               | Tb, Pb             |
| Konke   | Konke Kit Pro-BS Motion Sensor      | bTLM               |
| Konke   | Konke Kit Pro-BS Motion Sensor ver.2 | bTLM              |
| Konke   | Konke Kit Pro-FT Temp Humidity Sensor | Tb, Hb           |
| Konke   | Konke Kit Pro-BS Temp Humidity Sensor ver.2 | Tb, Hb     |
| Konke   | Konke Kit Pro-Door Entry Sensor     | Obl                |
| Klik Aan Klik Uit | Temperature and Humidity Sensor ZTHS-100 | Tb, Hb             |
| Linkind | ZS110040078 Motion Sensor           | bM                 | [3306](../issues/3306)
| Linkind | ZS110050078 Open/close Sensor       | blOp               | [5015](../issues/5015)
| LK Wiser | Open/close sensor CCT591011_AS     | blOp               | [4816](../issues/4816)
| LK Wiser | Water leak sensor CCT592011_AS     | blWp               | [4800](../issues/4800)
| LK Wiser | Temperature/Humidity sensor CCT593011_AS | bHT          | [4801](../issues/4801)
| LK Wiser | Motion sensor CCT595011_AS         | blMp               | [4817](../issues/4817)
| NYCE    | NCZ-3043-HA Ceiling motion Sensor   | MTHbl              | [548](../issues/548)
| NYCE    | NCZ-3041-HA Motion sensor           | MTHbl              | [4013](../issues/4013)
| NYCE    | NCZ-3011-HA Contact sensor          | Obl                |
| Orvibo  | Combustible Gas Sensor              | Flp                | [3763](../issues/3763)
| Orvibo  | SN10ZW motion sensor                |         
| Orvibo  | SF20 Smoke sensor                   |           |
| Orvibo  | SF30 Smoke sensor                   | bFlp               | [4363](../issues/4363)
| Orvibo  | SM11 Open/close sensor              | blOp               | [4403](../issues/4403)
| OSRAM   | Smart+ motion sensor                | MTblp              | [881](../issues/881)
| Philips | Hue motion sensor                   | Mb, Lb, Tb         |
| Quirky  | Tripper open/close sensor           |                    | [2800](../issues/2800)
| Sengled | contact sensor E1D-G73              |                    | [2870](../issues/2870)
| Sercomm | Open/close sensor SZ-DWS04          |                    | [2722](../issues/2722)
| Sercomm | Water leak sensor SZ-WTD02          | blW                | [4119](../issues/4119)
| Sercomm | Motion sensor SZ-PIR02              | blM                | [4118](../issues/4118)
| Sinope  | thermostat TH1300ZB                 | T*                   | [1289](../issues/1289)
| SmartThings | GP-U999SJVLBEA motion/temperature sensor | MT            |
| SmartThings | motion sensor (motionv4) <sup>3</sup>| blMT            |
| SmartThings | motion sensor 2014 (Centralite)| blMT            | [2529](../issues/2529)
| SmartThings | Water Leak Sensor               | TWb                | [946](../issues/946)
| SmartThings | Water Leak Sensor (moisturev4)  | bplTW              | [3629](../issues/3629)
| Sonoff | SNZB-02                              | bHT                | [3037](../issues/3037)
| Sonoff | SNZB-03                              | Mbl                | [2991](../issues/2991)
| Sonoff | SNZB-04                              | Obl                | [3036](../issues/3036)
| Swann One | Motion sensor SWO-MOS1PA          | blMp               | [4971](../issues/4971)
| Third Reality | 3RMS16BZ Motion sensor | bM |
| Trust   | ZPIR-8000 motion sensor             | Mbl                |
| Trust   | ZCTS-808 door/window sensor         | Obl                |
| Tuya / Blitzwolf| Temperature and Humidity Sensor TS0201 | bHT     | [2442](../issues/2442)
| Tuya / Blitzwolf| BW-IS5 (TS0207) Water Sensor | bTW     | [3067](../issues/3067)
| Tuya    | Gas Sensor TS0204                   | F                  | [2633](../issues/2633)
| Tuyatec (OEM)| RH3040 motion sensor           | blM                |
| Tuyatec (OEM)| RH3052 Temperature sensor      | bHT                |
| Tuyatec (OEM)| RH3001 door/window sensor      | bO                 | [2559](../issues/2559)
| Visonic | MCT-340 E motion/temperature sensor | MT                 | [978](../issues/978)
| Wattle  | ZHMS101 magnetic sensor             | blOTp              | [1667](../issues/1667)
| WAXMAN  | LeakSMART v2                        | bTW                | [2701](../issues/2701)
| Xiaomi  | Aqara motion sensor                 | Mbt, Lbt           |
| Xiaomi  | Aqara water leakage sensor          | Wbt                |
| Xiaomi  | Aqara T1 water leakage sensor SJCGQ12LM | Wbt            | [4440](../issues/4440)
| Xiaomi  | Aqara weather sensor                | Tb, Hb, Pb         |
| Xiaomi  | Aqara door/window sensor            | Obt                |
| Xiaomi  | Aqara T1 door/window sensor MCCGQ12LM | Obt              | [4343](../issues/4343)
| Xiaomi  | Aqara vibration sensor              | Vbt                | [748](../issues/748)
| Xiaomi  | Mi motion sensor                    | Mbt                |
| Xiaomi  | Mi door/window sensor               | Obt                |
| Xiaomi  | Mi light sensor ZB3.0 (lumi.sen_ill.mgl01) | Lb          | [2380](../issues/2380)
| Xiaomi  | Mi temperature/humidity sensor      | Tb, Hb             |
| Xiaomi  | Mi water leakage sensor             | Wbt                |
| Xiaomi  | Mi (Honeywell) smoke sensor         | bFlt               | [152](../issues/152)
| Xiaomi  | Mi (Honeywell) gas sensor           | bClt               | [1182](../issues/1182)
| Zen     | Zigbee thermostat                   | T*                 | [1702](../issues/1702)

<sup>1&thinsp;</sup> The Heiman Siren is exposed as a light for controlling the siren, and as a ZHAAlarm sensor.<br>
<sup>2&thinsp;</sup> The Keen Home Vent is exposed as a light for controlling the level, and as a ZHATemperature and a ZHAPressure sensor.<br>
<sup>3&thinsp;</sup> Work in progress, not fully tested yet.
<sup>4&thinsp;</sup> Device requires usage of zigbee install code to be able to join, which is currently limitedly usable for public.

### Unsupported Sensors

The following sensors are *proposed* for integration, for details please refer to the related GitHub issues.

| Vendor          | Name                                   | Issues
|-----------------|----------------------------------------|-----------------------
|          |                    |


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

### Supported (Wireless) Switches

| Vendor                    | Name                                  | Events | Issues
| ------------------------- | ------------------------------------- | -------|----------------
| Bitron                    | 902010/23 AV2010/23 ZigBee 4-Tasten Fernbedienung | 1002, 2002, 3002, 4002| [2392](../issues/2392)
| Busch-Jaeger              | Control element, 1 gang               | | Supports programming through Phoscon UI and [ZigBee direct binding](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Busch-Jaeger-ZLL-Switch)
| Busch-Jaeger              | Control element, 2 gang               | | Supports programming through Phoscon UI and [ZigBee direct binding](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Busch-Jaeger-ZLL-Switch)
| Busch-Jaeger              | Control element, 4 gang               | | Supports programming through Phoscon UI and [ZigBee direct binding](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Busch-Jaeger-ZLL-Switch)
| Busch-Jaeger              | Transmitter 1-channel                 | | Supports programming through Phoscon UI and [ZigBee direct binding](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Busch-Jaeger-ZLL-Switch)
| Busch-Jaeger              | Transmitter 2-channel                 | | Supports programming through Phoscon UI and [ZigBee direct binding](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Busch-Jaeger-ZLL-Switch)
| Busch-Jaeger              | Transmitter 4-channel                 | | Supports programming through Phoscon UI and [ZigBee direct binding](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Busch-Jaeger-ZLL-Switch)
| dresden elektronik        | Scene Switch                          | 123, 123, 123, 123 |
| dresden elektronik        | Lighting Switch                       | 123, 123, 2, 2, 2, 2 |
| EcoDim                    | 1-gang (ED-10010/11)                  | | [3009](../issues/3009)
| EcoDim                    | 2-gang (ED-10012/13)                  | | [3009](../issues/3009)
| EcoDim                    | 4-gang (ED-10014/15)                  | | [3009](../issues/3009)
| Envilar                   | ZGR904-S Zigbee Fjernbetjening        | | [4269](../issues/4269)
| Eria                      | Smart Wireless Dimming Switch Remote 81825 | | [3383](../issues/3383)
| GIRA                      | Hand-held transmitter <br>(SKU: 243510)<br>Off, On, 1, 2, 3, 4, 5, 6 | <br>123, 123, 2, 2, 2, 2, 2 |
| GIRA                      | Wall transmitter 3-gang <br>(SKU: 2430100)<br>Off, On, 1, 2, 3, 4     | <br>123, 123, 2, 2, 2, 2 |
| Heiman                    | HS1RC-M                               |    | [2697](../issues/2697)
| Heiman                    | RC-EM                                 |    | [3004](../issues/3004)
| Heiman                    | RC-EF-3.0                             |    | [3828](../issues/3828)
| iCasa                     | Pulse 2<br>Off, On                    | <br>123, 123
| iCasa                     | Pulse 4S<br>Off, On, S1, S2           | <br>123, 123, 2, 2
| iCasa                     | Pulse 8S<br>Off, On, S1, S2, S3, S4, S5, S6 | <br>123, 123, 2, 2, 2, 2, 2, 2
| iCasa                     | Remote<br>Off 1, On 1, Off 2, On 2,<br>Off 3, On 3, Off 4, On 4,<br>S1, S2 | <br>123, 123, 123, 123, <br>123, 123, 123, 123, <br>2, 2 | As of v2.05.75.<br>[2541](../issues/2541)
| Iluminize                 | Wall switch 511.524 (ZGRC-TEUR-003)   | [3289](../issues/3289)
| Iluminize                 | portable 4-channel RGBW/RGB+CCT remote control 511.344  |    | [5319](../issues/5319)
| Immax NEO                 | 07046L Keyfob-ZB3.0                   | [2196](../issues/2196)
| innr                      | RC 110<br>On/Off, -, +, S1, S2, S3, S4, S5, S6, <br>On/Off 1, - 1, + 1, <br>..., <br>On/Off 6, - 6, + 6 | <br>2, 123, 123, 2, 2, 2, 2, 2, 2, <br>2, 123, 123, <br>..., <br>2, 123, 123 | As of v2.05.75.<br>[635](../issues/635), [2541](../issues/2541)
| IKEA                      | TRÅDFRI shortcut button               |   | [3495](../issues/3495)
| IKEA                      | SYMFONISK controller<br>Button, RightTurn, LeftTurn | <br>245, 13, 13  |
| IKEA                      | TRÅDFRI dimmer<br>Hard RightTurn, RightTurn,<br>LeftTurn, Hard LeftTurn | <br>2, 2, <br>2, 2  |
| IKEA                      | TRÅDFRI on/off switch                 | 123, 123    | [853](../issues/853) [779](../issues/779)
| IKEA                      | TRÅDFRI open/close remote             | 23, 23    |
| IKEA                      | TRÅDFRI remote control<br>On/Off, Up, Down, Left, Right | <br>12, 123, 123, (1)2(3),  (1)2(3)  | There is a second operation mode which does not send the events 1 and 3 for Left and Right: [2618](../issues/2618), [176](https://github.com/dresden-elektronik/phoscon-app-beta/issues/176)
| JUNG                      | Hand-held transmitter                 | 123, 123, 2, 2, 2, 2, 2, 2 |
| JUNG                      | Transmitter module 4-gang             | 123, 123, 2, 2, 2, 2, 2, 2 |
| Leedarson                 | 6A-RC-ZAB-H0                          |  | [2340](../issues/2340)
| Legrand Netatmo           | Wireless switch 1 Button (0 677 21)   | 13 | Need to use channel 11, read [883](../issues/883)
| Legrand Netatmo           | Wireless Remote Toggle Switch (0 676 94) |  | Need to use channel 11, read [883](../issues/883)
| Legrand Netatmo           | Wireless Roller Shutter Switch (0 6776 46) |  | Need to use channel 11, read [883](../issues/883)
| LIDL (Livarno Lux)        | HG06323 Remote Control                |  | 
| Linkind                   | ZS23000178                            |  | [2321](../issues/2321)
| Lutron                    | Aurora<br>Button, RightTurn, LeftTurn  | <br> 1, 1, 1 | [2305](../issues/2305)
| Müller Licht              | Tint remote control                   |    | [1209](../issues/1209)
| Namron                    | 1CH K2 1-gang (4512701)               | | [3006](../issues/3006)
| Namron                    | 1CH K4 2-gang (4512702)               | | [3006](../issues/3006)
| Namron                    | 4CH K8 4-gang (4512703)               | | [2158](../issues/2158)
| Namron                    | 4CH K8 4-gang (4512721)               | |
| Osram / LEDVANCE          | Lightify / Smart+ Switch              | 123 |[2917](../issues/2917)|
| Osram / LEDVANCE          | Lightify / Smart+ Switch mini         | 123 |[2917](../issues/2917)|
| Philips                   | Hue Dimmer Switch<br>On, Up, Down, Off | <br>0123, 0123, 0123, 0123 |
| Philips                   | Hue Smart Button                      | 0123 |
| Philips                   | Hue Tap<sup>2</sup>                   | custom<sup>1</sup> |
| RGBgenie                  | ZB-5001                               |     | [1256](../issues/1256)
| RGBgenie                  | ZB-5121                               |     | [2732](../issues/2732)
| ubisys                    | Control Unit C4, C4-R                 | 123, 123, 123, 123 |
| ubisys                    | Dimmer D1, D1-R                       | 123, 123 |
| ubisys                    | Switch S1                             | 123
| ubisys                    | Switch S1-R, S2, S2-R                 | 123, 123
| Sengled                   | Smart Light Switch E1E-G7F            |  | [3486](../issues/3486)
| SmartThings               | Button                                | 124 | [993](../issues/993)
| Sonoff                    | SNZB-01                               |  | [2990](../issues/2990)
| Terncy                    | Smart Dial SD-01                      |  | [4728](../issues/4728)
| Trust                     | ZYCT-202<br>On, Up, Down, Off         | 2, 13, 13, 2 |
| Tuya                      | Curtain switch SM-SW101-ZC TS0302     | | [2999](../issues/2999)
| Vimar                     | 14593 (Mains_Power_Outlet_V1.0)       | |
| Xiaomi                    | Aqara smart cube                      | custom<sup>1</sup>  | [138](../issues/138)
| Xiaomi                    | Aqara smart cube T1                   | custom<sup>1</sup>  | 
| Xiaomi                    | Aqara Opple 2-gang                    | 012345, 012345 | As of v2.05.75.<br>[2061](../issues/2061)
| Xiaomi                    | Aqara Opple 4-gang                    | 012345, 012345, 012345, 012345 | As of v2.05.75.<br>[2061](../issues/2061)
| Xiaomi                    | Aqara Opple 6-gang                    | 012345, 012345, 012345, 012345, 012345, 012345 | As of v2.05.75.<br>[2061](../issues/2061)
| Xiaomi                    | Aqara smart wireless switch<br>[WXKG11LM 2016](../wiki/Xiaomi-WXKG11LM-2016) | 2456 |
| Xiaomi                    | Aqara smart wireless switch<br>[WXKG11LM 2018](../wiki/Xiaomi-WXKG11LM-2018) | 1234 | [917](../issues/917)
| Xiaomi                    | Aqara smart wireless switch<br>[WXKG12LM](../wiki/Xiaomi-WXKG12LM) | 12347 |
| Xiaomi                    | Aqara wall switch (single rocker)<br>[WXKG03LM 2016](../wiki/Xiaomi-WXKG03LM-2016)  | 2 |
| Xiaomi                    | Aqara wall switch (single rocker)<br>[WXKG03LM 2018](../wiki/Xiaomi-WXKG03LM-2018)  | 124 | [811](../issues/811) [915](../issues/915)
| Xiaomi                    | Aqara wall switch (single rocker) WXKG03LM 2020 (lumi.remote.b186acn02) | 124 |
| Xiaomi                    | Aqara wall switch (single rocker) WS-USC03 (lumi.switch.b1naus01) | | [3083](../issues/3083)
| Xiaomi                    | Aqara Wireless Remote Switch H1 (Double Rocker) WRS-R02 | | [4842](../issues/4842)
| Xiaomi                    | Aqara wall switch (double rocker)<br>[WXKG02LM 2016](../wiki/Xiaomi-WXKG02LM-2016)<br>Left, Right, Both | <br><br>2, 2, 2
| Xiaomi                    | Aqara wall switch (double rocker)<br>[WXKG02LM 2018](../wiki/Xiaomi-WXKG02LM-2018)<br>Left, Right, Both | <br><br>124, 124, 124| [811](../issues/811)
| Xiaomi                    | Aqara wall switch (double rocker) WXKG02LM 2020 (lumi.remote.b286acn02)<br>Left, Right, Both |<br><br>124, 124, 124 |
| Xiaomi                    | Aqara wall switch (single rocker)<br>[QBKG11LM](../wiki/Xiaomi-Aqara-QBKG11LM) | 24|
| Xiaomi                    | Aqara wall switch (double rocker)<br>[QBKG12LM](../wiki/Xiaomi-Aqara-QBKG12LM)<br>Left, Right, Both | <br><br>24, 24, 24|
| Xiaomi                    | Aqara D1 (single rocker, no neutral wire) QBKG21LM |  | [4198](../issues/4198)
| Xiaomi                    | Aqara D1 (double rocker, no neutral wire) QBKG22LM |  | [4199](../issues/4199)
| Xiaomi                    | Aqara Single Switch Module T1 (with neutral wire) (SSM-U01) |  | [4328](../issues/4328)
| Xiaomi                    | Mi smart home cube                    | custom<sup>1</sup> | [138](../issues/138)
| Xiaomi                    | Mi round smart wireless switch<br>[WXKG01LM](../wiki/Xiaomi-WXKG01LM) | 0123456 10 |
| Xiaomi                    | Aqara H1 EU (single rocker, no neutral wire) WS-EUK01 (lumi.switch.l1aeu1) |  |

<sup>1&thinsp;</sup>  These switches use custom values for `state.buttonevent` please refer to the related GitHub issue pages for more information.
<br><sup>2&thinsp;</sup>  Note that ZGP devices (like the Hue tap and FoH switches that harvest kinetic energy) currently don't work over the mesh network; they need to be in direct range of the coordinator.  Also note that ZGP devices aren't shown in the deCONZ GUI.

### Unsupported Switches

The following switches are *proposed* for integration, for details please refer to the related GitHub issues.

| Vendor          | Name                                  | Issues
|-----------------|---------------------------------------|-----------------------
|                 |                                       | 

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
| Aurora                 | AOne Double Socket UK | Pva             | [2202](../issues/2202)
| Aurora                 | AU-A1ZBR16A           | Cp, Pva         | [4603](../issues/4603)
| Bitron                 | 902010/25             | Cp              |
| Bitron                 | 902010/26             |                 |
| Climax                 | PSM-29ZBS             | Cp              |
| Climax                 | EMD-1ZBS              | Cp              | [3020](../issues/3020)
| Centralite             | 3-Series Smart Outlet (Type F) | Pva              | [4332](../issues/4332)
| Datek                  | Apex Smart Plug       | Pva             | [3943](../issues/3943)
| Develco                | EMIZB-132 <sup>3</sup> | Cp, Pva        | [2127](../issues/2127)
| Develco                | SMRZB-332             | Cp, Pva         | [2464](../issues/2464)
| Develco/frient         | SPLZB-131             | Cp, Pva         |
| Develco/frient         | ZHEMI101              | Cp              | [4337](../issues/4337)
| EDP                    | re:dy plug (ZB-SmartPlug-1.0.0) | Cp    | [3926](../issues/3926)
| Embertec               | BQZ10-AU              | C, Pva          | [2823](../issues/2823)
|eWeLink                 | SA-003                |                 |
| GS (Heiman)            | SKHMP30-I1 Smart Plug | Cp, Pva         | [2453](../issues/2453)
| Heiman                 | SmartPlug             | Cp, Pva         |
| Hive                   | SLP2                  | Cp, Pva         | [2972](../issues/2972)
| Immax Neo              | 07048L                | C, Pva          | [2688](../issues/2688)
| innr                   | SP 120                | C, Pva          |
| innr                   | SP 220                |                 | [2678](../issues/2678)
| IKEA                   | Trådfri Smart Plug    |                 | [779](../issues/779)
| Iluminize              | Zigbee 3.0 Schalt-Aktor Mini          | |
| Legrand Netatmo        | Inwall plug (0 677 25)|                 | Need to use channel 11, read [883](../issues/883)
| Legrand / BTicino      | DIN power consumption module| P         | Need to use channel 11, read [883](../issues/883)
| LIDL (Silvercrest)     | HG06338 Smart USB Extension Lead (EU) | |
| LIDL (Silvercrest)     | HG06337 Smart plug (EU) | |
| Lifecontrol            | MCLH-03               | Cp, Pva         | [1541](../issues/1541)
| MÜLLER-LICHT           | tint Smart Switch (404021) |            |
| Niko                   | 170-33505             | C, Pva          | [2984](../issues/2984)
| Niko                   | 552-80699             | C, P            | [4694](../issues/4694)
| OBLO                   | SPW35Z-D0             | C, Pva          | [3159](../issues/3159)
| OSRAM                  | Smart+ Plug           |                 |
| Philips                | Hue Wall Switch module  |                 |
| Philips                | Hue Smart Plug LOM001 |                 |
| Philips                | Hue Smart Plug LOM004 |                 |
| Plugwise               | 160-01                | Cp              | [1167](../issues/1167)
| Salus                  | Smart Plug (SP600)    | Cp              | [812](../issues/812)
| Salus                  | Smart Plug (SPE600)   | Cp              | [4219](../issues/4219)
| Samotech               | SM308 ZigBee On/Off Switch |            |
| Samotech               | SM314 ZigBee Dimmer Switch |            |
| Samotech               | SM323 ZigBee Rotary Dimmer Switch |     |
| Samsung                | SmartThings IM6001-OTP | Pva            | [2576](../issues/2576)
| Samsung                | SmartThings 7A-PL-Z-J3 | C, P           | [2121](../issues/2121)
| Samsung / Centralite   | Smart Outlet	(3200-Sgb)| Pva            | [819](../issues/819)
| Sercomm / Telstra      | SZ-ESW01-AU Smart Plug | Cp, Pva        | [2496](../issues/2496)
| Sinope                 | SP2610ZB In-Wall plug | Cpva            | [5962](../pull/5962)
| Tuya / Blitzwolf       | TS0121 (SHP-13)       | C, Pva          | [2677](../issues/2677)
| ubisys                 | Control Unit C4, C4-R | Cp, Pva         |
| ubisys                 | Dimmer D1, D1-R <sup>1</sup> | Cp, Pva  |
| ubisys                 | Switch S1, S1-R       | Cp, Pva         |
| ubisys                 | Switch S2, S2-R       | Cp, Pva         |
| Xiaomi                 | Smart Plug            | C, P            |
| Xiaomi                 | Aqara Smart Plug (lumi.plug.maeu01) <sup>3</sup> | C, P            | [2267](../issues/2267)
| Xiaomi                 | Wall Switch <sup>2</sup> | C, P            |
| Xiaomi Mija            | ZNCZ04LM (lumi.plug.mmeu01) | C, Pva            | [2583](../issues/2583)
| Xiaomi                 | Single Switch Module T1 (lumi.switch.n0agl1)<sup>3</sup>  | C, P            |

<sup>1&thinsp;</sup> I'm seeing funny values from my ubisys dimmer - under investigation with ubisys support.<br>
<sup>2&thinsp;</sup> Work in progress, currently works for model `lumi.ctrl_ln2`.<br>
<sup>3&thinsp;</sup> Work in progress, not fully tested yet.

### Unsupported Smart Plugs / In-Wall Switches / Power Meters

The following smart plugs and switches are *proposed* for integration, for details please refer to the related GitHub issues.

| Vendor          | Name                                         | Issues
|-----------------|----------------------------------------------|-----------------------
| Orvibo          | In-wall switch (R11W2Z)                      | [794](../issues/794)
| Smartenit       | Metering Dual-Load 30A Controller (ZBMLC30)  | [792](../issues/792)

## Other supported devices

| Vendor  | Product            | Description  | Remark/Issues  
| - | ---------------------- | --------- | -----------------
|Acova   | Alcantara 2           | Thermostat   | [4298](../issues/4298)
|Axis    | Gear                  | Window Covering | [3057](../issues/3057)
|Bitron  | 902010/29             | Siren        | [3092](../issues/3092)
|Bitron  | 902010/32             | Thermostat   |
|Centralite | 3157100 family     | Thermostat   | [1601](../issues/1601)
|Danalock| V3                    | Doorlock     | [520](../issues/520)
|Danfoss | Ally                  | Thermostat   |
|Danfoss | Icon                  | Thermostat   | [2983](../issues/2983)
|Develco | SIRZB-110             | Siren        | [3350](../issues/3350)
|Drayton Wiser| Radiator Thermostat   | Thermostat   | [4148](../issues/4148)
|eCozy      | Smart Heating Thermostat 1TST | Thermostat   | [2393](../issues/2393)
|Elko    | ESH Plus Super TR RF PH  | Thermostat | [1291](../issues/1291)
|Eurotronic    | Spirit ZigBee    | Thermostat    | [1098](../issues/1098)
|Hive | TRV001    | Valve | [3049](../issues/3049)
|Hive | SLR1b | Active Heating Receiver    |
|Hive | SLR2 | Active Heating Receiver   | [2978](../issues/2978)
|Hive | SLR2b | Active Heating Receiver   | [3234](../issues/3234)
|Hive | SLT2 | Active heating Thermostat| [2979](../issues/2979)
|IKEA     | FYRTUR and KADRILJ smart blinds | Window Covering | [1121](../issues/1121)
|IKEA     | TRÅDFRI Signal Repeater  | Repeater| [1095](../issues/1095)
|Keen Home     | Smart Vent    | Ventilation    | [269](../issues/269)
|Legrand  | ( 0 677 26)  | Shutter switch | Need to use channel 11, read [883](../issues/883)
|OWON     | AC201              | Thermostat   | [3423](../issues/3423)
|Sage     | Bell               | Doorbell     | [2755](../issues/2755)
|Schlage  | Connect Smart Deadbolt B3468 | Doorlock     | [3060](../issues/3060)
|Sercomm  | SZ-SRN12N          | Siren        | [2051](../issues/2051)
|Sinope   | TH1123ZB           | Thermostat   | [2104](../issues/2104)
|Sinope   | TH1124ZB           | Thermostat   | [2104](../issues/2104)
|Sinope   | TH1300ZB           | Thermostat   | [1289](../issues/1289)
|Stelpro  | SORB Orleans fan   | Thermostat   | [3422](../issues/3422)
|Stelpro  | ST218 Thermostat   | Thermostat   | [2307](../issues/2307)
|Stelpro  | STZB402+ Thermostat | Thermostat  | [2945](../issues/2945)
|Vimar    | 14594.0 (Window_Covering_v1.0) | Window Covering |
|Xiaomi   | Aqara smart curtain motor | Window Covering |
|Zen      | Zigbee thermostat  | Thermostat   | [1702](../issues/1702)

The following smart plugs and switches are *proposed* for integration, for details please refer to the related GitHub issues.
| Vendor  | Product            | Description  | Remark/Issues  
| - | ---------------------- | --------- | -----------------
|Hampton Bay | Fan Module | Fan | [932](../issues/932) Fan low/med/hi & light work. 4th "Smart Speed" mode does not.
|Xiaomi   | Aqara smart curtain motor B1 | Window Covering | [1654](../issues/1654)
