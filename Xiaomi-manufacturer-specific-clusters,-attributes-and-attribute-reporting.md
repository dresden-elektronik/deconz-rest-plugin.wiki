## Cluster FCC0 (Lumi)

| Attribute | Data type               | Access | Description              |
| --------- | ----------------------- | ------ | ------------------------ |
| 00F3      | Unsigned 8-bit integer  | rw     | Unknown                  |
| 00F5      | Unsigned 32-bit integer | rw     | Unknown                  |
| 00F6      | Unsigned 16-bit integer | rw     | Reporting Interval       |
| 00FA      | Boolean                 | rw     | Unknown                  |
| 00FC      | Boolean                 | rw     | Unknown                  |
| 00FE      | Character String        | rw     | Serial Number            |
| 00FF      | Octed String            | w      | Unknown                  |
| 0100      | Unsigned 8-bit integer  | rw     | Unknown                  |
| 0200      | Unsigned 8-bit integer  | rw     | Unknown                  |
| 0201      | Boolean                 | rw     | Restore Power on Outage  |
| 0202      | Boolean                 | rw     | Unknown                  |
| 0203      | Boolean                 | rw     | Device LED off           |
| 0204      | Single precision        | rw     | Unknown                  |
| 0205      | Unsigned 8-bit integer  | rw     | Unknown                  |
| 0206      | Single precision        | rw     | Unknown                  |
| 0207      | Boolean                 | r      | Unknown                  |
| 020B      | Single precision        | rw     | Max. Load exceeded at (in W)<sup>1&thinsp;</sup> |
| F000      | Unsigned 8-bit integer  | rw     | Unknown                  |
| FFFD      | Unsigned 16-bit integer | rw     | Unknown                  |

## Xiaomi Aqara door sensor  (lumi.)



### Technical reporting details
| Attribute | Manufacturer specific cluster | Endpoint | Data type    | Typical length in bytes |
| --------- | ----------------------------- | -------- | ------------ | ----------------------- |
| 01FF      |                               |          | Octet String | 29                      |

### Reported data
| Tag (hex)| Data type (hex) | Data type | Value (hex) | Value | Description |
| -------- | --------------- | --------- | ----------- | ----- | ----------- |
| 01 | 21 | Unsigned 16-bit integer | d10b | 3025 | Battery |
| 03 | 28 | Signed 8-bit integer | 15 | 21 | Temperature |
| 04 | 21 | Unsigned 16-bit integer | a813 | 5032 | Unknown |
| 05 | 21 | Unsigned 16-bit integer | a200 | 162 | RSSI dB<sup>1&thinsp;</sup> |
| 06 | 24 | Unsigned 40-bit integer | 0300000000 |   | LQI<sup>1&thinsp;</sup> |
| 0a | 21 | Unsigned 16-bit integer | c96b | 27593 | Unknown |
| 64 | 10 | Boolean | 01 | True | Open/closed |

## Xiaomi Switch  (lumi.)



### Technical reporting details
| Attribute | Manufacturer specific cluster | Endpoint | Data type    | Typical length in bytes |
| --------- | ----------------------------- | -------- | ------------ | ----------------------- |
| 01FF      |                               |          | Octet String | 26                      |

### Reported data
| Tag (hex)| Data type (hex) | Data type | Value (hex) | Value | Description |
| -------- | --------------- | --------- | ----------- | ----- | ----------- |
| 01 | 21 | Unsigned 16-bit integer | d10b | 3025 | Battery |
| 03 | 28 | Signed 8-bit integer | 15 | 21 | Temperature |
| 04 | 21 | Unsigned 16-bit integer | a813 | 5032 | Unknown |
| 05 | 21 | Unsigned 16-bit integer | a200 | 162 | RSSI dB |
| 06 | 24 | Unsigned 40-bit integer | 0300000000 |   | LQI |
| 0a | 21 | Unsigned 16-bit integer | c96b | 27593 | Unknown |

## Xiaomi Mija ZNCZ04LM (lumi.plug.mmeu01)

### Technical reporting details
| Attribute | Manufacturer specific cluster | Endpoint | Data type    | Typical length in bytes |
| --------- | ----------------------------- | -------- | ------------ | ----------------------- |
| 00F7      | FCC0                          | 1        | Octet String | 64                      |

### Reported data
| Tag (hex)| Data type (hex) | Data type | Value (hex) | Value | Description |
| -------- | --------------- | --------- | ----------- | ----- | ----------- |
| 03 | 28 | Signed 8-bit integer | 14 | 20 | Device Temperature |
| 05 | 21 | Unsigned 16-bit integer | 1200 | 18 | # times without power |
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
| 9b | 10 | Boolean | 01 | True | # of children <sup>1&thinsp;</sup> |

<sup>1&thinsp;</sup> Suspected purpose
