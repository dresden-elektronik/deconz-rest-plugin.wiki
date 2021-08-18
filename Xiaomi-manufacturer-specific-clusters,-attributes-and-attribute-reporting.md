## Cluster FCC0 (Lumi)

| Attribute | Data type               | Access | Description              |
| --------- | ----------------------- | ------ | ------------------------ |
| 0002      | Unsigned 16-bit integer | rw     | Power outages            |
| 0003      | 8-bit Enumeration       | rw     | Unknown                  |
| 0006      | Octed String            | rw     | Unknown                  |
| 0007      | Octed String            | rw     | Unknown                  |
| 0008      | Octed String            | w      | Unknown                  |
| 0009      | Unsigned 8-bit integer  | rw     | Switch mode for Opple    |
| 00F3      | Unsigned 8-bit integer  | rw     | Unknown                  |
| 00F5      | Unsigned 32-bit integer | rw     | Unknown                  |
| 00F6      | Unsigned 16-bit integer | rw     | Reporting Interval       |
| 00FA      | Boolean                 | rw     | Unknown                  |
| 00FC      | Boolean                 | rw     | Unknown                  |
| 00FE      | Character String        | rw     | Serial Number            |
| 00FF      | Octed String            | w      | Unknown                  |
| 0100      | Unsigned 8-bit integer  | rw     | Unknown                  |
| 0200      | Unsigned 8-bit integer  | rw     | Lock for physical button |
| 0201      | Boolean                 | rw     | Restore Power on Outage  |
| 0202      | Boolean                 | rw     | Auto-off after 20m below 2W |
| 0203      | Boolean                 | rw     | Device LED off           |
| 0204      | Single precision        | rw     | Min. Power Change for Report (W) |
| 0205      | Unsigned 8-bit integer  | rw     | Unknown                  |
| 0206      | Single precision        | rw     | Power Threshold for Auto-off |
| 0207      | Boolean                 | r      | Consumer connected       |
| 020B      | Single precision        | rw     | Max. Load exceeded at (in W) |
| F000      | Unsigned 8-bit integer  | rw     | Unknown                  |
| FFFD      | Unsigned 16-bit integer | rw     | Unknown                  |

## Xiaomi Aqara door sensor  (lumi.sensor_magnet.aq2)



### Technical reporting details
| Attribute | (Manufacturer specific) Cluster | Endpoint | Data type        | Typical length in bytes |
| --------- | ------------------------------- | -------- | ---------------- | ----------------------- |
| FF01      | 0000                            | 1        | Character String | 29                      |

### Reported data
| Tag (hex)| Data type (hex) | Data type | Value (hex) | Value | Description |
| -------- | --------------- | --------- | ----------- | ----- | ----------- |
| 01 | 21 | Unsigned 16-bit integer | d10b | 3025 | Battery |
| 03 | 28 | Signed 8-bit integer | 15 | 21 | Device temperature |
| 04 | 21 | Unsigned 16-bit integer | a813 | 5032 | Unknown |
| 05 | 21 | Unsigned 16-bit integer | a200 | 162 | RSSI dB |
| 06 | 24 | Unsigned 40-bit integer | 0300000000 |   | LQI |
| 0a | 21 | Unsigned 16-bit integer | c96b | 27593 | Parent NWK |
| 64 | 10 | Boolean | 01 | True | Open/closed |




## Xiaomi Aqara door sensor  (lumi.sensor_motion.aq2)



### Technical reporting details
| Attribute | (Manufacturer specific) Cluster | Endpoint | Data type        | Typical length in bytes |
| --------- | ------------------------------- | -------- | ---------------- | ----------------------- |
| FF01      | 0000                            | 1        | Character String | 33                      |

### Reported data
| Tag (hex)| Data type (hex) | Data type | Value (hex) | Value | Description |
| -------- | --------------- | --------- | ----------- | ----- | ----------- |
| 01 | 21 | Unsigned 16-bit integer | d10b | 3025 | Battery |
| 03 | 28 | Signed 8-bit integer | 15 | 21 | Device temperature |
| 04 | 21 | Unsigned 16-bit integer | a813 | 5032 | Unknown |
| 05 | 21 | Unsigned 16-bit integer | a200 | 162 | RSSI dB |
| 06 | 24 | Unsigned 40-bit integer | 0300000000 |   | LQI |
| 0a | 21 | Unsigned 16-bit integer | c96b | 27593 | Parent NWK |
| 64 | 10 | Boolean | 01 | True | On/off |
| 0b | 21 | Unsigned 16-bit integer | 0700 | 7 | Light level |



## Xiaomi smart plug  (lumi.plug)


### Technical reporting details
| Attribute | (Manufacturer specific) Cluster | Endpoint | Data type        | Typical length in bytes |
| --------- | ------------------------------- | -------- | ---------------- | ----------------------- |
| FF01      | 115F                            | 1        | Character String | 43                      |

### Reported data
| Tag (hex)| Data type (hex) | Data type | Value (hex) | Value | Description |
| -------- | --------------- | --------- | ----------- | ----- | ----------- |
| 64 | 10 | Boolean | 01 | True | on/off |
| 03 | 28 | Signed 8-bit integer | 26 | 38 | Device temperature |
| 98 | 39 | Single precision | 00000000 | 0 | Power |
| 95 | 39 | Single precision | e416093e | 0.1338764 | Consumption |
| 05 | 21 | Unsigned 16-bit integer | 0012 | 18 | RSSI dB |
| 9a | 20 | Unsigned 8-bit integer | 00 | 0 | Unknown |
| 08 | 21 | Unsigned 16-bit integer | 1322 | 4898 | Unknown |
| 07 | 21 | Unsigned 64-bit integer | 0000000000000000 | 0 | Unknown |
| 09 | 21 | Unsigned 16-bit integer | 0100 | 256 | Unknown |




## Xiaomi Switch  (lumi.)



### Technical reporting details
| Attribute | (Manufacturer specific) Cluster | Endpoint | Data type        | Typical length in bytes |
| --------- | ------------------------------- | -------- | ---------------- | ----------------------- |
| FF01      | 0000                            | 1        | Character String | 26                      |

### Reported data
| Tag (hex)| Data type (hex) | Data type | Value (hex) | Value | Description |
| -------- | --------------- | --------- | ----------- | ----- | ----------- |
| 01 | 21 | Unsigned 16-bit integer | d10b | 3025 | Battery |
| 03 | 28 | Signed 8-bit integer | 15 | 21 | Device temperature |
| 04 | 21 | Unsigned 16-bit integer | a813 | 5032 | Unknown |
| 05 | 21 | Unsigned 16-bit integer | a200 | 162 | RSSI dB<sup>1&thinsp;</sup> |
| 06 | 24 | Unsigned 40-bit integer | 0300000000 |   | LQI<sup>1&thinsp;</sup> |
| 0a | 21 | Unsigned 16-bit integer | c96b | 27593 | Parent NWK |





## Xiaomi Aqara water leak sensor  (lumi.sensor_wleak.aq1)



### Technical reporting details
| Attribute | (Manufacturer specific) Cluster | Endpoint | Data type        | Typical length in bytes |
| --------- | ------------------------------- | -------- | ---------------- | ----------------------- |
| FF01      | 0000                            | 1        | Character String | 34                      |

### Reported data
| Tag (hex)| Data type (hex) | Data type | Value (hex) | Value | Description |
| -------- | --------------- | --------- | ----------- | ----- | ----------- |
| 01 | 21 | Unsigned 16-bit integer | d10b | 3025 | Battery |
| 03 | 28 | Signed 8-bit integer | 15 | 21 | Device temperature |
| 04 | 21 | Unsigned 16-bit integer | a813 | 5032 | Unknown |
| 05 | 21 | Unsigned 16-bit integer | a200 | 162 | RSSI dB<sup>1&thinsp;</sup> |
| 06 | 24 | Unsigned 40-bit integer | 0300000000 |   | LQI<sup>1&thinsp;</sup> |
| 08 | 21 | Unsigned 16-bit integer | 0402 | 516 | Unknown |
| 0a | 21 | Unsigned 16-bit integer | 1e67 | 26398 | Parent NWK |




## Xiaomi Aqara weather sensor WSDCGQ11LM (lumi.weather)



### Technical reporting details
| Attribute | (Manufacturer specific) Cluster | Endpoint | Data type        | Typical length in bytes |
| --------- | ------------------------------- | -------- | ---------------- | ----------------------- |
| FF01      | 0000                            | 1        | Character String | 37                      |

### Reported data
| Tag (hex)| Data type (hex) | Data type | Value (hex) | Value | Description |
| -------- | --------------- | --------- | ----------- | ----- | ----------- |
| 01 | 21 | Unsigned 16-bit integer | 8b0b | 2955 | Battery |
| 04 | 21 | Unsigned 16-bit integer | a843 | 17320 | Unknown |
| 05 | 21 | Unsigned 16-bit integer | 2b00 | 43 | RSSI dB<sup>1&thinsp;</sup> |
| 06 | 24 | Unsigned 40-bit integer | 0300000000 |   | LQI<sup>1&thinsp;</sup> |
| 0a | 21 | Unsigned 16-bit integer | c96b | 27593 | Parent NWK |
| 64 | 29 | Signed 16-bit integer | b001 | 432 | Temperature |
| 65 | 21 | Unsigned 16-bit integer | f719 | 6647 | Humidity |
| 66 | 2b | Signed 32-bit integer | 4a8f0100 | 102218 | Pressure |





## Xiaomi Aqara magic cube MFKZQ01LM (lumi.sensor_cube.aqgl01)



### Technical reporting details
| Attribute | (Manufacturer specific) Cluster | Endpoint | Data type        | Typical length in bytes |
| --------- | ------------------------------- | -------- | ---------------- | ----------------------- |
| FF01      | 0000                            | 1        | Character String | 42                      |

### Reported data
| Tag (hex)| Data type (hex) | Data type | Value (hex) | Value | Description |
| -------- | --------------- | --------- | ----------- | ----- | ----------- |
| 01 | 21 | Unsigned 16-bit integer | 8b0b | 2955 | Battery |
| 03 | 28 | Signed 8-bit integer | 17 | 23 | Device temperature |
| 04 | 21 | Unsigned 16-bit integer | a843 | 17320 | Unknown |
| 05 | 21 | Unsigned 16-bit integer | 2b00 | 43 | RSSI dB<sup>1&thinsp;</sup> |
| 06 | 24 | Unsigned 40-bit integer | 0300000000 |   | LQI<sup>1&thinsp;</sup> |
| 0a | 21 | Unsigned 16-bit integer | a900 | 169 | Parent NWK |
| 97 | 21 | Unsigned 16-bit integer | 0000 | 0 | Gesture counter<sup>1&thinsp;</sup> |
| 98 | 21 | Unsigned 16-bit integer | 0c08 | 2060 | Gesture counter<sup>1&thinsp;</sup> |
| 99 | 21 | Unsigned 16-bit integer | bb07 | 1979 | Gesture counter<sup>1&thinsp;</sup> |
| 9a | 21 | Unsigned 16-bit integer | 0300 | 3 | Gesture counter<sup>1&thinsp;</sup> |



## Xiaomi   (lumi.ctrl_ln2)



### Technical reporting details
| Attribute | (Manufacturer specific) Cluster | Endpoint | Data type        | Typical length in bytes |
| --------- | ------------------------------- | -------- | ---------------- | ----------------------- |
| FF01      | 0000                            | 1        | Character String | 46                      |

### Reported data
| Tag (hex)| Data type (hex) | Data type | Value (hex) | Value | Description |
| -------- | --------------- | --------- | ----------- | ----- | ----------- |
| 03 | 28 | Signed 8-bit integer | 15 | 21 | Temperature |
| 05 | 21 | Unsigned 16-bit integer | a200 | 162 | RSSI dB<sup>1&thinsp;</sup> |
| 07 | 24 | Unsigned 64-bit integer | 0000000000000000 |   | Unknown |
| 08 | 21 | Unsigned 16-bit integer | 1f11 | 4383 | Unknown |
| 09 | 21 | Unsigned 16-bit integer | 0001 | 256 | Unknown |
| 95 | 39 | Single precision | e416093e | 0.1338764 | Consumption |
| 98 | 39 | Single precision | 00000000 | 0 | Power |
| 9a | 20 | Unsigned 8-bit integer | 10 | 16 | Unknown |



## Xiaomi Aqara vibration sensor  (lumi.vibration.aq1)



### Technical reporting details
| Attribute | (Manufacturer specific) Cluster | Endpoint | Data type        | Typical length in bytes |
| --------- | ------------------------------- | -------- | ---------------- | ----------------------- |
| FF01      | 0000                            | 1        | Character String | 46                      |

### Reported data
| Tag (hex)| Data type (hex) | Data type | Value (hex) | Value | Description |
| -------- | --------------- | --------- | ----------- | ----- | ----------- |
| 01 | 21 | Unsigned 16-bit integer | d10b | 3025 | Battery |
| 03 | 28 | Signed 8-bit integer | 1f | 31 | Device temperature |
| 04 | 21 | Unsigned 16-bit integer | a813 | 5032 | Unknown |
| 05 | 21 | Unsigned 16-bit integer | a200 | 162 | RSSI dB<sup>1&thinsp;</sup> |
| 06 | 24 | Unsigned 40-bit integer | 0300000000 |   | LQI<sup>1&thinsp;</sup> |
| 08 | 21 | Unsigned 16-bit integer | 0803 | 776 | Unknown |
| 0a | 21 | Unsigned 16-bit integer | 0000 | 0 | Parent NWK |
| 98 | 21 | Unsigned 16-bit integer | 2800 | 40 | Unknown counter<sup>1&thinsp;</sup> |
| 99 | 21 | Unsigned 16-bit integer | 7400 | 116 | Unknown counter<sup>1&thinsp;</sup> |
| 9a | 25 | Unsigned 48-bit integer | 8000fffbb300 |  | Unknown |

## Xiaomi Mija smart plug ZNCZ04LM (lumi.plug.mmeu01)

### Technical reporting details
| Attribute | Manufacturer specific cluster | Endpoint | Data type    | Typical length in bytes |
| --------- | ----------------------------- | -------- | ------------ | ----------------------- |
| 00F7      | FCC0                          | 1        | Octet String | 64                      |

### Reported data
| Tag (hex)| Data type (hex) | Data type | Value (hex) | Value | Description |
| -------- | --------------- | --------- | ----------- | ----- | ----------- |
| 03 | 28 | Signed 8-bit integer | 14 | 20 | Device Temperature |
| 05 | 21 | Unsigned 16-bit integer | 1200 | 18 | Power outages |
| 07 | 27 | Unsigned 64-bit integer | 0000000000000000 | 0 | |
| 08 | 21 | Unsigned 16-bit integer | 1601 | 278 | Unknown |
| 09 | 21 | Unsigned 16-bit integer | 0102 | 513 | Unknown |
| 0b | 20 | Unsigned 8-bit integer | 00 | 0 | Unknown |
| 64 | 10 | Boolean | 01 | True | On/off |
| 95 | 39 | Single precision | 027cbe3e | 0.372039855 | Current |
| 96 | 39 | Single precision | 00400d45 | 2260 | Voltage |
| 97 | 39 | Single precision | 5b584941 | 12.5840712 | Consumption |
| 98 | 39 | Single precision | 19043640 | 2.844 | Power |
| 9a | 20 | Unsigned 8-bit integer | 00 | 0 | Unknown |
| 9b | 10 | Boolean | 01 | True | Consumer connected |



## Xiaomi Aqara Opple switch WXCJKG11LM, WXCJKG12LM, WXCJKG13LM (lumi.remote.b286opcn01, lumi.remote.b486opcn01, lumi.remote.b686opcn01)



### Technical reporting details
| Attribute | Manufacturer specific cluster | Endpoint | Data type    | Typical length in bytes |
| --------- | ----------------------------- | -------- | ------------ | ----------------------- |
| 00F7      | FCC0                          | 1        | Octet String | 36                      |

### Reported data
| Tag (hex)| Data type (hex) | Data type | Value (hex) | Value | Description |
| -------- | --------------- | --------- | ----------- | ----- | ----------- |
| 01 | 21 | Unsigned 16-bit integer | e30b | 3043 | Battery |
| 03 | 28 | Signed 8-bit integer | 19 | 25 | Device temperature |
| 04 | 21 | Unsigned 16-bit integer | a801 | 424 | Unknown |
| 05 | 21 | Unsigned 16-bit integer | 1200 | 18 | # of device boot sequences |
| 08 | 21 | Unsigned 16-bit integer | 1101 | 273 | Unknown |
| 0a | 21 | Unsigned 16-bit integer | 0000 | 0 | Parent NWK |
| 0c | 20 | Unsigned 8-bit integer | 01 | 1 | Unknown |
| 64 | 10 | Boolean | 01 | True | on/off |



## Xiaomi Single Switch Module T1 with Neutral (lumi.switch.n0agl1)

### Technical reporting details
| Attribute | Manufacturer specific cluster | Endpoint | Data type    | Typical length in bytes |
| --------- | ----------------------------- | -------- | ------------ | ----------------------- |
| 00F7      | FCC0                          | 1        | Octet String | 64                      |

### Reported data
| Tag (hex)| Data type (hex) | Data type | Value (hex) | Value | Description |
| -------- | --------------- | --------- | ----------- | ----- | ----------- |
| 03 | 28 | Signed 8-bit integer | 17 | 23 | Device Temperature |
| 05 | 21 | Unsigned 16-bit integer | 1200 | 18 | Power outages |
| 08 | 21 | Unsigned 16-bit integer | 1402 | 532 | Unknown |
| 09 | 21 | Unsigned 16-bit integer | 0001 | 256 | Unknown |
| 0b | 20 | Unsigned 8-bit integer | 00 | 0 | Unknown |
| 64 | 10 | Boolean | 00 | False | On/off |
| 95 | 39 | Single precision | 00000000 | 0 | Current |
| 96 | 39 | Single precision | 90391145 | 2323.59766 | Voltage |
| 97 | 39 | Single precision | 00000000 | 0 | Consumption |
| 98 | 39 | Single precision | 00000000 | 0 | Power |
| 9a | 20 | Unsigned 8-bit integer | 00 | 0 | Unknown |




<sup>1&thinsp;</sup> Suspected purpose
