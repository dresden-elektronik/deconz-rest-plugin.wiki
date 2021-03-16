### A Draft with my analysis of this device's protocol

Will be needed to properly structured and organized.

## Aqara S1 Smart Scene Panel (lumi.switch.n4anc4)

# General Commands Structure:

## All commands is on attribute 0xfff2 (Octet String which is write only and being reported as responses or triggers on the device) on 0xfcc0 cluster except the device settings and internal relays switches which is described on the bottom of this page.

### The command is built from an Header and Content:
#### The Header Section Contains:
### * Data Size: The total size of the ZCL Command regardless the device command size, as device command longer than 40[64] bytes will be splitted to multiple ZCL commands by using CMD Type 46.

### * Command Start: aa, Exists on all commands regarless to anything.

### * Command category (71 to device, 72 from device and 73 is for all scenes transactions [config and usage]).

### * CMD Size: The size of the Content Section of the ZCL command (from the CMD Action point onwards).

### * CMD Type = The type of command:
#### 84: Single ZCL attribute report for talking to coordinator about a new state of a thing (for example user change state of a Light or AC on the Panel itself) or ask for a state of a thing to show.
#### 24: Single ZCL attribute report as ACK for a response to an 84 CMD Type which asked for a state of a thing.
#### 44: Single ZCL command for complete device command.
#### 46: Multiple ZCL commands for complete device command (which adds additional fields for the parts count and the part number. In addition, the Counter value must stay the same as the first ZCL command on all parts ZCL commands), see below this type of command to understand its structure.

### * Counter: Just a counter, the device doesn't really rejects commands which is not keeping the couter sequence value, but the integrity value will have to work together with this number and for CMD type 46 all parts have to use the same value of this field.

### * Parts Count (Only on CMD Type 46): The amount of parts for a complete command data.

### * Part # (Only on CMD Type 46): The part which this command is in the whole command.

### * Integrity (=512): This is a signed Int8 (Thx a lot to @Smanar) which adds to all bytes since the Command Start (aa) and will needs to sum 512 in decimal. Command Start (aa) + CMD Category (71/72/73) + CMD Size + CMD Type (44/46/84) + Counter (+ Parts Count + Part Number [For CMD Type 46]) + This Number as signed int8, needs to equal 512 in decimal.

#### From here its the Content Section of the command which contains:
### * CMD Action:
#### 01: State of a thing reported (only available on reporting) and Scenes configuration commands
#### 02: Thing Configuration and Scenes Removal commands
#### 03: Scenes activation (only available on scenes activation reporting)
#### 04: Thing Configuration removal
#### 05: Set a state of a thing and on reporting its ACKs (CMD Type 24)
#### 06: Asked coordinator for a state of a thing

### * Data Type: Always 41 which is Octet String.

### * Params Size: The total size of the content itself which is a set of params (In CMD Type 46 this size is the total size of the all ZCL commands which is the parts of the command).

### * Params: From here its a command's content which is a set of params as described below, and the structure is defined by the CMD Action it being sent to.


00f7: 4264100003281e98390000000095390000000096390000000097390000000005210f009a201007270000000000000000092100010b20000d231c0518000e2300000000
R: 15 aa 71 0f 84 00 52 06 41 0c 00158d0005437358 00020055 // Seems to ask for data of humidity
W: 19 aa 71 13 44 67 27 05 41 10 00158d0005437358 00020055 45b6a800 // Got the data
R: 13 aa 71 0d 24 67 4d 05 41 0a 00 00158d0005437358 02 // Seems to ACK the data received

R: 15 aa 71 0f 84 01 51 06 41 0c 00158d0005437358 00010055 // Seems to ask for data of temperature
W: 19 aa 71 13 44 68 26 05 41 10 00158d0005437358 00010055 450dd000 // Got the data
R: 13 aa 71 0d 24 68 4c 05 41 0a 00 00158d0005437358 01 // Seems to ACK the data received
00f7: 4264100003281e98390000000095390000000096390000000097390000000005210f009a200007270000000000000000092100030b20000d231c0518000e2300000000


# Attribute reports from device

## AC Control
### Current operation state
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |  AC Serial No.   |          | On/Off | Mode | Fan |   | Set Temp | Room Temp (every degree is a jump of 4 in hex counting) |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------------- | -------- | ------ | ---- | --- | - | -------- | --------- |
| 19        | aa | 72 | 13       | 84       | 7d      | d0   | 01     | 41        | 10          | 000054ef44ca2972 | 0e200055 | 0      | 1    | 3   | f | 12       | 68        |

	                                            On/Off
	19aa7213847dd0014110000054ef44ca29720e200055013f1268 // Off
	19aa7213847dd0014110000054ef44ca29720e200055113f1268 // On
	19aa7213847dd0014110000054ef44ca29720e200055013f1268 // Off
	19aa7213847dd0014110000054ef44ca29720e200055113f1268 // On

	                                             Mode
	19aa7213847dd0014110000054ef44ca29720e200055103f1468 // Heat
	19aa7213847dd0014110000054ef44ca29720e200055123fff68 // Auto
	19aa7213847dd0014110000054ef44ca29720e200055133f1468 // Dry
	19aa7213847dd0014110000054ef44ca29720e200055113f1468 // Cold

	                                              Fan Mode
	19aa7213847dd0014110000054ef44ca29720e200055110f1468 // Low
	19aa7213847dd0014110000054ef44ca29720e200055111f1468 // Medium
	19aa7213847dd0014110000054ef44ca29720e200055112f1468 // High
	19aa7213847dd0014110000054ef44ca29720e200055113f1468 // Auto

	                                                Set Temperature
	19aa7213847dd0014110000054ef44ca29720e200055113f1168 // 17
	19aa7213847dd0014110000054ef44ca29720e200055113f1268 // 18
	19aa7213847dd0014110000054ef44ca29720e200055113f1368 // 19
	19aa7213847dd0014110000054ef44ca29720e200055113f1468 // 20

	                                                  Room Temperature
	19aa7213847dd0014110000054ef44ca29720e200055110f1468 // 25
	19aa7213847dd0014110000054ef44ca29720e200055110f146c // 26
	19aa7213847dd0014110000054ef44ca29720e200055110f1470 // 27
	19aa7213847dd0014110000054ef44ca29720e200055110f1474 // 28


## Lights
### On/Off
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |   Bulb Serial    |          | On/Off   |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------------- | -------- | -------- |
| 19        | aa | 72 | 13       | 84       | 00      | 4d   | 01     | 41        | 10          | 00158d00054e6c21 | 04010055 | 00000001 |

	19aa721384004d01411000158d00054e6c210401005500000001
	19aa721384004d01411000158d00054e6c210401005500000000
	19aa721384004d01411000158d00054e6c220401005500000001

### Brightness
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |   Bulb Serial    |          | Brightness |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------------- | -------- | ---------- |
| 19        | aa | 72 | 13       | 84       | 00      | 4d   | 01     | 41        | 10          | 00158d00054e6c21 | 0e010055 | 00000064   |

	19aa721384004d01411000158d00054e6c210e01005500000001
	19aa721384004d01411000158d00054e6c210e01005500000060
	19aa721384004d01411000158d00054e6c210e01005500000064
	19aa721384004d01411000158d00054e6c220e0100550000004f

### Color Temperature
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |   Bulb Serial    |          | Color Temp |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------------- | -------- | ---------- |
| 19        | aa | 72 | 13       | 84       | 00      | 4d   | 01     | 41        | 10          | 00158d00054e6c22 | 0e020055 | 00000167   |

	19aa721384004d01411000158d00054e6c220e02005500000167
	19aa721384004d01411000158d00054e6c220e020055000000dd


## Scene activated

| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size | Panel Serial (Reversed) |   Scene Serial   |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ----------------------- | ---------------- |
| 19        | aa | 73 | 13       | 84       | a0      | ac   | 03     | 41        | 10          | b70505001044ef54        | 0b410575da405000 |

	19aa731384a0ac034110b70505001044ef540b410575da405000
	19aa731384a1ab034110b70505001044ef540b410575da405000
	19aa731384a2aa034110b70505001044ef540b410575da405000
	19aa731384a3a9034110b70505001044ef540b410575da405000


# Device configuration

## Configuration Addresses/Slots
### Each device page uses range of addresses/slots to store its configuration of the functionalties it has.
### This table indicates the range of addresses/slots for each device. On each device configuration there is a field for this addresses/slots which will be indicated as the first address/slot in the range + some offset within the range of that device. 

| Temp Sensor | AC Page | Curtain 1 | Curtain 2 | Curtain 3 | Light 1 | Light 2 | Light 3 | Light 4 | Light 5 |
| ----------- | ------- | --------- | --------- | --------- | ------- | ------- | ------- | ------- | ------- |
| 01-02       | 03-08   | 09-0c     | 0f-12     | 15-18     | 1b-20   | 21-26   | 27-2c   | 2d-32   | 33-38   |


## Setup external temperature sensor

### Seems to configure the Temperature functionality
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   |   Sensor Serial  |          | Size |                                                    |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ---------------- | -------- | ---- | -------------------------------------------------- |
| 3c        | aa | 71 | 36       | 44       | 4a      | 21   | 02     | 41        | 33          | 604a55b7 | 01   | 04cf8cdf3c88ced8 | 00158d0005437358 | 00010055 | 19   | 08023e00640a74656d706572617475720000000000012c0600 |

	3caa7136444a21024133604a55b70104cf8cdf3c88ced800158d0005437358000100551908023e00640a74656d706572617475720000000000012c0600

### Seems to configure the Humidity functionality
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   |   Sensor Serial  |          | Size |                                                |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ---------------- | -------- | ---- | ---------------------------------------------- |
| 3a        | aa | 71 | 34       | 44       | 4b      | 22   | 02     | 41        | 31          | 604a55b7 | 02   | 04cf8cdf3c88ced8 | 00158d0005437358 | 00020055 | 17   | 08021d00640868756d69646974790000000000012c0900 |

	3aaa7134444b22024131604a55b70204cf8cdf3c88ced800158d0005437358000200551708021d00640868756d69646974790000000000012c0900

## Contol external temperature sensor state

#### This will also update the Indoor temperature of the AC page if configured as thermostat without internal temperature sensor.

### Temperature
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |   Sensor Serial  |          | Temperature |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------------- | -------- | ----------- |
| 19        | aa | 71 | 13       | 44       | 4c      | 42   | 05     | 41        | 10          | 00158d0005437358 | 00010055 | 45145000    |

	19aa7113444c4205411000158d00054373580001005545145000

### Humidity
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |   Sensor Serial  |          | Humidity |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------------- | -------- | -------- |
| 19        | aa | 71 | 13       | 44       | 4d      | 41   | 05     | 41        | 10          | 00158d0005437358 | 00020055 | 45b5a800 |
	
	19aa7113444d4105411000158d00054373580002005545b5a800


## Disable external temperature sensor

| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   | Erasing data (probably)  |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ------------------------ |
| 22        | aa | 71 | 1c       | 44       | 48      | 3d   | 04     | 41        | 19          | 604a556a | 01   | 04cf8cdf3c88ced8 | 000000000000000000000000 |
| 22        | aa | 71 | 1c       | 44       | 49      | 3c   | 04     | 41        | 19          | 604a556a | 02   | 04cf8cdf3c88ced8 | 000000000000000000000000 |

	22aa711c44483d044119604a556a0104cf8cdf3c88ced8000000000000000000000000
	22aa711c44493c044119604a556a0204cf8cdf3c88ced8000000000000000000000000
	

## Configure AC control

### Seems to configure the type of thermostat (for example if the thermostat includes internal temperature sensor and its basic state structure)
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   |     AC Serial    |          | Size |                                                |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ---------------- | -------- | ---- | ---------------------------------------------- |
| 3a        | aa | 71 | 34       | 44       | 31      | 3c   | 02     | 41        | 31          | 60356df2 | 03   | 54ef4410000505b7 | 000054ef44ca2972 | 0e200055 | 17   | 08060abfd5b5f7d1b9cbf5d7b4000000000000012e0000 |

	With external temperature sensor
	3aaa713444ef7e0241316044f76a0304cf8cdf3c88ced8000054ef44ca29720e2000551708060abfd5b5f7d1b9cbf5d7b4000000000000012e0000
	
	With internal temperature sensor
	38aa713244204f02412f604626b90304cf8cdf3c88ced800158d0004054d130e020055150a0608bfd8d6c6d7b4ccac000000000000012e0000

### Seems to configure the Online/Offline state functionality
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   |     AC Serial    |          | Size |                                              |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ---------------- | -------- | ---- | -------------------------------------------- |
| 39        | aa | 71 | 33       | 44       | 32      | 3c   | 02     | 41        | 30          | 60356df2 | 04   | 54ef4410000505b7 | 000054ef44ca2972 | 080007fd | 16   | 08060ac9e8b1b8d4dacfdfc0eb0000000000012e6400 |

	39aa713344f07e0241306044f76a0404cf8cdf3c88ced8000054ef44ca2972080007fd1608060ac9e8b1b8d4dacfdfc0eb0000000000012e6400
	39aa713344214d024130604626b90404cf8cdf3c88ced800158d0004054d13080007fd160a060ac9e8b1b8d4dacfdfc0eb0000000000012e6400

### Seems to configure the AC Name functionality
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   |     AC Serial    |          | Size |                                          |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ---------------- | -------- | ---- | ---------------------------------------- |
| 37        | aa | 71 | 31       | 44       | 33      | 3d   | 02     | 41        | 2e          | 60356df2 | 05   | 54ef4410000505b7 | 000054ef44ca2972 | 08001fa5 | 14   | 080608c9e8b1b8c3fbb3c60000000000012e1300 |

	37aa713144f17f02412e6044f76a0504cf8cdf3c88ced8000054ef44ca297208001fa514080608c9e8b1b8c3fbb3c60000000000012e1300
	37aa713144224e02412e604626b90504cf8cdf3c88ced800158d0004054d1308001fa5140a0608c9e8b1b8c3fbb3c60000000000012e1300

### Seems to configure the available modes config functionality
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   |     AC Serial    |          | Size |                                              |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ---------------- | -------- | ---- | -------------------------------------------- |
| 39        | aa | 71 | 33       | 44       | 34      | 3a   | 02     | 41        | 30          | 60356df2 | 06   | 54ef4410000505b7 | 000054ef44ca2972 | 08001fa7 | 16   | 08060ab5b1c7b0c6a5c5e4b5c40000000000012e1000 |

	39aa713344f27c0241306044f76a0604cf8cdf3c88ced8000054ef44ca297208001fa71608060ab5b1c7b0c6a5c5e4b5c40000000000012e1000
	39aa713344244a024130604626b90604cf8cdf3c88ced800158d0004054d1308001fa7160a060ab5b1c7b0c6a5c5e4b5c40000000000012e1000

### Seems to configure the available fan modes functionality
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   |     AC Serial    |          | Size |                                              |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ---------------- | -------- | ---- | -------------------------------------------- |
| 39        | aa | 71 | 33       | 44       | 35      | 39   | 02     | 41        | 30          | 60356df2 | 07   | 54ef4410000505b7 | 000054ef44ca2972 | 08001fa8 | 16   | 08060ab5b1c7b0c6a5c5e4b5c40000000000012e1100 |

	39aa713344f37b0241306044f76a0704cf8cdf3c88ced8000054ef44ca297208001fa81608060ab5b1c7b0c6a5c5e4b5c40000000000012e1100
	39aa7133442549024130604626b90704cf8cdf3c88ced800158d0004054d1308001fa8160a060ab5b1c7b0c6a5c5e4b5c40000000000012e1100

### Seems to configure the Min/Max Target Temperature Range per Mode functionality
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   |     AC Serial    |          | Size |                                              |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ---------------- | -------- | ---- | -------------------------------------------- |
| 39        | aa | 71 | 33       | 44       | 36      | 38   | 02     | 41        | 30          | 60356df2 | 08   | 54ef4410000505b7 | 000054ef44ca2972 | 08001fa9 | 16   | 08060ab5b1c7b0c6a5c5e4b5c40000000000012e0100 |

	39aa713344f47a0241306044f76a0804cf8cdf3c88ced8000054ef44ca297208001fa91608060ab5b1c7b0c6a5c5e4b5c40000000000012e0100
	39aa7133442648024130604626b90804cf8cdf3c88ced800158d0004054d1308001fa9160a060ab5b1c7b0c6a5c5e4b5c40000000000012e0100

## Control AC control current state

### Current operation state
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |  AC Serial No.   |          | On/Off | Mode | Fan |   | Set Temp | Room Temp (On internal temperature sensor thermostats only, otherwise send 00) |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------------- | -------- | ------ | ---- | --- | - | -------- | --------- |
| 19        | aa | 71 | 13       | 44       | f5      | 99   | 05     | 41        | 10          | 000054ef44ca2972 | 0e200055 | 1      | 1    | 3   | c | 17       | 00        |

	For external temperature sensor thermostat
	19aa7113443757054110000054ef44ca29720e200055013f1200
	19aa711344f599054110000054ef44ca29720e200055113c1700
	
	For internal temperature sensor thermostat
	19aa711344216d05411000158d0004054d130e0200550000135c
	19aa711344276705411000158d0004054d130e02005500001454

#### Examples
	                                            On/Off
	19aa711344eba3054110000054ef44ca29720e200055113f1400 // On
	19aa711344eca2054110000054ef44ca29720e200055013f1400 // Off
	19aa711344eda1054110000054ef44ca29720e200055113f1400 // On
	19aa711344eea0054110000054ef44ca29720e200055013f1400 // Off

	                                             Mode
	19aa711344008e054110000054ef44ca29720e200055103f1200 // Heat
	19aa711344028c054110000054ef44ca29720e200055113f1200 // Cold

	                                              Fan Mode
	19aa7113440688054110000054ef44ca29720e200055110f1200 // Low
	19aa7113440a84054110000054ef44ca29720e200055111f1200 // Medium
	19aa7113440c82054110000054ef44ca29720e200055112f1200 // High
	19aa7113440f7f054110000054ef44ca29720e200055113f1200 // Auto
	
	                                                Set Temperature
	19aa711344fa94054110000054ef44ca29720e200055113f1300 // 19
	19aa711344fb93054110000054ef44ca29720e200055113f1200 // 18

	                                                  Room Temperature (On internal temperature sensor thermostats only, otherwise send 00)
	19aa7113440688054110000054ef44ca29720e200055110f1268 // 25
	19aa7113440a84054110000054ef44ca29720e200055111f126c // 26
	19aa7113440c82054110000054ef44ca29720e200055112f1270 // 27
	19aa7113440f7f054110000054ef44ca29720e200055113f1274 // 28
	
### Online state
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |    AC Serial     |          | Errors Data (01 at the end is all OK and 00 at the end is Offline mode) |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------------- | -------- | -------- |
| 19        | aa | 71 | 13       | 44       | 38      | 56   | 05     | 41        | 10          | 000054ef44ca2972 | 080007fd | 00000001 |

	19aa7113443856054110000054ef44ca2972080007fd00000000 // Offline
	19aa711344f698054110000054ef44ca2972080007fd00000001 // Online
	19aa711344286605411000158d0004054d13080007fd00000001 // Online

### The name of the AC
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |    AC Serial     |          | Name Length | The name                             |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------------- | -------- | ----------- | ------------------------------------ |
| 28        | aa | 71 | 22       | 44       | f7      | 88   | 05     | 41        | 1f          | 000054ef44ca2972 | 08001fa5 | 12          | 41432d436f6e74726f6c6c65722d32393732 |

	28aa712244394605411f000054ef44ca297208001fa51241432d436f6e74726f6c6c65722d32393732
	28aa712244f78805411f000054ef44ca297208001fa51241432d436f6e74726f6c6c65722d32393732
	34aa712e442b4805412b00158d0004054d1308001fa51e41697220436f6e646974696f6e696e6720436f6e74726f6c6c6572205332

### The available modes config (Max 5 modes: 00=Cold, 01=Heat, 02=Auto, 03=Fan[The device writes FUN hahaha], 04=Dry)
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |    AC Serial     |          | Modes Count | Available Modes (each byte indicates a mode ID) |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------------- | -------- | ----------- | --------------------------------------------------- |
| 1b        | aa | 71 | 15       | 44       | f8      | 94   | 05     | 41        | 12          | 000054ef44ca2972 | 08001fa7 | 05          | 0001020304                                          |

	1aaa7114443a53054111000054ef44ca297208001fa70400010204
	1baa711544f894054112000054ef44ca297208001fa7050001020304
	18aa7112442a6505410f00158d0004054d1308001fa7020001
	18aa711244256a05410f000054ef44ca297208001fa7020001 // Example of only Cool and Heat...

### The available fan modes (Max 4 modes: 00=Auto, 01=Low, 02=Medium, 03=High)
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |    AC Serial     |          | Modes Count | Available Modes (each byte indicates a mode ID) |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------------- | -------- | ----------- | --------------------------------------------------- |
| 1a        | aa | 71 | 14       | 44       | 3b      | 52   | 05     | 41        | 11          | 000054ef44ca2972 | 08001fa8 | 04          | 00010203                                            |

	1aaa7114443b52054111000054ef44ca297208001fa80401000302
	1aaa711444fb92054111000054ef44ca297208001fa80401000302
	1aaa711444296405411100158d0004054d1308001fa80400010203

### Min/Max Target Temperature Range per Mode (A sequence of mode byte, min temperature byte and max temperature byte)
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |    AC Serial     |          | Size | Mode | Range | Mode | Range | Mode | Range | Mode | Range | Mode | Range |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------------- | -------- | ---- | ---- | ----- | ---- | ----- | ---- | ----- | ---- | ----- | ---- | ----- |
| 22        | aa | 71 | 1c       | 44       | 3c      | 49   | 05     | 41        | 19          | 000054ef44ca2972 | 08001fa9 | 0c   | 00   | 111e  | 01   | 111e  | 02   | 111e  | 04   | 111e  |      |       |
| 25        | aa | 71 | 1f       | 44       | f9      | 89   | 05     | 41        | 1c          | 000054ef44ca2972 | 08001fa9 | 0f   | 00   | 101e  | 01   | 101e  | 02   | 0000  | 03   | 101e  | 04   | 101e  |

	22aa711c443c49054119000054ef44ca297208001fa90c00111e01111e02111e04111e
	25aa711f44f98905411c000054ef44ca297208001fa90f00101e01101e02000003101e04101e
	1caa7116442c5f05411300158d0004054d1308001fa90600111e01111e


## Remove AC control

| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   | Erasing data (probably)  |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ------------------------ |
| 22        | aa | 71 | 1c       | 44       | 98      | ed   | 04     | 41        | 19          | 6044f0ed | 03   | 04cf8cdf3c88ced8 | 000000000000000000000000 |
| 22        | aa | 71 | 1c       | 44       | 99      | ec   | 04     | 41        | 19          | 6044f0ed | 04   | 04cf8cdf3c88ced8 | 000000000000000000000000 |
| 22        | aa | 71 | 1c       | 44       | 9a      | eb   | 04     | 41        | 19          | 6044f0ed | 05   | 04cf8cdf3c88ced8 | 000000000000000000000000 |
| 22        | aa | 71 | 1c       | 44       | 9b      | ea   | 04     | 41        | 19          | 6044f0ed | 06   | 04cf8cdf3c88ced8 | 000000000000000000000000 |
| 22        | aa | 71 | 1c       | 44       | 9c      | e9   | 04     | 41        | 19          | 6044f0ed | 07   | 04cf8cdf3c88ced8 | 000000000000000000000000 |
| 22        | aa | 71 | 1c       | 44       | 9d      | e8   | 04     | 41        | 19          | 6044f0ed | 08   | 04cf8cdf3c88ced8 | 000000000000000000000000 |

	22aa711c4498ed0441196044f0ed0304cf8cdf3c88ced8000000000000000000000000
	22aa711c4499ec0441196044f0ed0404cf8cdf3c88ced8000000000000000000000000
	22aa711c449aeb0441196044f0ed0504cf8cdf3c88ced8000000000000000000000000
	22aa711c449bea0441196044f0ed0604cf8cdf3c88ced8000000000000000000000000
	22aa711c449ce90441196044f0ed0704cf8cdf3c88ced8000000000000000000000000
	22aa711c449de80441196044f0ed0804cf8cdf3c88ced8000000000000000000000000


## Curtains

#### 3 curtains can be controlled, each curtain have its own page, needs to be configured with a unique Curtain Serial, correct Slots and Curtain # per curtain.
#### Curtain #: The curtain number in the Panel's GUI to configure, ranges from 6 to 8.

## Configure a curtain

### Seems to configure the Position functionality
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   |  Curtain Serial  |          | Size |                                               | Curtain # |      |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ---------------- | -------- | ---- | --------------------------------------------- | --------- | ---- |
| 3c        | aa | 71 | 36       | 44       | fe      | 6d   | 02     | 41        | 33          | 604f651f | #+1  | 04cf8cdf3c88ced8 | 00158d0002ad8d4c | 01010055 | 19   | 0a040000010ab4b0c1b1b4f2bfaab0d90000000000014 | 6         | 0c00 |

	3caa713644fe6d024133604f651f0a04cf8cdf3c88ced800158d0002ad8d4c01010055190a040000010ab4b0c1b1b4f2bfaab0d9000000000001460c00
	3caa7136441a51024133604f6a8d1004cf8cdf3c88ced800158d0002ad8d4c01010055190a040000010ab4b0c1b1b4f2bfaab0d9000000000001470c00

### Seems to configure the Online/Offline functionality
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   |  Curtain Serial  |          | Size |                                         | Curtain # |      |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ---------------- | -------- | ---- | --------------------------------------- | --------- | ---- |
| 39        | aa | 71 | 33       | 44       | ff      | 6f   | 02     | 41        | 30          | 604f651f | #+2  | 04cf8cdf3c88ced8 | 00158d0002ad8d4c | 080007fd | 16   | 0a040ac9e8b1b8d4dacfdfc0eb0000000000014 | 6         | 3c00 |

	39aa713344ff6f024130604f651f0b04cf8cdf3c88ced800158d0002ad8d4c080007fd160a040ac9e8b1b8d4dacfdfc0eb000000000001463c00
	39aa7133441b53024130604f6a8d1104cf8cdf3c88ced800158d0002ad8d4c080007fd160a040ac9e8b1b8d4dacfdfc0eb000000000001473c00

### Seems to configure the Curtain Name functionality
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   |  Curtain Serial  |          | Size |                                     | Curtain # |      |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ---------------- | -------- | ---- | ----------------------------------- | --------- | ---- |
| 37        | aa | 71 | 31       | 44       | 00      | 70   | 02     | 41        | 2e          | 604f651f | #+3  | 04cf8cdf3c88ced8 | 00158d0002ad8d4c | 08001fa5 | 14   | 0a0408c9e8b1b8c3fbb3c60000000000014 | 6         | 0a00 |

	37aa713144007002412e604f651f0c04cf8cdf3c88ced800158d0002ad8d4c08001fa5140a0408c9e8b1b8c3fbb3c6000000000001460a00
	37aa7131441c5402412e604f6a8d1204cf8cdf3c88ced800158d0002ad8d4c08001fa5140a0408c9e8b1b8c3fbb3c6000000000001470a00

### Seems to configure the Opening/Closing/Stoping functionality
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   |  Curtain Serial  |          | Size |                                       | Curtain # |      |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ---------------- | -------- | ---- | ------------------------------------- | --------- | ---- |
| 38        | aa | 71 | 32       | 44       | 01      | 6e   | 02     | 41        | 2f          | 604f651f | #    | 04cf8cdf3c88ced8 | 00158d0002ad8d4c | 0e020055 | 15   | 0a0408b4b0c1b1d7b4ccac000000000000014 | 6         | 3200 |

	38aa713244016e02412f604f651f0904cf8cdf3c88ced800158d0002ad8d4c0e020055150a0408b4b0c1b1d7b4ccac00000000000001463200
	38aa713244195602412f604f6a8d0f04cf8cdf3c88ced800158d0002ad8d4c0e020055150a0408b4b0c1b1d7b4ccac00000000000001473200

## Control a curtain current state

### Position
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |  Curtain Serial  |          | Position |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------------- | -------- | -------- |
| 19        | aa | 71 | 13       | 44       | 02      | 8c   | 05     | 41        | 10          | 00158d0002ad8d4c | 01010055 | 00000000 |

	19aa711344028c05411000158d0002ad8d4c0101005500000000

### Online/Offline
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |  Curtain Serial  |          | Errors Data (01 at the end is all OK and 00 at the end is Offline mode) |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------------- | -------- | -------- |
| 19        | aa | 71 | 13       | 44       | 03      | 8b   | 05     | 41        | 10          | 00158d0002ad8d4c | 080007fd | 00000001 |

	19aa711344038b05411000158d0002ad8d4c080007fd00000001

### Curtain Name
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |  Curtain Serial  |          | Name Length | The name                             |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------------- | -------- | ----------- | ------------------------------------ |
| 28        | aa | 71 | 22       | 44       | 04      | 7b   | 05     | 41        | 1f          | 00158d0002ad8d4c | 08001fa5 | 12          | 4375727461696e20436f6e74726f6c6c6572 |

	28aa712244047b05411f00158d0002ad8d4c08001fa5124375727461696e20436f6e74726f6c6c6572
	
### Opening/Closing/Stoping (Opening=1/Closing=0/Pausing=2)
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |  Curtain Serial  |          | Open/Close/Stop |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------------- | -------- | --------------- |
| 19        | aa | 71 | 13       | 44       | 05      | 89   | 05     | 41        | 10          | 00158d0002ad8d4c | 0e020055 | 00000000        |

	19aa711344058905411000158d0002ad8d4c0e02005500000000


## Remove a curtain

| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   | Erasing data (probably)  |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ------------------------ |
| 22        | aa | 71 | 1c       | 44       | 10      | 75   | 04     | 41        | 19          | 604f6998 | #+1  | 04cf8cdf3c88ced8 | 000000000000000000000000 |
| 22        | aa | 71 | 1c       | 44       | 11      | 74   | 04     | 41        | 19          | 604f6998 | #+2  | 04cf8cdf3c88ced8 | 000000000000000000000000 |
| 22        | aa | 71 | 1c       | 44       | 12      | 73   | 04     | 41        | 19          | 604f6998 | #+3  | 04cf8cdf3c88ced8 | 000000000000000000000000 |
| 22        | aa | 71 | 1c       | 44       | 13      | 72   | 04     | 41        | 19          | 604f6998 | #    | 04cf8cdf3c88ced8 | 000000000000000000000000 |

	22aa711c441075044119604f69980a04cf8cdf3c88ced8000000000000000000000000
	22aa711c441174044119604f69980b04cf8cdf3c88ced8000000000000000000000000
	22aa711c441273044119604f69980c04cf8cdf3c88ced8000000000000000000000000
	22aa711c441372044119604f69980904cf8cdf3c88ced8000000000000000000000000


	3caa7136442744024133604fda0e0a04cf8cdf3c88ced800158d0002ad8d4c01010055190a040000010ab4b0c1b1b4f2bfaab0d9000000000001460c00
	39aa7133442846024130604fda0e0b04cf8cdf3c88ced800158d0002ad8d4c080007fd160a040ac9e8b1b8d4dacfdfc0eb000000000001463c00
	37aa713144294702412e604fda0e0c04cf8cdf3c88ced800158d0002ad8d4c08001fa5140a0408c9e8b1b8c3fbb3c6000000000001460a00
	38aa7132442a4502412f604fda0e0904cf8cdf3c88ced800158d0002ad8d4c0e020055150a0408b4b0c1b1d7b4ccac00000000000001463200

	38aa713244bab502412f604fc6b80f04cf8cdf3c88ced800158d0002ad8d4c0e020055150a0408b4b0c1b1d7b4ccac00000000000001473200
	3caa713644bbb0024133604fc6b81004cf8cdf3c88ced800158d0002ad8d4c01010055190a040000010ab4b0c1b1b4f2bfaab0d9000000000001470c00
	39aa713344bcb2024130604fc6b81104cf8cdf3c88ced800158d0002ad8d4c080007fd160a040ac9e8b1b8d4dacfdfc0eb000000000001473c00
	37aa713144bdb302412e604fc6b81204cf8cdf3c88ced800158d0002ad8d4c08001fa5140a0408c9e8b1b8c3fbb3c6000000000001470a00

	38aa713244caa502412f604fc79e1504cf8cdf3c88ced800158d0002ad8d4c0e020055150a0408b4b0c1b1d7b4ccac00000000000001483200
	3caa713644cba0024133604fc79e1604cf8cdf3c88ced800158d0002ad8d4c01010055190a040000010ab4b0c1b1b4f2bfaab0d9000000000001480c00
	39aa713344cca2024130604fc79e1704cf8cdf3c88ced800158d0002ad8d4c080007fd160a040ac9e8b1b8d4dacfdfc0eb000000000001483c00
	37aa713144cda302412e604fc79e1804cf8cdf3c88ced800158d0002ad8d4c08001fa5140a0408c9e8b1b8c3fbb3c6000000000001480a00


## Lights

#### 5 Lights can be controlled, each lights have its own page, needs to be configured with a unique Light Serial, correct Slots and Light # per light.
#### Light #: The light number in the Panel's GUI to onfigure, ranges from 0 to 4.
#### Note: Only the 2 first lights can be configured as color, color temperature or dimmable light. All others can be only color temperature or dimmable lights. (i need to check if this is a limit in the UI of the aqara app or also on the device.)

## Configure a dimming light

### Seems to configure the basics and On/Off functionality (This command is longer than 40 [Hex] in size so it separated to 2 commands)
| Data Size |    |    | CMD Size | CMD Type | Counter | Parts | Part # | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   |   Light Serial   |          | Size |                                                          |
| --------- | -- | -- | -------- | -------- | ------- | ----- | ------ | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ---------------- | -------- | ---- | -------------------------------------------------------- |
| 40        | aa | 71 | 38       | 46       | 8c      | 02    | 01     | d8   | 02     | 41        | 40          | 604f7448 | #    | 04cf8cdf3c88ced8 | 04cf8cdf3c7eb5ea | 04010055 | 26   | 0a0408bfaab9d8d7b4 ccac08bfaab9d8d7b4 ccac08bfaab9d8d7b4 |

### A continue of the command
| Data Size |    |    | CMD Size | CMD Type | Counter | Parts | Part # | =512 |                   | Light # |      |
| --------- | -- | -- | -------- | -------- | ------- | ----- | ------ | ---- | ----------------- | ------- | ---- |
| 13        | aa | 71 | 0b       | 46       | 8c      | 02    | 02     | 04   | ccac0000000000015 | 0       | 3300 |

	40aa7138468c0201d8024140604f74481b04cf8cdf3c88ced804cf8cdf3c7eb5ea04010055260a0408bfaab9d8d7b4ccac08bfaab9d8d7b4ccac08bfaab9d8d7b4
	13aa710b468c020204ccac000000000001503300

### Seems to configure the Brightness functionality
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   |   Light Serial   |          | Size |                                           | Light # |      |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ---------------- | -------- | ---- | ----------------------------------------- | ------- | ---- |
| 3a        | aa | 71 | 34       | 44       | 8d      | e0   | 02     | 41        | 31          | 604f7448 | #+1  | 04cf8cdf3c88ced8 | 04cf8cdf3c7eb5ea | 0e010055 | 17   | 0a040ac1c1b6c8b0d9b7d6b1c8000000000000015 | 0       | 0400 |

	3aaa7134448de0024131604f74481c04cf8cdf3c88ced804cf8cdf3c7eb5ea0e010055170a040ac1c1b6c8b0d9b7d6b1c800000000000001500400

### Seems to configure the Light Name functionality
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   |   Light Serial   |          | Size |                                     | Light # |      |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ---------------- | -------- | ---- | ----------------------------------- | ------- | ---- |
| 37        | aa | 71 | 31       | 44       | 8e      | e2   | 02     | 41        | 2e          | 604f7448 | #+4  | 04cf8cdf3c88ced8 | 04cf8cdf3c7eb5ea | 08001fa5 | 14   | 0a0408c9e8b1b8c3fbb3c60000000000015 | 0       | 0b00 |

	37aa7131448ee202412e604f74481f04cf8cdf3c88ced804cf8cdf3c7eb5ea08001fa5140a0408c9e8b1b8c3fbb3c6000000000001500b00

### Seems to configure the Online/Offline state functionality
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   |   Light Serial   |          | Size |                                         | Light # |      |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ---------------- | -------- | ---- | --------------------------------------- | ------- | ---- |
| 39        | aa | 71 | 33       | 44       | 8f      | df   | 02     | 41        | 30          | 604f7448 | #+5  | 04cf8cdf3c88ced8 | 04cf8cdf3c7eb5ea | 080007fd | 16   | 0a040ac9e8b1b8d4dacfdfc0eb0000000000015 | 0       | 3d00 |

	39aa7133448fdf024130604f74482004cf8cdf3c88ced804cf8cdf3c7eb5ea080007fd160a040ac9e8b1b8d4dacfdfc0eb000000000001503d00

## Control a dimming light current state

### On/Off
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |   Light Serial   |          | On/Off   |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------------- | -------- | -------- |
| 19        | aa | 71 | 13       | 44       | 90      | fe   | 05     | 41        | 10          | 04cf8cdf3c7eb5ea | 04010055 | 00000001 |

	19aa71134490fe05411004cf8cdf3c7eb5ea0401005500000001

### Brightness (00-64[0-100])
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |   Light Serial   |          | Brightness |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------------- | -------- | ---------- |
| 19        | aa | 71 | 13       | 44       | 91      | fd   | 05     | 41        | 10          | 04cf8cdf3c7eb5ea | 0e010055 | 00000064   |

	19aa71134491fd05411004cf8cdf3c7eb5ea0e01005500000064

### Light Name
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |   Light Serial   |          | Name Length | The name                                                               |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------------- | -------- | ----------- | ---------------------------------------------------------------------- |
| 39        | aa | 71 | 33       | 44       | 94      | da   | 05     | 41        | 30          | 04cf8cdf3c7eb5ea | 08001fa5 | 23          | 536d6172742020436f6e7374616e742043757272656e74204472697665722054312d31 |

	39aa71334494da05413004cf8cdf3c7eb5ea08001fa523536d6172742020436f6e7374616e742043757272656e74204472697665722054312d31

### Online/Offline
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |   Light Serial   |          | Errors Data (01 at the end is all OK and 00 at the end is Offline mode) |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------------- | -------- | -------- |
| 19        | aa | 71 | 13       | 44       | 95      | f9   | 05     | 41        | 10          | 04cf8cdf3c7eb5ea | 080007fd | 00000001 |

	19aa71134495f905411004cf8cdf3c7eb5ea080007fd00000001


## Remove a dimming light

#### It seems that the first command (per light) is enough to just disable and remove its page from the panel...

| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   | Erasing data (probably)  |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ------------------------ |
| 22        | aa | 71 | 1c       | 44       | 9c      | e9   | 04     | 41        | 19          | 604f788a | #    | 04cf8cdf3c88ced8 | 000000000000000000000000 |
| 22        | aa | 71 | 1c       | 44       | 9d      | e8   | 04     | 41        | 19          | 604f788a | #+1  | 04cf8cdf3c88ced8 | 000000000000000000000000 |
| 22        | aa | 71 | 1c       | 44       | 9e      | e7   | 04     | 41        | 19          | 604f788a | #+4  | 04cf8cdf3c88ced8 | 000000000000000000000000 |
| 22        | aa | 71 | 1c       | 44       | 9f      | e6   | 04     | 41        | 19          | 604f788a | #+5  | 04cf8cdf3c88ced8 | 000000000000000000000000 |

	22aa711c449ce9044119604f788a1b04cf8cdf3c88ced8000000000000000000000000
	22aa711c449de8044119604f788a1c04cf8cdf3c88ced8000000000000000000000000
	22aa711c449ee7044119604f788a1f04cf8cdf3c88ced8000000000000000000000000
	22aa711c449fe6044119604f788a2004cf8cdf3c88ced8000000000000000000000000


## Configure a color temperature light

### Seems to configure the basics and On/Off functionality (This command is longer than 40 [Hex] in size so it separated to 2 commands)
| Data Size |    |    | CMD Size | CMD Type | Counter | Parts | Part # | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   |   Light Serial   |          | Size |                                                          |
| --------- | -- | -- | -------- | -------- | ------- | ----- | ------ | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ---------------- | -------- | ---- | -------------------------------------------------------- |
| 40        | aa | 71 | 38       | 46       | 65      | 02    | 01     | ff   | 02     | 41        | 40          | 60462b17 | #    | 04cf8cdf3c88ced8 | 00158d00054e6c16 | 04010055 | 26   | 0a0508bfaab9d8d7b4 ccac08bfaab9d8d7b4 ccac08bfaab9d8d7b4 |

### A continue of the command
| Data Size |    |    | CMD Size | CMD Type | Counter | Parts | Part # | =512 |                   | Light # |      |
| --------- | -- | -- | -------- | -------- | ------- | ----- | ------ | ---- | ----------------- | ------- | ---- |
| 13        | aa | 71 | 0b       | 46       | 65      | 02    | 02     | 2b   | ccac0000000000015 | 0       | 3300 |

	40aa713846650201ff02414060462b171b04cf8cdf3c88ced800158d00054e6c1604010055260a0508bfaab9d8d7b4ccac08bfaab9d8d7b4ccac08bfaab9d8d7b4
	13aa710b466502022bccac000000000001503300

	40aa7138460202016202414060464ee22104cf8cdf3c88ced800158d000573136604010055260a0508bfaab9d8d7b4ccac08bfaab9d8d7b4ccac08bfaab9d8d7b4
	13aa710b460202028eccac000000000001513300

### Seems to configure the Brightness functionality
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   |   Light Serial   |          | Size |                                           | Light # |      |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ---------------- | -------- | ---- | ----------------------------------------- | ------- | ---- |
| 3a        | aa | 71 | 34       | 44       | 66      | 07   | 02     | 41        | 31          | 60462b17 | #+1  | 04cf8cdf3c88ced8 | 00158d00054e6c16 | 0e010055 | 17   | 0a050ac1c1b6c8b0d9b7d6b1c8000000000000015 | 0       | 0400 |

	3aaa713444660702413160462b171c04cf8cdf3c88ced800158d00054e6c160e010055170a050ac1c1b6c8b0d9b7d6b1c800000000000001500400
	3aaa713444036a02413160464ee22204cf8cdf3c88ced800158d00057313660e010055170a050ac1c1b6c8b0d9b7d6b1c800000000000001510400

### Seems to configure the Color Temperature functionality
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   |   Light Serial   |          | Size |                                   | Light # |      |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ---------------- | -------- | ---- | --------------------------------- | ------- | ---- |
| 36        | aa | 71 | 30       | 44       | 67      | 0a   | 02     | 41        | 2d          | 60462b17 | #+2  | 04cf8cdf3c88ced8 | 00158d00054e6c16 | 0e020055 | 13   | 0a0506c9abcec2d6b5000000000000015 | 0       | 0300 |

	36aa713044670a02412d60462b171d04cf8cdf3c88ced800158d00054e6c160e020055130a0506c9abcec2d6b500000000000001500300
	36aa713044046d02412d60464ee22304cf8cdf3c88ced800158d00057313660e020055130a0506c9abcec2d6b500000000000001510300

### Seems to configure the Light Name functionality
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   |   Light Serial   |          | Size |                                     | Light # |      |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ---------------- | -------- | ---- | ----------------------------------- | ------- | ---- |
| 37        | aa | 71 | 31       | 44       | 69      | 07   | 02     | 41        | 2e          | 60462b17 | #+4  | 04cf8cdf3c88ced8 | 00158d00054e6c16 | 08001fa5 | 14   | 0a0508c9e8b1b8c3fbb3c60000000000015 | 0       | 0b00 |

	37aa713144690702412e60462b171f04cf8cdf3c88ced800158d00054e6c1608001fa5140a0508c9e8b1b8c3fbb3c6000000000001500b00
	37aa713144056b02412e60464ee22504cf8cdf3c88ced800158d000573136608001fa5140a0508c9e8b1b8c3fbb3c6000000000001510b00

### Seems to configure the Online/Offline state functionality
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   |   Light Serial   |          | Size |                                         | Light # |      |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ---------------- | -------- | ---- | --------------------------------------- | ------- | ---- |
| 39        | aa | 71 | 33       | 44       | 6a      | 04   | 02     | 41        | 30          | 60462b17 | #+5  | 04cf8cdf3c88ced8 | 00158d00054e6c16 | 080007fd | 16   | 0a050ac9e8b1b8d4dacfdfc0eb0000000000015 | 0       | 3d00 |

	39aa7133446a0402413060462b172004cf8cdf3c88ced800158d00054e6c16080007fd160a050ac9e8b1b8d4dacfdfc0eb000000000001503d00
	39aa713344076702413060464ee22604cf8cdf3c88ced800158d0005731366080007fd160a050ac9e8b1b8d4dacfdfc0eb000000000001513d00

## Control a color temperature light current state

### Light Name
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |   Light Serial   |          | Name Length | The name                     |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------------- | -------- | ----------- | ---------------------------- |
| 24        | aa | 71 | 1e       | 44       | 70      | 13   | 05     | 41        | 1b          | 00158d00054e6c16 | 08001fa5 | 0e          | 4c4544204c696768742042756c62 |

	24aa711e44701305411b00158d00054e6c1608001fa50e4c4544204c696768742042756c62
	26aa7120440b7605411d00158d000573136608001fa5104c4544204c696768742042756c622d31

### On/Off
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |   Light Serial   |          | On/Off   |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------------- | -------- | -------- |
| 19        | aa | 71 | 13       | 44       | 68      | 26   | 05     | 41        | 10          | 00158d00054e6c16 | 04010055 | 00000001 |

	19aa711344682605411000158d00054e6c160401005500000001
	19aa711344068805411000158d00057313660401005500000001

### Brightness (00-64[0-100])
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |   Light Serial   |          | Brightness |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------------- | -------- | ---------- |
| 19        | aa | 71 | 13       | 44       | 6b      | 23   | 05     | 41        | 10          | 00158d00054e6c16 | 0e010055 | 00000057   |

	19aa7113446b2305411000158d00054e6c160e01005500000057
	19aa711344088605411000158d00057313660e01005500000064

### Color temperature (9a[154]-172[370])
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |   Light Serial   |          | Color Temperature |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------------- | -------- | ----------------- |
| 19        | aa | 71 | 13       | 44       | 6d      | 21   | 05     | 41        | 10          | 00158d00054e6c16 | 0e020055 | 00000100          |

	19aa7113446d2105411000158d00054e6c160e02005500000100
	19aa711344098505411000158d00057313660e02005500000099

### Online/Offline
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |   Light Serial   |          | Errors Data (01 at the end is all OK and 00 at the end is Offline mode) |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------------- | -------- | -------- |
| 19        | aa | 71 | 13       | 44       | 6f      | 1f   | 05     | 41        | 10          | 00158d00054e6c16 | 080007fd | 00000001 |

	19aa7113446f1f05411000158d00054e6c16080007fd00000001 // Online
	19aa7113440c8205411000158d0005731366080007fd00000000 // Offline


## Remove a color temperature light

#### It seems that the first command (per light) is enough to just disable and remove its page from the panel...

| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   | Erasing data (probably)  |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ------------------------ |
| 22        | aa | 71 | 1c       | 44       | 44      | 41   | 04     | 41        | 19          | 6046aee4 | #    | 04cf8cdf3c88ced8 | 000000000000000000000000 |
| 22        | aa | 71 | 1c       | 44       | 45      | 40   | 04     | 41        | 19          | 6046aee4 | #+1  | 04cf8cdf3c88ced8 | 000000000000000000000000 |
| 22        | aa | 71 | 1c       | 44       | 46      | 3f   | 04     | 41        | 19          | 6046aee4 | #+2  | 04cf8cdf3c88ced8 | 000000000000000000000000 |
| 22        | aa | 71 | 1c       | 44       | 47      | 3e   | 04     | 41        | 19          | 6046aee4 | #+4  | 04cf8cdf3c88ced8 | 000000000000000000000000 |
| 22        | aa | 71 | 1c       | 44       | 48      | 3d   | 04     | 41        | 19          | 6046aee4 | #+5  | 04cf8cdf3c88ced8 | 000000000000000000000000 |

	22aa711c4444410441196046aee41a04cf8cdf3c88ced8000000000000000000000000
	22aa711c4445400441196046aee41b04cf8cdf3c88ced8000000000000000000000000
	22aa711c44463f0441196046aee41c04cf8cdf3c88ced8000000000000000000000000
	22aa711c44473e0441196046aee41e04cf8cdf3c88ced8000000000000000000000000
	22aa711c44483d0441196046aee41f04cf8cdf3c88ced8000000000000000000000000


## Configure a color light

### Seems to configure the basics and On/Off functionality (This command is longer than 40 [Hex] in size so it separated to 2 commands)
| Data Size |    |    | CMD Size | CMD Type | Counter | Parts | Part # | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   |   Light Serial   |          | Size |                                                          |
| --------- | -- | -- | -------- | -------- | ------- | ----- | ------ | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ---------------- | -------- | ---- | -------------------------------------------------------- |
| 40        | aa | 71 | 38       | 46       | 21      | 02    | 01     | 43   | 02     | 41        | 40          | 604f3b56 | #    | 04cf8cdf3c88ced8 | 04cf8cdf3c87f71f | 04010055 | 26   | 0a0508bfaab9d8d7b4 ccac08bfaab9d8d7b4 ccac08bfaab9d8d7b4 |

### A continue of the command
| Data Size |    |    | CMD Size | CMD Type | Counter | Parts | Part # | =512 |                   | Light # |      |
| --------- | -- | -- | -------- | -------- | ------- | ----- | ------ | ---- | ----------------- | ------- | ---- |
| 13        | aa | 71 | 0b       | 46       | 21      | 02    | 02     | 6f   | ccac0000000000015 | 0       | 3200 |

	40aa71384621020143024140604f3b561b04cf8cdf3c88ced804cf8cdf3c87f71f04010055260a0508bfaab9d8d7b4ccac08bfaab9d8d7b4ccac08bfaab9d8d7b4
	13aa710b462102026fccac000000000001503200

### Seems to configure the Brightness functionality
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   |   Light Serial   |          | Size |                                           | Light # |      |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ---------------- | -------- | ---- | ----------------------------------------- | ------- | ---- |
| 3a        | aa | 71 | 34       | 44       | 22      | 4b   | 02     | 41        | 31          | 604f3b56 | #+1  | 04cf8cdf3c88ced8 | 04cf8cdf3c87f71f | 0e010055 | 17   | 0a050ac1c1b6c8b0d9b7d6b1c8000000000000015 | 0       | 0200 |

	3aaa713444224b024131604f3b561c04cf8cdf3c88ced804cf8cdf3c87f71f0e010055170a050ac1c1b6c8b0d9b7d6b1c800000000000001500200
	
### Seems to configure the Color functionality
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   |   Light Serial   |          | Size |                                   | Light # |      |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ---------------- | -------- | ---- | --------------------------------- | ------- | ---- |
| 36        | aa | 71 | 30       | 44       | 23      | 4e   | 02     | 41        | 2d          | 604f3b56 | #+3  | 04cf8cdf3c88ced8 | 04cf8cdf3c87f71f | 0e080055 | 13   | 0a0506d1d5c9ab7879000000000000015 | 0       | 0100 |
	
	36aa713044234e02412d604f3b561e04cf8cdf3c88ced804cf8cdf3c87f71f0e080055130a0506d1d5c9ab787900000000000001500100

### Seems to configure the Light Name functionality
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   |   Light Serial   |          | Size |                                     | Light # |      |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ---------------- | -------- | ---- | ----------------------------------- | ------- | ---- |
| 37        | aa | 71 | 31       | 44       | 24      | 4c   | 02     | 41        | 2e          | 604f3b56 | #+4  | 04cf8cdf3c88ced8 | 04cf8cdf3c87f71f | 08001fa5 | 14   | 0a0508c9e8b1b8c3fbb3c60000000000015 | 0       | 0a00 |

	37aa713144244c02412e604f3b561f04cf8cdf3c88ced804cf8cdf3c87f71f08001fa5140a0508c9e8b1b8c3fbb3c6000000000001500a00

### Seems to configure the Online/Offline state functionality
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   |   Light Serial   |          | Size |                                         | Light # |      |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ---------------- | -------- | ---- | --------------------------------------- | ------- | ---- |
| 39        | aa | 71 | 33       | 44       | 25      | 49   | 02     | 41        | 30          | 604f3b56 | #+5  | 04cf8cdf3c88ced8 | 04cf8cdf3c87f71f | 080007fd | 16   | 0a050ac9e8b1b8d4dacfdfc0eb0000000000015 | 0       | 3c00 |
	
	39aa7133442549024130604f3b562004cf8cdf3c88ced804cf8cdf3c87f71f080007fd160a050ac9e8b1b8d4dacfdfc0eb000000000001503c00

## Control a color light current state

### On/Off
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |   Light Serial   |          | On/Off   |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------------- | -------- | -------- |
| 19        | aa | 71 | 13       | 44       | 26      | 68   | 05     | 41        | 10          | 04cf8cdf3c87f71f | 04010055 | 00000001 |

	19aa711344266805411004cf8cdf3c87f71f0401005500000001

### Brightness (00-64[0-100])
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |   Light Serial   |          | Brightness |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------------- | -------- | ---------- |
| 19        | aa | 71 | 13       | 44       | 27      | 67   | 05     | 41        | 10          | 04cf8cdf3c87f71f | 0e010055 | 00000064   |
	
	19aa711344276705411004cf8cdf3c87f71f0e01005500000064

### Color ()
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |   Light Serial   |          | Color    |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------------- | -------- | -------- |
| 19        | aa | 71 | 13       | 44       | 28      | 66   | 05     | 41        | 10          | 04cf8cdf3c87f71f | 0e080055 | 500c5439 |
	
	19aa711344286605411004cf8cdf3c87f71f0e080055500c5439
	19aa711344296505411004cf8cdf3c87f71f0e080055500c5439

### Light Name
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |   Light Serial   |          | Name Length | The name                                                         |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------------- | -------- | ----------- | ---------------------------------------------------------------- |
| 36        | aa | 71 | 30       | 44       | 2a      | 47   | 05     | 41        | 2d          | 04cf8cdf3c87f71f | 08001fa5 | 20          | 417161726120536d6172742044696d6d657220436f6e74726f6c6c6572205431 |
	
	36aa7130442a4705412d04cf8cdf3c87f71f08001fa520417161726120536d6172742044696d6d657220436f6e74726f6c6c6572205431

### Online/Offline
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |   Light Serial   |          | Errors Data (01 at the end is all OK and 00 at the end is Offline mode) |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------------- | -------- | -------- |
| 19        | aa | 71 | 13       | 44       | 2b      | 63   | 05     | 41        | 10          | 04cf8cdf3c87f71f | 080007fd | 00000001 |
	
	19aa7113442b6305411004cf8cdf3c87f71f080007fd00000001
	

## Remove a color light

#### It seems that the first command (per light) is enough to just disable and remove its page from the panel...

| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |          | Slot |   Panel Serial   | Erasing data (probably)  |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | -------- | ---- | ---------------- | ------------------------ |
| 22        | aa | 71 | 1c       | 44       | 3a      | 4b   | 04     | 41        | 19          | 604f4269 | #    | 04cf8cdf3c88ced8 | 000000000000000000000000 |
| 22        | aa | 71 | 1c       | 44       | 3b      | 4a   | 04     | 41        | 19          | 604f4269 | #+1  | 04cf8cdf3c88ced8 | 000000000000000000000000 |
| 22        | aa | 71 | 1c       | 44       | 3c      | 49   | 04     | 41        | 19          | 604f4269 | #+3  | 04cf8cdf3c88ced8 | 000000000000000000000000 |
| 22        | aa | 71 | 1c       | 44       | 3d      | 48   | 04     | 41        | 19          | 604f4269 | #+4  | 04cf8cdf3c88ced8 | 000000000000000000000000 |
| 22        | aa | 71 | 1c       | 44       | 3e      | 47   | 04     | 41        | 19          | 604f4269 | #+5  | 04cf8cdf3c88ced8 | 000000000000000000000000 |

	22aa711c443a4b044119604f42691b04cf8cdf3c88ced8000000000000000000000000
	22aa711c443b4a044119604f42691c04cf8cdf3c88ced8000000000000000000000000
	22aa711c443c49044119604f42691e04cf8cdf3c88ced8000000000000000000000000
	22aa711c443d48044119604f42691f04cf8cdf3c88ced8000000000000000000000000
	22aa711c443e47044119604f42692004cf8cdf3c88ced8000000000000000000000000


## Set/Change/Remove a scene
#### It seems that the first command sent only if there is unoccupied scene slot, and it becomes shorter as there is more scenes slot being used (simply contains the list of unused Scene IDs).
#### The rest of the commands seems to be a sequence (one after another, see the splitting longer than 40[64] bytes commmands below) of the scenes in this format:
Scene ID, Scene Serial (Hub issued on scene creation - 8 bytes), Icon Index, Name Size, Name...

### 0 scenes set
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |                          Unused Scene IDs                         |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ----------------------------------------------------------------- |
| 27        | aa | 73 | 21       | 44       | 0d      | 71   | 02     | 41        | 1e          | 603f539a01 603f539a02 603f539a03 603f539a04 603f539a05 603f539a06 |

	27aa7321440d7102411e603f539a01603f539a02603f539a03603f539a04603f539a05603f539a06

### 1 scene set
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |                      Unused Scene IDs                  |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ------------------------------------------------------ |
| 22        | aa | 73 | 1c       | 44       | 0d      | 76   | 02     | 41        | 19          | 603f539a02 603f539a03 603f539a04 603f539a05 603f539a06 |

| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size | Scene 1 ID | Scene 1 Serial   | Scene 1 Icon Index | Scene 1 Name Size | Scene 1 Name     |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------- | ---------------- | ------------------ | ----------------- | ---------------- |
| 20        | aa | 73 | 1a       | 44       | 0e      | 77   | 01     | 41        | 17          | 603f539a01 | 0b410575da405000 | 05                 | 08                | 41207363656e6531 |

	22aa731c440d76024119603f539a02603f539a03603f539a04603f539a05603f539a06
	20aa731a440e77014117603f539a010b410575da405000050841207363656e6531

### 2 scenes set
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |              Unused Scene IDs               |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ------------------------------------------- |
| 1d        | aa | 73 | 17       | 44       | 41      | 47   | 02     | 41        | 14          | 604696aa03 604696aa04 604696aa05 604696aa06 |

| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size | Scene 1 ID | Scene 1 Serial   | Scene 1 Icon Index | Scene 1 Name Size | Scene 1 Name   | Scene 2 ID | Scene 2 Serial   | Scene 2 Icon Index | Scene 2 Name Size | Scene 2 Name     |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------- | ---------------- | ------------------ | ----------------- | -------------- | ---------- | ---------------- | ------------------ | ----------------- | ---------------- |
| 36        | aa | 73 | 30       | 44       | 42      | 2d   | 01     | 41        | 2d          | 604696aa01 | 0b410575da405000 | 0c                 | 07                | 41207363656e65 | 604696aa02 | 0b5caa3c0bbbb000 | 0c                 | 08                | 41207363656e6531 |

	1daa7317444147024114604696aa03604696aa04604696aa05604696aa06
	36aa733044422d01412d604696aa010b410575da4050000c0741207363656e65604696aa020b5caa3c0bbbb0000c0841207363656e6531

### 3 scenes set
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |         Unused Scene IDs         |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | -------------------------------- |
| 18        | aa | 73 | 12       | 44       | 43      | 4a   | 02     | 41        | 0f          | 6046974d04 6046974d05 6046974d06 |

| Data Size |    |    | CMD Size | CMD Type | Counter | Parts | Part # | =512 | Action | Data Type | Params Size | Scene 1 ID | Scene 1 Serial   | Scene 1 Icon Index | Scene 1 Name Size | Scene 1 Name   | Scene 2 ID | Scene 2 Serial   | Scene 2 Icon Index | Scene 2 Name Size | Scene 2 Name     | Scene 3 ID | Scene 3 Serial Part 1 |
| --------- | -- | -- | -------- | -------- | ------- | ----- | ------ | ---- | ------ | --------- | ----------- | ---------- | ---------------- | ------------------ | ----------------- | -------------- | ---------- | ---------------- | ------------------ | ----------------- | ---------------- | ---------- | --------------------- |
| 40        | aa | 73 | 38       | 46       | 44      | 02    | 01     | 1e   | 01     | 41        | 44          | 6046974d01 | 0b410575da405000 | 0c                 | 07                | 41207363656e65 | 6046974d02 | 0b5caa3c0bbbb000 | 0c                 | 08                | 41207363656e6531 | 6046974d03 | 0b5caa                |

| Data Size |    |    | CMD Size | CMD Type | Counter | Parts | Part # | =512 | Scene 3 Serial Part 2 | Scene 3 Icon Index | Scene 3 Name Size | Scene 3 Name     |
| --------- | -- | -- | -------- | -------- | ------- | ----- | ------ | ---- | --------------------- | ------------------ | ----------------- | ---------------- |
| 17        | aa | 73 | 0f       | 46       | 44      | 02    | 02     | 46   | bb04bbb000            | 0c                 | 08                | 41207363656e6532 |

	18aa731244434a02410f6046974d046046974d056046974d06
	40aa7338464402011e0141446046974d010b410575da4050000c0741207363656e656046974d020b5caa3c0bbbb0000c0841207363656e65316046974d030b5caa
	17aa730f4644020246bb04bbb0000c0841207363656e6532

### 4 scenes set
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size |    Unused Scene IDs   |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | --------------------- |
| 13        | aa | 73 | 0d       | 44       | 47      | 4b   | 02     | 41        | 0a          | 6046990605 6046990606 |

| Data Size |    |    | CMD Size | CMD Type | Counter | Parts | Part # | =512 | Action | Data Type | Params Size | Scene 1 ID | Scene 1 Serial   | Scene 1 Icon Index | Scene 1 Name Size | Scene 1 Name   | Scene 2 ID | Scene 2 Serial   | Scene 2 Icon Index | Scene 2 Name Size | Scene 2 Name     | Scene 3 ID | Scene 3 Serial Part 1 |
| --------- | -- | -- | -------- | -------- | ------- | ----- | ------ | ---- | ------ | --------- | ----------- | ---------- | ---------------- | ------------------ | ----------------- | -------------- | ---------- | ---------------- | ------------------ | ----------------- | ---------------- | ---------- | --------------------- |
| 40        | aa | 73 | 38       | 46       | 48      | 02    | 01     | 1a   | 01     | 41        | 5b          | 6046990601 | 0b410575da405000 | 0c                 | 07                | 41207363656e65 | 6046990602 | 0b5caa3c0bbbb000 | 0c                 | 08                | 41207363656e6531 | 6046990603 | 0b5caa                |

| Data Size |    |    | CMD Size | CMD Type | Counter | Parts | Part # | =512 | Scene 3 Serial Part 2 | Scene 3 Icon Index | Scene 3 Name Size | Scene 3 Name     | Scene 4 ID | Scene 4 Serial   | Scene 4 Icon Index | Scene 4 Name Size | Scene 4 Name     |
| --------- | -- | -- | -------- | -------- | ------- | ----- | ------ | ---- | --------------------- | ------------------ | ----------------- | ---------------- | ---------- | ---------------- | ------------------ | ----------------- | ---------------- |
| 2e        | aa | 73 | 26       | 46       | 48      | 02    | 02     | 2b   | bb04bbb000            | 0c                 | 08                | 41207363656e6532 | 6046990604 | 0b5caad174805000 | 0c                 | 08                | 41207363656e6533 |

	13aa730d44474b02410a60469906056046990606
	40aa7338464802011a01415b60469906010b410575da4050000c0741207363656e6560469906020b5caa3c0bbbb0000c0841207363656e653160469906030b5caa
	2eaa7326464802022bbb04bbb0000c0841207363656e653260469906040b5caad1748050000c0841207363656e6533

### 5 scenes set
| Data Size |    |    | CMD Size | CMD Type | Counter | =512 | Action | Data Type | Params Size | Unused Scene IDs |
| --------- | -- | -- | -------- | -------- | ------- | ---- | ------ | --------- | ----------- | ---------------- |
| 0e        | aa | 73 | 08       | 44       | 49      | 4e   | 02     | 41        | 05          | 60469c2606       |

| Data Size |    |    | CMD Size | CMD Type | Counter | Parts | Part # | =512 | Action | Data Type | Params Size | Scene 1 ID | Scene 1 Serial   | Scene 1 Icon Index | Scene 1 Name Size | Scene 1 Name   | Scene 2 ID | Scene 2 Serial   | Scene 2 Icon Index | Scene 2 Name Size | Scene 2 Name     | Scene 3 ID | Scene 3 Serial Part 1 |
| --------- | -- | -- | -------- | -------- | ------- | ----- | ------ | ---- | ------ | --------- | ----------- | ---------- | ---------------- | ------------------ | ----------------- | -------------- | ---------- | ---------------- | ------------------ | ----------------- | ---------------- | ---------- | --------------------- |
| 40        | aa | 73 | 38       | 46       | 4a      | 03    | 01     | 17   | 01     | 41        | 72          | 60469c2601 | 0b410575da405000 | 0c                 | 07                | 41207363656e65 | 60469c2602 | 0b5caa3c0bbbb000 | 0c                 | 08                | 41207363656e6531 | 60469c2603 | 0b5caa                |

| Data Size |    |    | CMD Size | CMD Type | Counter | Parts | Part # | =512 | Scene 3 Serial Part 2 | Scene 3 Icon Index | Scene 3 Name Size | Scene 3 Name     | Scene 4 ID | Scene 4 Serial   | Scene 4 Icon Index | Scene 4 Name Size | Scene 4 Name     | Scene 5 ID | Scene 5 Serial   | Scene 5 Icon Index | Scene 5 Name Size | Scene 5 Name Part 1 |
| --------- | -- | -- | -------- | -------- | ------- | ----- | ------ | ---- | --------------------- | ------------------ | ----------------- | ---------------- | ---------- | ---------------- | ------------------ | ----------------- | ---------------- | ---------- | ---------------- | ------------------ | ----------------- | ------------------- |
| 40        | aa | 73 | 38       | 46       | 4a      | 03    | 02     | 16   | bb04bbb000            | 0c                 | 08                | 41207363656e6532 | 60469c2604 | 0b5caad174805000 | 0c                 | 08                | 41207363656e6533 | 60469c2605 | 0b5caf6c7b7bb000 | 0c                 | 08                | 412073              |

| Data Size |    |    | CMD Size | CMD Type | Counter | Parts | Part # | =512 | Scene 5 Name Part 2 |
| --------- | -- | -- | -------- | -------- | ------- | ----- | ------ | ---- | ------------------- |
| 0d        | aa | 73 | 05       | 46       | 4a      | 03    | 03     | 48   | 63656e6534          |

	0eaa730844494e02410560469c2606
	40aa7338464a03011701417260469c26010b410575da4050000c0741207363656e6560469c26020b5caa3c0bbbb0000c0841207363656e653160469c26030b5caa
	40aa7338464a030216bb04bbb0000c0841207363656e653260469c26040b5caad1748050000c0841207363656e653360469c26050b5caf6c7b7bb0000c08412073
	0daa7305464a03034863656e6534

### 6 scenes set
| Data Size |    |    | CMD Size | CMD Type | Counter | Parts | Part # | =512 | Action | Data Type | Params Size | Scene 1 ID | Scene 1 Serial   | Scene 1 Icon Index | Scene 1 Name Size | Scene 1 Name   | Scene 2 ID | Scene 2 Serial   | Scene 2 Icon Index | Scene 2 Name Size | Scene 2 Name     | Scene 3 ID | Scene 3 Serial Part 1 |
| --------- | -- | -- | -------- | -------- | ------- | ----- | ------ | ---- | ------ | --------- | ----------- | ---------- | ---------------- | ------------------ | ----------------- | -------------- | ---------- | ---------------- | ------------------ | ----------------- | ---------------- | ---------- | --------------------- |
| 40        | aa | 73 | 38       | 46       | 50      | 03    | 01     | 11   | 01     | 41        | 89          | 60469dc001 | 0b410575da405000 | 0c                 | 07                | 41207363656e65 | 60469dc002 | 0b5caa3c0bbbb000 | 0c                 | 08                | 41207363656e6531 | 60469dc003 | 0b5caa                |

| Data Size |    |    | CMD Size | CMD Type | Counter | Parts | Part # | =512 | Scene 3 Serial Part 2 | Scene 3 Icon Index | Scene 3 Name Size | Scene 3 Name     | Scene 4 ID | Scene 4 Serial   | Scene 4 Icon Index | Scene 4 Name Size | Scene 4 Name     | Scene 5 ID | Scene 5 Serial   | Scene 5 Icon Index | Scene 5 Name Size | Scene 5 Name Part 1 |
| --------- | -- | -- | -------- | -------- | ------- | ----- | ------ | ---- | --------------------- | ------------------ | ----------------- | ---------------- | ---------- | ---------------- | ------------------ | ----------------- | ---------------- | ---------- | ---------------- | ------------------ | ----------------- | ------------------- |
| 40        | aa | 73 | 38       | 46       | 50      | 03    | 02     | 10   | bb04bbb000            | 0c                 | 08                | 41207363656e6532 | 60469dc004 | 0b5caad174805000 | 0c                 | 08                | 41207363656e6533 | 60469dc005 | 0b5caf6c7b7bb000 | 0c                 | 08                | 412073              |

| Data Size |    |    | CMD Size | CMD Type | Counter | Parts | Part # | =512 | Scene 5 Name Part 2 | Scene 6 ID | Scene 6 Serial   | Scene 6 Icon Index | Scene 6 Name Size | Scene 6 Name     |
| --------- | -- | -- | -------- | -------- | ------- | ----- | ------ | ---- | ------------------- | ---------- | ---------------- | ------------------ | ----------------- | ---------------- |
| 24        | aa | 73 | 1c       | 46       | 50      | 03    | 03     | 2b   | 63656e6534          | 60469dc006 | 0b5caf81b4bbb000 | 0c                 | 08                | 41207363656e6535 |

	40aa7338465003011101418960469dc0010b410575da4050000c0741207363656e6560469dc0020b5caa3c0bbbb0000c0841207363656e653160469dc0030b5caa
	40aa73384650030210bb04bbb0000c0841207363656e653260469dc0040b5caad1748050000c0841207363656e653360469dc0050b5caf6c7b7bb0000c08412073
	24aa731c465003032b63656e653460469dc0060b5caf81b4bbb0000c0841207363656e6535


## Configure the settings

### There is many configurations available on the cluster (via separate attributes), so here's a comments on their limits and how to use them.

| Attribute | Type    | Description            | Comments/Options                                                                                      |
| --------- | ------- | ---------------------- | ----------------------------------------------------------------------------------------------------- |
| 0x00ee    | u32     | Unknown                | Unknown                                                                                               |
| 0x020f    | ostring | Settings Passowrd      | Need to inspect how this is working... TODO!!!                                                        |
| 0x0210    | u8      | Language               | 0=Chinese, 1=English                                                                                  |
| 0x0211    | u8      | LCD Brightness         | 1 to 100                                                                                              |
| 0x0212    | u8      | Beep Volume            | 0=Muted, 1=Low, 2=Medium, 3=High                                                                      |
| 0x0213    | bool    | Standby Enabled        | True/False                                                                                            |
| 0x0214    | u8      | Screen Saver Style     | 1=Classic, 2=Analog Clock                                                                             |
| 0x0215    | u8      | Theme                  | 0=Classic, 1=Concise                                                                                  |
| 0x0216    | u32     | Standby Time           | In seconds. Never = 65535 (Notice you can set the standby setting [0x0213] to off regardless of this) |
| 0x0217    | u8      | Font Size              | 3, 4 and 5 available only                                                                             |
| 0x0218    | bool    | LCD Auto Brightness    | True/False                                                                                            |
| 0x0219    | u8      | Homepage               | 0=Scene Page, 1=Feel Page (Date, time and temperature), 2=Thermostat, 3=Switches                      |
| 0x0221    | bool    | Screen Saver Enabled   | True/False                                                                                            |
| 0x0222    | u8      | Standby LCD Brightness | 1 to 100                                                                                              |
| 0x0223    | ostring | Switch 1 Text and Icon | See below                                                                                             |
| 0x0224    | ostring | Switch 2 Text and Icon | See below                                                                                             |
| 0x0225    | ostring | Switch 3 Text and Icon | See below                                                                                             |
| 0x0227    | bool    | Unknown                | Unknown                                                                                               |
| 0x0228    | cstring | Unknown                | Unknown                                                                                               |
| 0x022a    | u8      | Unknown (Switch count?)| It's read only and stores 3, so it could be the amount of internal relay switches available.          |
| 0x022b    | u8      | Available Switches     | See below                                                                                             |
| 0x023c    | u8      | Gestures Enabled       | 0 and 1 (Some devices is not responding to this and sets to 255 at boot, maybe early production units)|

### Configure the available switches (Attribute 0x022b)

| Int | Available Switches          |
| --- | --------------------------- |
| 0   | No Switches (No page shown) |
| 1   | 1                           |
| 2   | 2                           |
| 3   | 1 and 2                     |
| 4   | 3                           |
| 5   | 1 and 3                     |
| 6   | 2 and 3                     |
| 7   | All Switches                |


### Set a switch Text and Icon (Attributes 0x0223, 0x0224 and 0x0225)

#### 01-0b icons available

| Params Size | Icon Index | The name       |
| ----------- | ---------- | -------------- |
| 08          | 02         | 4d617374657232 |

	08024d617374657232
