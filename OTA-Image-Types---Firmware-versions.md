## Philips Hue (Signify)

Manufacturer code: **0x100B**

Signify doesn't provide their firmware for use with other ZigBee gateways than the Hue bridge. The communication between the bridge and the server hosting the firmware files is encrypted, so we cannot get an overview of the files available automatically. To find the firmware files, you need to sniff the traffic from the Hue bridge to the Internet, as it downloads the files. Unfortunately, the bridge will only download firmware files for connected devices with outdated firmware. For details, see issue [#10](https://github.com/dresden-elektronik/deconz-ota-plugin/issues/10) in the OTAU plugin repository.

Note that for powered Philips/Signify devices that support both ZigBee and Bluetooth (such as the filament bulb LWA004), it is possible to update the firmware of these devices using a mobile phone and the Philips Hue Bluetooth app. This can be done while the device is already configured/seen in DeConz. In order to refresh the firmware information shown in DeConz/Phoscon, one needs to re-read the cluster information in DeConz. That way, these devices can be updated without knowlegde of the actual download link for the latest firmware.

| Product Code(s)                     | Image type | Product(s)                                                              | Observed FW Version(s)                       | OTAU via DeCONZ |
|-------------------------------------|------------|-------------------------------------------------------------------------|----------------------------------------------|-----------------|
|                                     | 0x0103     | Gamut-A Color light                                                     |                                              |                 |
| LTW001 LCT007                       | 0x0104     | Gamut-B  Extended color light E27 White Ambience                        | 5.127.1.26420, 5.105.0.21536, [5.130.1.30000](http://fds.dc1.philips.com/firmware/ZGB_100B_0104/1107326256/ConnectedLamp-Atmel_0104_5.130.1.30000_0012.sbl-ota), 67.88.1  |                 |
| LWB004 LWB006                       | 0x0105     | Dimmable light                                                          | [5.130.1.30000](http://fds.dc1.philips.com/firmware/ZGB_100B_0105/1107326256/WhiteLamp-Atmel-Target_0105_5.130.1.30000_0012.sbl-ota)  |                 |
| LLC010                              | 0x0108     | Living Colors Iris                                                        | 67.88.1                                    |                 |
| LLC020                              | 0x0108     | Hue Go (1st rev)                                                        |                                              |                 |
| RWL020 RWL021                              | 0x0109     | Dimmer switch                                                           | [6.1.1.28573](http://fds.dc1.philips.com/firmware/ZGB_100B_0109/1107324829/Switch-ATmega_6.1.1.28573_0012.sbl-ota)                          | ✅               |
| LST002                              | 0x010b     | LightStrip plus (original Philips version, detachable strip, fixed power cord, smaller case, blue retail packaging) | [5.130.1.30000](http://fds.dc1.philips.com/firmware/ZGB_100B_010B/1107326256/ModuLum-ATmega_010B_5.130.1.30000_0012.sbl-ota) |                 |
| LCT010 LCT012 LCT015 LTW012 LWB010 LTW010 LTW013 | 0x010c     | E14 Candle White & Color E27 White & Color E14 White Ambience E27 White GU10 White Ambience | 1.29.0_r21169, [1.50.2_r30933](http://fds.dc1.philips.com/firmware/ZGB_100B_010C/16783874/100B-010C-01001A02-ConfLight-Lamps_0012.zigbee), [1.88.1](http://fds.dc1.philips.com/firmware/ZGB_100B_010C/16785664/100B-010C-01002100-ConfLight-Lamps_0012.zigbee)                 | ✅               |
| SML001                              | 0x010d     | Hue Motion Sensor                                                       | [6.1.1.27575](http://fds.dc1.philips.com/firmware/ZGB_100B_010D/1107323831/Sensor-ATmega_6.1.1.27575_0012.sbl-ota)                                  | ✅               |
| LTC001 LTC011 LTC013 LCF003 LCT020  LCT024 LTP002 | 0x010e     | Aurelle Panels Signes Playbar & Being White Ambiance Amaze                    | 1.16.1_r19181, 1.30.4_r23032, 1.46.13_r26312, [1.50.2_r30933](http://fds.dc1.philips.com/firmware/ZGB_100B_010E/16783620/100B-010E-01001904-ConfLight-ModuLum_0012.zigbee) | ✅               |
| LST002                              | 0x010f     | LightStrip plus (Signify version, fixed strip, detachable power cord, bigger case, purple retail packaging) | [1.50.2_r30933](http://fds.dc1.philips.com/firmware/ZGB_100B_010F/16779778/100B-010F-01000A02-ConfLight-LedStrips_0012.zigbee), 67.88.1 |                 |
| LOM006                              | 0x011a     | SmartPlug | 1.72.5_h5CDEB6E, [1.76.11](https://firmware.meethue.com/storage/100b-11a/16778754/307362cd-5f4f-40a1-a205-7d871cfcde1a/100B-011A-01000602-SmartPlug-EFR32MG21.zigbee) | ✅               |
| 3261031P6                              | 0x0111     | White ambiance being ceiling light                                                           | [16783360](http://fds.dc1.philips.com/firmware/ZGB_100B_0111/16783360/100B-0111-01001800-ConfLight-ModuLum-EFR32MG13.zigbee)                                | ✅               |
| LCA001 LWA001                             | 0x0112     | Hue White Ambiance / Color A60 E27 Bluetooth                                                            | 1.53.3_r27175, [1.76.10](http://fds.dc1.philips.com/firmware/ZGB_100B_0112/16784128/100B-0112-01001B00-ConfLightBLE-Lamps-EFR32MG13.zigbee)                                |                 |
| LCG002 LTE002                             | 0x0114     | Bluetooth GU10                                                          | 1.55.7_r28193, [1.65.9_hB3217DF4](http://fds.dc1.philips.com/firmware/ZGB_100B_0114/16780032/100B-0114-01000B00-ConfLightBLE-Lamps-EFR32MG21.zigbee), [1.65.11_hB798F2B](http://fds.dc1.philips.com/firmware/ZGB_100B_0114/16780804/100B-0114-01000E04-ConfLightBLE-Lamps-EFR32MG21.zigbee)                               | ✅               |
|                                     | 0x0116     | Hue Button                                                              | [2.30.0_r30777](http://fds.dc1.philips.com/firmware/ZGB_100B_0116/33562112/100B-0116-02001E00-Switch-EFR32MG13.zigbee)                                 |                 |
| LCL003 LCL001 | 0x0117 | Hue Outdoor Lightstrip with Bluetooth, Hue Lightstrip Plus (with Bluetooth)  | 1.66.6_h2048EED, [1.76.3](http://fds.dc1.philips.com:80/firmware/ZGB_100B_0117/16780032/100B-0117-01000B00-ConfLightBLE-ModuLum-EFR32MG21.zigbee), [1.76.6](http://fds.dc1.philips.com:80/firmware/ZGB_100B_0117/16780288/100B-0117-01000C00-ConfLightBLE-ModuLum-EFR32MG21.zigbee),  [1.76.11](http://fds.dc1.philips.com/firmware/ZGB_100B_0117/16784640/100B-0117-01001D00-ConfLightBLE-ModuLum-EFR32MG21.zigbee) | ✅               |




## Osram Lightify

Manufacturer code: **0x110C**

Download-URL: https://update.ledvance.com/firmware-overview

| Product Code(s) | Image type | Product(s)  | Observed FW Version(s) | OTAU via DeCONZ |
|-----------------|------------|-------------|------------------------|-----------------|
| Classic B40 TW  | 0x0014     | Lightify Classic B40 TW 6W E14 | V1.05.10 | ✅       |
| Classic A60 W   | 0x0013     | Lightify Classic A60 W 8W E27 | V1.05.10 | ✅       |
| PAR16 50 TW     | 0x0003     | Lightify PAR16 50 TW 6W GU10 | V1.05.10 | ✅          |
| Plug 01         | 0x0027     | On/Off plug | V1.05.09               | ✅              |
| Surface Light W �C | 0x0009     | Osram Lightify Surface Light W28 | V1.05.10 | ✅        |

## IKEA

Manufacturer code: **0x117C**

Download-URL: http://fw.ota.homesmart.ikea.net/feed/version_info.json

Download-URL (Test/Beta-Version): http://fw.test.ota.homesmart.ikea.net/feed/version_info.json

| Latest OTA Name              | Image Type   | Product String in FW                             | Latest FW Version |
| ---------------------------- | ------------ | ------------------------------------------------ | ----------------- |
| tradfri_control_outlet       | 0x1101 4353  | TRÅDFRI control outlet (E1603)                   | 2.0.024 ✅        |
| tradfri_signal_repeater      | 0x1102 4354  | TRÅDFRI signal-repeater (E1746)                  | 2.2.005 ✅        |
| tradfri_ NA *1               | 0x1103 4355  | KNYCKLAN Receiver (E1842)                        | 2.3.024 ⭕ *1     |
| tradfri_connected_blind      | 0x1187 4487  | TRÅDFRI KADRILJ roller blind (E1752-140)         | 2.2.009 ✅        |
| tradfri_controller           | 0x11C1 4545  | TRADFRI remote control (E1524)                   | 2.3.014 ✅        |
| tradfri_switch_basic         | 0x11C2 4546  | TRÅDFRI wireless dimmer (ICTC-G-1)               | 2.3.028 ✅        |
| tradfri_motion_sensor        | 0x11C4 4548  | TRÅDFRI motion sensor (E1525)                    | 1.2.214 ✅        |
| tradfri_onoff_shortcut_contr | 0x11C5 4549  | TRÅDFRI on/off switch (E1743)                    | 2.2.010 ✅        |
| tradfri_shortcut_button      | 0x11C6 4550  | TRADFRI SHORTCUT Button (E1812)                  | 2.3.015 ✅        |
| tradfri_motion_sensor_2      | 0x11C8 4552  | TRÅDFRI motion sensor (E1525)                    | 2.0.022 ✅        |
| tradfri_ NA *1               | 0x11C9 4553  | KNYCKLAN Open/Close remote (E1841)               | 2.3.019 ⭕ *1     |
| tradfri_dimmer               | 0x11CA 4554  | SYMFONISK Sound Controller (E1744)               | 2.1.024 ✅        |
| tradfri_light_basic          | 0x2101 8449  | TRÅDFRI bulb E27 opal 1000lm (LED1622G12E27EU)   | 1.2.214 ✅        |
| tradfri_bulb_ws              | 0x2201 8705  | TRADFRI bulb E14 WS opal 400lm                   | 2.3.050 ✅        |
| tradfri_bulb_ws              | 0x2202 8706  | TRADFRI bulb E27 WS clear 950lm                  | 2.3.050 ✅        |
| tradfri_bulb_ws              | 0x2203 8707  | TRADFRI bulb GU10 WS 400lm                       | 2.3.050 ✅        |
| tradfri_wrgb                 | 0x2801 10241 | TRÅDFRI bulb E27 CWS opal 600lm (LED1624G9E27EU) | 1.3.013 ✅        |
| tradfri_ ?                   | 0x2802 10242 | TRÅDFRI bulb E27 CWS 806lm (LED1924G9E27EU)      | 1.0.021 ✅        |
| tradfri_light_ansluta_basic  | 0x4101 16641 | TRADFRI transformer 10W (ICPSHC2410EUIL1)        | 1.2.245 ✅        |
| tradfri_bulb_w               | 0x4103 16643 | TRADFRI bulb E27 W opal 1000lm (LED1622G12E27EU) | 2.3.050 ✅        |
| tradfri_light_lp             | 0x4201 16897 | FLOALT panel WS 30x30 (FLOALT EU)                | 1.2.224 ✅        |
| tradfri_light_hp             | 0x4202 16898 | FLOALT panel WS 60x60 (FLOALT EU)                | 2.3.068 ✅        |
| tradfri_sy5882_driver_ws     | 0x4203 16899 | FLOALT panel WS 30x30 (PG2ZBID12C0400P)          | 2.0.029 ✅        |
| tradfri_sy5882_bulb_ws       | 0x4204 16900 | TRÅDFRI bulb GU10 WS 400lm                       | 2.0.029 ✅        |
| tradfri_sy5882_unified       | 0x4205 16901 | FLOALT panel WS 30x30 (FLOALT NA)                | 2.3.050 ✅        |
| tradfri_cv_cct_unified       | 0x4206 16902 | FLOALT panel WS 30x30 (FLOALT NA)                | 2.3.050 ✅        |

✅ = OTA updating is working in deCONZ.   
⭕ *1 = Device is known but no OTA is yet released and all information is not revealed.

## dresden elektronik

Manufacturer code: **0x1135**

| Product Code(s) | Image type | Product(s)  | Observed FW Version(s) | OTAU via DeCONZ |
|-----------------|------------|-------------|------------------------|-----------------|
|Phoscon FLS-M   | 0x000D     | Phoscon FLS-M| [0x01010106](https://deconz.dresden-elektronik.de/otau/1135-000D-01010106-FLS-M.zigbee) | ✅              |
|Phoscon Hive   | 0x0101     | Phoscon Hive| [0x0020001B](https://deconz.dresden-elektronik.de/otau/1135-0101-0020001B-Hive.zigbee) | ✅              |
|Phoscon Kobold   | 0x0100     | Phoscon Kobold | [0x1000002A](https://deconz.dresden-elektronik.de/otau/1135-0100-1000002A-Kobold.zigbee) | ✅              |
| FLS-PP3         | 0x0000     | FLS-PP lp   | [0x201000F8](https://deconz.dresden-elektronik.de/otau/1135-0000-201000F8-FLS-PP3_RGBW_16Mhz.zigbee)             | ✅              |
| FLS-CT          | 0x0009     | FLS-CT lp   | [0x201000F8](https://deconz.dresden-elektronik.de/otau/1135-0009-201000F8-FLS-CT_16Mhz.zigbee)             | ✅              |
| FLS-A lp         | 0x0004     | FLS-A lp   | [0x201000E9](https://deconz.dresden-elektronik.de/otau/1135-0004-201000E9-FLS-A2_MD.zigbee)             | ✅              |
| Lighting Switch  | 0x0005     | Lighting Switch | [0x0202001C](https://deconz.dresden-elektronik.de/otau/1135-0005-0202001C-JUTA.zigbee)             | ✅              |
| Scene Switch    | 0x0005     | Scene Switch | [0x0202001C](https://deconz.dresden-elektronik.de/otau/1135-0005-0202001C-JUTA.zigbee)             | ✅              |

## Sengled

Manufacturer code: **0x1160**

| Product Code(s)                     | Image type | Product(s)                                                              | Observed FW Version(s)                       | OTAU via DeCONZ |
|-------------------------------------|------------|-------------------------------------------------------------------------|----------------------------------------------|-----------------|
| E12-N14                       | 0x0003     | Smart LED Light Bulb BR30 Dimmable                        | [0.0.9](http://us-fm.cloud.sengled.com:8000/sengled/zigbee/firmware/RDL2016091_1_E11-G13_V0.0.9_20170921_release.ota)  |                 |
| E1C-NB6                       | 0x0834     | Smart Plug Outlet with Timer Function                        | [0.0.22](http://us-fm.cloud.sengled.com:8000/sengled/zigbee/firmware/RDS2017028_E1C-NB6_V0.0.22_20180314.ota)  |                 |
| E11-N1EA                       | 0x03EC     | Smart LED Multicolor Bulb                        | [0.0.49](http://us-fm.cloud.sengled.com:8000/sengled/zigbee/firmware/1542704530003_RDS2017007_E11-N1EA_V0.0.49_20181026_release.ota)  |                 |
| E11-G13                       | 0x0003     | Smart LED Soft White A19                        | [0.0.9](http://us-fm.cloud.sengled.com:8000/sengled/zigbee/firmware/RDL2016091_1_E11-G13_V0.0.9_20170921_release.ota)  |                 |
| E1G-G8E                       | 0x0005     | Smart LED Multicolor Light Strip                        | [0.0.10](http://us-fm.cloud.sengled.com:8000/sengled/zigbee/firmware/1554860326863_RDS2018021_E1G-G8E_V10_20190405_release.ota)  |                 |
| E11-U2E                       | 0x03F9     | Element Color Plus E27                        | [0.0.42](http://us-fm.cloud.sengled.com:8000/sengled/zigbee/firmware/1555679540244_RDS2017009_E11_U2E_V42_20190418_release.ota)  |                 |
| E11-U3E                       | 0x03F9    | Sengled Element Color Plus B22                        | [0.0.42](http://us-fm.cloud.sengled.com:8000/sengled/zigbee/firmware/1555679569017_RDS2017008_E11_U3E_V42_20190418_release.ota)  |                 |
| Z01-A19NAE26                       | 0x0001    | Sengled Element Color                        | [0.0.46](http://us-fm.cloud.sengled.com:8000/sengled/zigbee/firmware/RDS2014011_Z01-A19_V0.0.46_20171028_release.ota)  |                 |

## Lutron

Manufacturer code: **0x1144**

| Product Code(s)                     | Image type | Product(s)                                                              | Observed FW Version(s)                       | OTAU via DeCONZ |
|-------------------------------------|------------|-------------------------------------------------------------------------|----------------------------------------------|-----------------|
| Z3-1BRL-WH-L0                       | 0x0000     | Aurora Smart Dimmer                        | [3.4](http://fds.dc1.philips.com/firmware/ZGB_1144_0000/3040/Superman_v3_04_Release_3040.ota)  |                 |

## Busch-Jaeger

Manufacturer code: **0x112E**

The ZLL switches from Busch-Jaeger have upgradable firmware. The firmware can be extracted from the Windows Upgrade Tool provided by Busch-Jaeger with the following steps:

1. Download the [Upgrade Tool](https://www.busch-jaeger.de/bje/software/Zigbee_Software/BJE_ZLL_Update_Tool_Setup_V1_2_0_Windows_Version.exe).
2. Extract the contents of the *.exe file with 7zip (`7z x BJE_ZLL_Update_Tool_Setup_V1_2_0_Windows_Version.exe`).
3. Navigate to the `device/` folder and get the firmware images.

| Product Code(s)                       | Image type | Product(s)                                                                     | Observed FW Version(s)                              | OTAU via DeCONZ |
|---------------------------------------|------------|--------------------------------------------------------------------------------|-----------------------------------------------------|-----------------|
| BJ 6737-xx, 6736-xx, 6735-xx          |   0x0001   | ZigBee Light Link control element (mounted on realais, dimmer or power supply) | 1.2.0 (112E_0001_1.2.0_20161209_RockerMains.zigbee) |                 |
| BJ 6737/01-xx, 6736/01-xx, 6735/01-xx |   0x0002   | ZigBee Light Link wall-mounted transmitter (battery operated)                  | 1.2.0 (112E_0002_1.2.0_20161222_RockerBatt.zigbee)  |                 |
| BJ 6717-84                            |   0x0004   | ZigBee Light Link plugin unit                                                  | 1.1.0 (112E_0004_1.1.0_20161126_PluginUnit.zigbee)  |                 |

## Ubisys

Manufacturer code: **0x10F2**

https://www.ubisys.de/en/support/firmware/

| Product Code(s)                       | Image type | Product(s)                                                                     | Observed FW Version(s)                              | OTAU via DeCONZ |
|---------------------------------------|------------|--------------------------------------------------------------------------------|-----------------------------------------------------|-----------------|
| ubisys C4 | 0x7b29 -> 0x7b39| Control Unit C4 | [Firmware Version 1.9.3, ubisys Zigbee Stack 2.2.1](https://www.ubisys.de/wp-content/uploads/10F2-7B29-0000-0004-01930221-spo-fmi4.ota.zigbee) |1.9.4 ✅ -> 2.0.0 ✅ |
| ubisys D1 | | Universal Dimmer D1 | [Firmware Version 1.9.3, ubisys Zigbee Stack 2.0.14](https://www.ubisys.de/wp-content/uploads/10F2-7B21-0000-0006-0193020E-spo-fmd.ota.zigbee) | |
| ubisys D1-R | | Universal Dimmer D1-R | [Firmware Version 1.9.4, ubisys Zigbee Stack 2.0.14](https://www.ubisys.de/wp-content/uploads/10F2-7B28-0000-0004-0194020E-spo-rmd.ota.zigbee) | |
| ubisys J1 | | Shutter Control J1 | [Firmware Version 1.9.1, ubisys Zigbee Stack 2.0.13](https://www.ubisys.de/wp-content/uploads/10F2-7B04-0000-0007-0191020D-spo-fmsh.ota1.zigbee) | |
| ubisys J1-R | | Shutter Control J1-R | [Firmware Version 1.9.1, ubisys Zigbee Stack 2.0.13](https://www.ubisys.de/wp-content/uploads/10F2-7B07-0000-0004-0191020D-spo-rmsh.ota1.zigbee) | |
| ubisys R0 | | Router R0 | [Firmware Version 1.9.3, ubisys Zigbee Stack 2.0.13](https://www.ubisys.de/wp-content/uploads/10F2-7B0A-0000-0005-0193020D-m7b-r0.ota1.zigbee) | |
| ubisys S1 | | Power Switch S1 | [Firmware Version 1.9.2, ubisys Zigbee Stack 2.0.13 (Hardware Revision < 2)](https://www.ubisys.de/wp-content/uploads/10F2-7B02-0000-0001-0192020D-spo-fms.ota1.zigbee) | |
| ubisys S1 | | Power Switch S1 | [Firmware Version 1.9.2, ubisys Zigbee Stack 2.0.13 (Hardware Revision >= 2)](https://www.ubisys.de/wp-content/uploads/10F2-7B02-0002-0007-0192020D-spo-fms.ota1.zigbee) | |
| ubisys S1-R | | Power Switch S1-R | [Firmware Version 1.9.1, ubisys Zigbee Stack 2.0.13](https://www.ubisys.de/wp-content/uploads/10F2-7B05-0000-0004-0191020D-spo-rms.ota1.zigbee) | |
| ubisys S2 | 0x7B03 -> 0x7b23 | Power Switch S2 | [Firmware Version 1.9.1, ubisys Zigbee Stack 2.0.13](https://www.ubisys.de/wp-content/uploads/10F2-7B03-0000-0006-0191020D-spo-fms2.ota1.zigbee) | 1.9.2 ✅ -> 2.0.0 ✅        |
| ubisys S2-R / BEGA 71 022 | 0x7b26 -> 0x7b36| Power Switch S2-R | [Firmware Version 1.9.1, ubisys Zigbee Stack 2.0.13](https://www.ubisys.de/wp-content/uploads/10F2-7B06-0000-0004-0191020D-spo-rms2.ota1.zigbee) |  1.9.2 ✅ -> 2.0.0 ✅ |
| ubisys H10 | | Heating Regulator H10 | [Firmware Version 1.9.0, ubisys Zigbee Stack 2.1.0](https://www.ubisys.de/wp-content/uploads/10F2-7B0B-0000-0001-01900210-m7b-h10.ota1.zigbee) | |
| ubisys LD6 | | Lighting Driver LD6 | [Firmware Version 1.0.1, ubisys Zigbee Stack 3.0.0](https://www.ubisys.de/wp-content/uploads/10F2-7B2C-0000-0001-01010300-ld6.ota.zigbee) | |
| ubisys H1  | | Heating Regulator H1  | [Firmware Version 1.1.12, ubisys Zigbee Stack 3.0.0](https://www.ubisys.de/wp-content/uploads/10F2-7B0D-0000-0001-011C0300-m7b-h1.ota.zigbee) | |

## Danfoss

Manufacturer code: **0x1246**

https://www.danfoss.com/en/products/dhs/smart-heating/smart-heating/danfoss-ally/danfoss-ally-support/#tab-approvals

| Product Code(s)                       | Image type | Product(s)                                                                     | Observed FW Version(s)                              | OTAU via DeCONZ |
|---------------------------------------|------------|--------------------------------------------------------------------------------|-----------------------------------------------------|-----------------|
| eTRV0100 | 0x0100  | Danfoss Ally | [Firmware Version 1.18.0](https://files.danfoss.com/download/Heating/Ally/Danfoss%20Ally%20Radiator%20Thermostat%201.18%20OTA%20file%2001122021.zip) | ✅ |


## Eurotronic

https://github.com/EUROTRONIC-Technology/Spirit-ZigBee/releases

## Salus / Computime

https://eu.salusconnect.io/demo/default/status/firmware?timestamp=0