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
| 0204      | Float                   | rw     | Unknown                  |
| 0205      | Unsigned 8-bit integer  | rw     | Unknown                  |
| 0206      | Float                   | rw     | Unknown                  |
| 0207      | Boolean                 | r      | Unknown                  |
| 020B      | Float                   | rw     | Max. Load exceeded at (in W)<sup>1&thinsp;</sup> |
| F000      | Unsigned 8-bit integer  | rw     | Unknown                  |
| FFFD      | Unsigned 16-bit integer | rw     | Unknown                  |

## Xiaomi Mija ZNCZ04LM (lumi.plug.mmeu01)



### Technical reporting details
| Attribute | Manufacturer specific cluster | Endpoint | Data type    | Typical length in bytes |
| --------- | ----------------------------- | -------- | ------------ | ----------------------- |
| 00F7      | FCC0                          | 1        | Octet String | 64                      |

### Reported data
| Tag (hex)| Data type (hex) | Data type | Value (hex) | Value | Description |
| -------- | --------------- | --------- | ----------- | ----- | ----------- |
| 03 | 28 | 14 | Signed 8-bit integer | 20 | Device Temperature |
| 05 | 21 | 1200 | Unsigned 16-bit integer | 18 | # times without power |
| 07 | 27 | 0000000000000000 | Unsigned 64-bit integer | 0 | |
| 08 | 21 | 1601 | Unsigned 16-bit integer | 278 | Unknown |
| 09 | 21 | 0102 | Unsigned 16-bit integer | 513 | Unknown |
| 0b | 20 | 00 | Unsigned 8-bit integer | 0 | Unknown |
| 64 | 10 | 01 | Boolean | True | On/off |
| 95 | 39 | 027cbe3e | Single precision | 0.372039855 | Current |
| 96 | 39 | 00400d45 | Single precision | 2260 | Voltage |
| 97 | 39 | 5b584941 | Single precision | 12.5840712 | Consumption |
| 9a | 20 | 00 | Unsigned 8-bit integer | 0 | Unknown |
| 9b | 10 | 01 | Boolean | True | # of children <sup>1&thinsp;</sup> |

<sup>1&thinsp;</sup> Suspected purpose
