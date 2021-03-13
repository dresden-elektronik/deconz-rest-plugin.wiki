### A Draft with my analysis of this device's protocol

Will be needed to properly structured and organized.

## Aqara S1 Smart Scene Panel (lumi.switch.n4anc4)

# General Commands Structure:

## All commands is on attribute 0xfff2 (Octet String which is write only and being reported as responses or triggers on the device) on 0xfcc0 cluster except the device settings and internal relays switches which is described on the bottom of this page.

### The command is built from an Header and Content:
#### The Header: Contains an encapsulation of the data with some metadata info and integrity info and contains: Total ZCL command Size, some type of command (aa71 to device, aa72 from device and aa73 is for all scenes transactions [config and usage]), ZCL command size, ZCL command type (84 from device, 44 to device, 46 to device via multiple commands which adds another field for CMD ID which designate the whole device command for joining it with more ZCL commands) and some counter with length combination.
#### The Content: Contains the relevant data for the device to process and contains: Command Cluster, Parameters Size, and the parameters themself.

### * Data Size: The total size of the ZCL Command regardless the device command size, as device command longer than 40[64] bytes will be splitted to multiple ZCL commands by using CMD Type 46.

### * CMD Size: The size of the Content section of the ZCL command (from the Command cluster point onwards).

### * CMD Type = The type of command:
#### 84: Single ZCL attribute report as command (for example user change state of a Bulb or AC on the Panel itself).
#### 44: Single ZCL command for complete command.
#### 46: Multiple ZCL commands for complete command (and includes additional CMD ID field for joining more commands until all commands with the same CMD ID has reach the size of Params Size of the first ZCL command with that CMD ID), see below this type of command to understand its structure.

### * CMD ID (Only on CMD Type 46): A 2 byte unique ID to designate more ZCL commands as a continuation of the command data.

### * Counter And Integrity: The first byte is a counter, while the second byte is related to the size of the ZCL command size.

## From here its the Content section of the command.

### * CMD Cluster: The cluster on which this command content will be sent to.

### * Params Size: The total size of the content itself which is a set of params.

## From here its a command's content which is a set of params as described below, and the structure is defined by the CMD Cluster it being sent to.

——————————————————————Control from S1——————————————————————

## Thermostat

| Data Size |      | CMD Size | CMD Type |      |      | Params Size |  AC Serial No.   |          | On/Off | Mode | Fan |   | Set Temp | Room Temp (every degree is a jump of 4 in hex counting) |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ---------------- | -------- | ------ | ---- | --- | - | -------- | --------- |
| 19        | aa72 | 13       | 84       | 7dd0 | 0141 | 10          | 000054ef44ca2972 | 0e200055 | 0      | 1    | 3   | f | 12       | 68        |

19aa7213847dd0014110000054ef44ca29720e200055013f1268 // Off
19aa7213847dd0014110000054ef44ca29720e200055113f1268 // On
19aa7213847dd0014110000054ef44ca29720e200055013f1268 // Off
19aa7213847dd0014110000054ef44ca29720e200055113f1268 // On

19aa7213847dd0014110000054ef44ca29720e200055113f1168 // 17
19aa7213847dd0014110000054ef44ca29720e200055113f1268 // 18
19aa7213847dd0014110000054ef44ca29720e200055113f1368 // 19
19aa7213847dd0014110000054ef44ca29720e200055113f1468 // 20

19aa7213847dd0014110000054ef44ca29720e200055103f1468 // Heat
19aa7213847dd0014110000054ef44ca29720e200055123fff68 // Auto
19aa7213847dd0014110000054ef44ca29720e200055133f1468 // Dry
19aa7213847dd0014110000054ef44ca29720e200055113f1468 // Cold

19aa7213847dd0014110000054ef44ca29720e200055110f1468 // Low
19aa7213847dd0014110000054ef44ca29720e200055111f1468 // Medium
19aa7213847dd0014110000054ef44ca29720e200055112f1468 // High
19aa7213847dd0014110000054ef44ca29720e200055113f1468 // Auto

19aa7213847dd0014110000054ef44ca29720e200055110f1468 // 25
19aa7213847dd0014110000054ef44ca29720e200055110f146c // 26
19aa7213847dd0014110000054ef44ca29720e200055110f1470 // 27
19aa7213847dd0014110000054ef44ca29720e200055110f1474 // 28


## Scene 1 activated

| Data Size |      | CMD Size | CMD Type |      |      | Params Size |                  |   Scene Serial   |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ---------------- | ---------------- |
| 19        | aa73 | 13       | 84       | a0ac | 0341 | 10          | b70505001044ef54 | 0b410575da405000 |
| 19        | aa73 | 13       | 84       | a1ab | 0341 | 10          | b70505001044ef54 | 0b410575da405000 |
| 19        | aa73 | 13       | 84       | a2aa | 0341 | 10          | b70505001044ef54 | 0b410575da405000 |
| 19        | aa73 | 13       | 84       | a3a9 | 0341 | 10          | b70505001044ef54 | 0b410575da405000 |


——————————————————————Control state of S1——————————————————————

## Thermostat
| Data Size |      | CMD Size | CMD Type |      |      | Params Size |   AC Serial No.  |          | On/Off | Mode | Fan |   | Set Temp | Room Temp (On internal temp sensor thermostats only, otherwise send 00) |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ---------------- | -------- | ------ | ---- | --- | - | -------- | --------- |
| 19        | aa71 | 13       | 44       | eba3 | 0541 | 10          | 000054ef44ca2972 | 0e200055 | 1      | 1    | 3   | f | 14       | 00        |

19aa711344eba3054110000054ef44ca29720e200055113f1400 // On
19aa711344eca2054110000054ef44ca29720e200055013f1400 // Off
19aa711344eda1054110000054ef44ca29720e200055113f1400
19aa711344eea0054110000054ef44ca29720e200055013f1400
19aa711344fc92054110000054ef44ca29720e200055013f1200

19aa711344fa94054110000054ef44ca29720e200055113f1300 // 19
19aa711344fb93054110000054ef44ca29720e200055113f1200 // 18

19aa711344008e054110000054ef44ca29720e200055103f1200 // Heat
19aa711344028c054110000054ef44ca29720e200055113f1200 // Cold

19aa7113440688054110000054ef44ca29720e200055110f1200 // Low
19aa7113440a84054110000054ef44ca29720e200055111f1200 // Medium
19aa7113440c82054110000054ef44ca29720e200055112f1200 // High
19aa7113440f7f054110000054ef44ca29720e200055113f1200 // Auto


——————————————————————Configure S1——————————————————————
## Set thermostat page available
### Seems to configure the type of thermostat (for example if the thermostat includes internal temperature sensor and its basic state structure)
| Data Size |      | CMD Size | CMD Type |      |      | Params Size |            |   Panel Serial   |     AC Serial    |          | Size |                                                |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ---------- | ---------------- | ---------------- | -------- | ---- | ---------------------------------------------- |
| 3a        | aa71 | 34       | 44       | 313c | 0241 | 31          | 60356df203 | 54ef4410000505b7 | 000054ef44ca2972 | 0e200055 | 17   | 08060abfd5b5f7d1b9cbf5d7b4000000000000012e0000 |

3aaa713444ef7e0241316044f76a0304cf8cdf3c88ced8000054ef44ca29720e2000551708060abfd5b5f7d1b9cbf5d7b4000000000000012e0000 // With external temperature sensor
38aa713244204f02412f604626b90304cf8cdf3c88ced800158d0004054d130e020055150a0608bfd8d6c6d7b4ccac000000000000012e0000 // With internal temperature sensor

### Seems to configure the Online/Offline state functionality
| Data Size |      | CMD Size | CMD Type |      |      | Params Size |            |   Panel Serial   |     AC Serial    |          | Size |                                              |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ---------- | ---------------- | ---------------- | -------- | ---- | -------------------------------------------- |
| 39        | aa71 | 33       | 44       | 323c | 0241 | 30          | 60356df204 | 54ef4410000505b7 | 000054ef44ca2972 | 080007fd | 16   | 08060ac9e8b1b8d4dacfdfc0eb0000000000012e6400 |

39aa713344f07e0241306044f76a0404cf8cdf3c88ced8000054ef44ca2972080007fd1608060ac9e8b1b8d4dacfdfc0eb0000000000012e6400
39aa713344214d024130604626b90404cf8cdf3c88ced800158d0004054d13080007fd160a060ac9e8b1b8d4dacfdfc0eb0000000000012e6400

### Seems to configure the AC Name functionality
| Data Size |      | CMD Size | CMD Type |      |      | Params Size |            |   Panel Serial   |     AC Serial    |          | Size |                                          |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ---------- | ---------------- | ---------------- | -------- | ---- | ---------------------------------------- |
| 37        | aa71 | 31       | 44       | 333d | 0241 | 2e          | 60356df205 | 54ef4410000505b7 | 000054ef44ca2972 | 08001fa5 | 14   | 080608c9e8b1b8c3fbb3c60000000000012e1300 |

37aa713144f17f02412e6044f76a0504cf8cdf3c88ced8000054ef44ca297208001fa514080608c9e8b1b8c3fbb3c60000000000012e1300
37aa713144224e02412e604626b90504cf8cdf3c88ced800158d0004054d1308001fa5140a0608c9e8b1b8c3fbb3c60000000000012e1300

### Seems to configure the available modes config functionality
| Data Size |      | CMD Size | CMD Type |      |      | Params Size |            |   Panel Serial   |     AC Serial    |          | Size |                                              |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ---------- | ---------------- | ---------------- | -------- | ---- | -------------------------------------------- |
| 39        | aa71 | 33       | 44       | 343a | 0241 | 30          | 60356df206 | 54ef4410000505b7 | 000054ef44ca2972 | 08001fa7 | 16   | 08060ab5b1c7b0c6a5c5e4b5c40000000000012e1000 |

39aa713344f27c0241306044f76a0604cf8cdf3c88ced8000054ef44ca297208001fa71608060ab5b1c7b0c6a5c5e4b5c40000000000012e1000
39aa713344244a024130604626b90604cf8cdf3c88ced800158d0004054d1308001fa7160a060ab5b1c7b0c6a5c5e4b5c40000000000012e1000

### Seems to configure the available fan modes functionality
| Data Size |      | CMD Size | CMD Type |      |      | Params Size |            |   Panel Serial   |     AC Serial    |          | Size |                                              |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ---------- | ---------------- | ---------------- | -------- | ---- | -------------------------------------------- |
| 39        | aa71 | 33       | 44       | 3539 | 0241 | 30          | 60356df207 | 54ef4410000505b7 | 000054ef44ca2972 | 08001fa8 | 16   | 08060ab5b1c7b0c6a5c5e4b5c40000000000012e1100 |

39aa713344f37b0241306044f76a0704cf8cdf3c88ced8000054ef44ca297208001fa81608060ab5b1c7b0c6a5c5e4b5c40000000000012e1100
39aa7133442549024130604626b90704cf8cdf3c88ced800158d0004054d1308001fa8160a060ab5b1c7b0c6a5c5e4b5c40000000000012e1100

### Seems to configure the Unknown yet... functionality
| Data Size |      | CMD Size | CMD Type |      |      | Params Size |            |   Panel Serial   |     AC Serial    |          | Size |                                              |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ---------- | ---------------- | ---------------- | -------- | ---- | -------------------------------------------- |
| 39        | aa71 | 33       | 44       | 3638 | 0241 | 30          | 60356df208 | 54ef4410000505b7 | 000054ef44ca2972 | 08001fa9 | 16   | 08060ab5b1c7b0c6a5c5e4b5c40000000000012e0100 |

39aa713344f47a0241306044f76a0804cf8cdf3c88ced8000054ef44ca297208001fa91608060ab5b1c7b0c6a5c5e4b5c40000000000012e0100
39aa7133442648024130604626b90804cf8cdf3c88ced800158d0004054d1308001fa9160a060ab5b1c7b0c6a5c5e4b5c40000000000012e0100

### Current state
| Data Size |      | CMD Size | CMD Type |      |      | Params Size |  AC Serial No.   |          | On/Off | Mode | Fan |   | Set Temp | Room Temp (On internal temperature sensor thermostats only, otherwise send 00) |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ---------------- | -------- | ------ | ---- | --- | - | -------- | --------- |
| 19        | aa71 | 13       | 44       | f599 | 0541 | 10          | 000054ef44ca2972 | 0e200055 | 1      | 1    | 3   | c | 17       | 00        |

#### For external temperature sensor thermostat
19aa7113443757054110000054ef44ca29720e200055013f1200 
19aa711344f599054110000054ef44ca29720e200055113c1700
#### For internal temperature sensor thermostat
19aa711344216d05411000158d0004054d130e0200550000135c
19aa711344276705411000158d0004054d130e02005500001454

### Online state
| Data Size |      | CMD Size | CMD Type |      |      | Params Size |    AC Serial     |          | Errors Data (01 at the end is all OK and 00 at the end is Offline mode) |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ---------------- | -------- | -------- |
| 19        | aa71 | 13       | 44       | 3856 | 0541 | 10          | 000054ef44ca2972 | 080007fd | 00000001 |

19aa7113443856054110000054ef44ca2972080007fd00000000 // Offline
19aa711344f698054110000054ef44ca2972080007fd00000001 // Online
19aa711344286605411000158d0004054d13080007fd00000001

### The name of the AC
| Data Size |      | CMD Size | CMD Type |      |      | Params Size |    AC Serial     |          | Name Length | The name                             |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ---------------- | -------- | ----------- | ------------------------------------ |
| 28        | aa71 | 22       | 44       | f788 | 0541 | 1f          | 000054ef44ca2972 | 08001fa5 | 12          | 41432d436f6e74726f6c6c65722d32393732 |

28aa712244394605411f000054ef44ca297208001fa51241432d436f6e74726f6c6c65722d32393732
28aa712244f78805411f000054ef44ca297208001fa51241432d436f6e74726f6c6c65722d32393732
34aa712e442b4805412b00158d0004054d1308001fa51e41697220436f6e646974696f6e696e6720436f6e74726f6c6c6572205332

### The available modes config (Max 5 modes: 00=Cold,01=Heat,02=Auto,03=Fan[The device writes FUN hahaha],04=Dry)
| Data Size |      | CMD Size | CMD Type |      |      | Params Size |    AC Serial     |          | Modes Count | Available Modes (each 2 digits indicates a mode ID) |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ---------------- | -------- | ----------- | --------------------------------------------------- |
| 1b        | aa71 | 15       | 44       | f894 | 0541 | 12          | 000054ef44ca2972 | 08001fa7 | 05          | 0001020304                                          |

18aa711244256a05410f000054ef44ca297208001fa7020001
1aaa7114443a53054111000054ef44ca297208001fa70400010204
1baa711544f894054112000054ef44ca297208001fa7050001020304
18aa7112442a6505410f00158d0004054d1308001fa7020001

### The available fan modes (Max 4 modes: 00=Auto,01=Low,02=Medium,03=High)
| Data Size |      | CMD Size | CMD Type |      |      | Params Size |    AC Serial     |          | Modes Count | Available Modes (each 2 digits indicates a mode ID) |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ---------------- | -------- | ----------- | --------------------------------------------------- |
| 1a        | aa71 | 14       | 44       | 3b52 | 0541 | 11          | 000054ef44ca2972 | 08001fa8 | 04          | 00010203                                            |

1aaa7114443b52054111000054ef44ca297208001fa80401000302
1aaa711444fb92054111000054ef44ca297208001fa80401000302
1aaa711444296405411100158d0004054d1308001fa80400010203

### Unknown yet...
| Data Size |      | CMD Size | CMD Type |      |      | Params Size |    AC Serial     |          |                                  |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ---------------- | -------- | -------------------------------- |
| 22        | aa71 | 1c       | 44       | 3c49 | 0541 | 19          | 000054ef44ca2972 | 08001fa9 | 0c00111e01111e02111e04111e       |
| 25        | aa71 | 1f       | 44       | f989 | 0541 | 1c          | 000054ef44ca2972 | 08001fa9 | 0f00101e01101e02000003101e04101e |

22aa71443c49054119000054ef44ca297208001fa90c00111e01111e02111e04111e
22aa711c443c49054119000054ef44ca297208001fa90c00111e01111e02111e04111e
25aa7144f98905411c000054ef44ca297208001fa90f00101e01101e02000003101e04101e
1caa7116442c5f05411300158d0004054d1308001fa90600111e01111e


## Remove thermostat page

| Data Size |      | CMD Size | CMD Type |      |      | Params Size |            |   Panel Serial   | Erasing data (probably)  |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ---------- | ---------------- | ------------------------ |
| 22        | aa71 | 1c       | 44       | 98ed | 0441 | 19          | 6044f0ed03 | 04cf8cdf3c88ced8 | 000000000000000000000000 |
| 22        | aa71 | 1c       | 44       | 99ec | 0441 | 19          | 6044f0ed04 | 04cf8cdf3c88ced8 | 000000000000000000000000 |
| 22        | aa71 | 1c       | 44       | 9aeb | 0441 | 19          | 6044f0ed05 | 04cf8cdf3c88ced8 | 000000000000000000000000 |
| 22        | aa71 | 1c       | 44       | 9bea | 0441 | 19          | 6044f0ed06 | 04cf8cdf3c88ced8 | 000000000000000000000000 |
| 22        | aa71 | 1c       | 44       | 9ce9 | 0441 | 19          | 6044f0ed07 | 04cf8cdf3c88ced8 | 000000000000000000000000 |
| 22        | aa71 | 1c       | 44       | 9de8 | 0441 | 19          | 6044f0ed08 | 04cf8cdf3c88ced8 | 000000000000000000000000 |

22aa711c4498ed0441196044f0ed0304cf8cdf3c88ced8000000000000000000000000
22aa711c4499ec0441196044f0ed0404cf8cdf3c88ced8000000000000000000000000
22aa711c449aeb0441196044f0ed0504cf8cdf3c88ced8000000000000000000000000
22aa711c449bea0441196044f0ed0604cf8cdf3c88ced8000000000000000000000000
22aa711c449ce90441196044f0ed0704cf8cdf3c88ced8000000000000000000000000
22aa711c449de80441196044f0ed0804cf8cdf3c88ced8000000000000000000000000


## Setup external temperature sensor
This will also update the Indoor temperature of the AC page if configured as thermostat without internal temp sensor.

| Data Size |      | CMD Size | CMD Type |      |      | Params Size |            |   Panel Serial   |   Sensor Serial  |                                                              |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ---------- | ---------------- | ---------------- | ------------------------------------------------------------ |
| 3c        | aa71 | 36       | 44       | 4a21 | 0241 | 33          | 604a55b701 | 04cf8cdf3c88ced8 | 00158d0005437358 | 000100551908023e00640a74656d706572617475720000000000012c0600 |

3caa7136444a21024133604a55b70104cf8cdf3c88ced800158d0005437358000100551908023e00640a74656d706572617475720000000000012c0600


| Data Size |      | CMD Size | CMD Type |      |      | Params Size |            |   Panel Serial   |   Sensor Serial  |                                                          |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ---------- | ---------------- | ---------------- | -------------------------------------------------------- |
| 3a        | aa71 | 34       | 44       | 4b22 | 0241 | 31          | 604a55b702 | 04cf8cdf3c88ced8 | 00158d0005437358 | 000200551708021d00640868756d69646974790000000000012c0900 |

3aaa7134444b22024131604a55b70204cf8cdf3c88ced800158d0005437358000200551708021d00640868756d69646974790000000000012c0900


19 aa71 13 44 4c42 0541 10 00158d0005437358 0001 0055 45145000 // The first temperature set

19 aa71 13 44 4d41 0541 10 00158d0005437358 0002 0055 45b5a800 // The first humidity set

19aa7113444c4205411000158d00054373580001005545145000
19aa7113444d4105411000158d00054373580002005545b5a800


## Update external temperature sensor state
This will also update the Indoor temperature of the AC page if configured as thermostat without internal temp sensor.

### * Param No.: 01=The temperature, 02=The Humidity

| Data Size |      | CMD Size | CMD Type |      |      | Params Size |   Sensor Serial  | Param No. |      | The value |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ---------------- | --------- | ---- | --------- |
| 19        | aa71 | 13       | 44       | 3f4f | 0541 | 10          | 00158d0005437358 | 0002      | 0055 | 45aef000  |

f2ff4119aa7113443e5005411000158d0005437358000100554508f000
f2ff4119aa7113443f4f05411000158d00054373580002005545aef000


## Disable external temperature sensor

| Data Size |      | CMD Size | CMD Type |      |      | Params Size |            |   Panel Serial   | Erasing data (probably)  |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ---------- | ---------------- | ------------------------ |
| 22        | aa71 | 1c       | 44       | 483d | 0441 | 19          | 604a556a01 | 04cf8cdf3c88ced8 | 000000000000000000000000 |
| 22        | aa71 | 1c       | 44       | 493c | 0441 | 19          | 604a556a02 | 04cf8cdf3c88ced8 | 000000000000000000000000 |

22aa711c44483d044119604a556a0104cf8cdf3c88ced8000000000000000000000000
22aa711c44493c044119604a556a0204cf8cdf3c88ced8000000000000000000000000

## Set/Change/Remove a scene
It seems that the first command sent only if there is unoccupied scene slot, and it becomes shorter as there is more scenes slot being used (simply contains the list of unused slots name/id).

The rest of the commands seems to be a sequence (one after another, see the trimming and resuming non-fittable long sequences below) of the scenes in this format:
Scene slot name/id, Scene serial (hub issued on scene creation - 8 bytes), Icon, Name length, Name...

### 0 scenes set
| Data Size |      | CMD Size | CMD Type |      |      | Params Size |                         Not Used Scene IDs                        |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ----------------------------------------------------------------- |
| 27        | aa73 | 21       | 44       | 0d71 | 0241 | 1e          | 603f539a01 603f539a02 603f539a03 603f539a04 603f539a05 603f539a06 |

27aa7321440d7102411e603f539a01603f539a02603f539a03603f539a04603f539a05603f539a06

### 1 scene set
| Data Size |      | CMD Size | CMD Type |      |      | Params Size |                     Not Used Scene IDs                 |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ------------------------------------------------------ |
| 22        | aa73 | 1c       | 44       | 0d76 | 0241 | 19          | 603f539a02 603f539a03 603f539a04 603f539a05 603f539a06 |

| Data Size |      | CMD Size | CMD Type |      |      | Params Size | Scene 1 ID | Scene 1 Serial   | Scene 1 Icon Index | Scene 1 Name Size | Scene 1 Name     |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ---------- | ---------------- | ------------------ | ----------------- | ---------------- |
| 20        | aa73 | 1a       | 44       | 0e77 | 0141 | 17          | 603f539a01 | 0b410575da405000 | 05                 | 08                | 41207363656e6531 |

22aa731c440d76024119603f539a02603f539a03603f539a04603f539a05603f539a06
20aa731a440e77014117603f539a010b410575da405000050841207363656e6531

### 2 scenes set
| Data Size |      | CMD Size | CMD Type |      |      | Params Size |             Not Used Scene IDs              |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ------------------------------------------- |
| 1d        | aa73 | 17       | 44       | 4147 | 0241 | 14          | 604696aa03 604696aa04 604696aa05 604696aa06 |

| Data Size |      | CMD Size | CMD Type |      |      | Params Size | Scene 1 ID | Scene 1 Serial   | Scene 1 Icon Index | Scene 1 Name Size | Scene 1 Name   | Scene 2 ID | Scene 2 Serial   | Scene 2 Icon Index | Scene 2 Name Size | Scene 2 Name     |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ---------- | ---------------- | ------------------ | ----------------- | -------------- | ---------- | ---------------- | ------------------ | ----------------- | ---------------- |
| 36        | aa73 | 30       | 44       | 422d | 0141 | 2d          | 604696aa01 | 0b410575da405000 | 0c                 | 07                | 41207363656e65 | 604696aa02 | 0b5caa3c0bbbb000 | 0c                 | 08                | 41207363656e6531 |

1daa7317444147024114604696aa03604696aa04604696aa05604696aa06
36aa733044422d01412d604696aa010b410575da4050000c0741207363656e65604696aa020b5caa3c0bbbb0000c0841207363656e6531

### 3 scenes set
| Data Size |      | CMD Size | CMD Type |      |      | Params Size |          Not Used Scene IDs          |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ------------------------------------ |
| 18        | aa73 | 12       | 44       | 434a | 0241 | 0f          | 6046974d04 | 6046974d05 | 6046974d06 |

| Data Size |      | CMD Size | CMD Type | CMD ID |      |      | Params Size | Scene 1 ID | Scene 1 Serial   | Scene 1 Icon Index | Scene 1 Name Size | Scene 1 Name   | Scene 2 ID | Scene 2 Serial   | Scene 2 Icon Index | Scene 2 Name Size | Scene 2 Name     | Scene 3 ID | Scene 3 Serial Part 1 |
| --------- | ---- | -------- | -------- | ------ | ---- | ---- | ----------- | ---------- | ---------------- | ------------------ | ----------------- | -------------- | ---------- | ---------------- | ------------------ | ----------------- | ---------------- | ---------- | --------------------- |
| 40        | aa73 | 38       | 46       | 4402   | 011e | 0141 | 44          | 6046974d01 | 0b410575da405000 | 0c                 | 07                | 41207363656e65 | 6046974d02 | 0b5caa3c0bbbb000 | 0c                 | 08                | 41207363656e6531 | 6046974d03 | 0b5caa                |

| Data Size |      | CMD Size | CMD Type | CMD ID |      | Scene 3 Serial Part 2 | Scene 3 Icon Index | Scene 3 Name Size | Scene 3 Name     |
| --------- | ---- | -------- | -------- | ------ | ---- | --------------------- | ------------------ | ----------------- | ---------------- |
| 17        | aa73 | 0f       | 46       | 4402   | 0246 | bb04bbb000            | 0c                 | 08                | 41207363656e6532 |

18aa731244434a02410f6046974d046046974d056046974d06
40aa7338464402011e0141446046974d010b410575da4050000c0741207363656e656046974d020b5caa3c0bbbb0000c0841207363656e65316046974d030b5caa
17aa730f4644020246bb04bbb0000c0841207363656e6532

### 4 scenes set
| Data Size |      | CMD Size | CMD Type |      |      | Params Size |    Not Used Scene IDs   |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ----------------------- |
| 13        | aa73 | 0d       | 44       | 474b | 0241 | 0a          | 6046990605 | 6046990606 |

| Data Size |      | CMD Size | CMD Type | CMD ID |      |      | Params Size | Scene 1 ID | Scene 1 Serial   | Scene 1 Icon Index | Scene 1 Name Size | Scene 1 Name   | Scene 2 ID | Scene 2 Serial   | Scene 2 Icon Index | Scene 2 Name Size | Scene 2 Name     | Scene 3 ID | Scene 3 Serial Part 1 |
| --------- | ---- | -------- | -------- | ------ | ---- | ---- | ----------- | ---------- | ---------------- | ------------------ | ----------------- | -------------- | ---------- | ---------------- | ------------------ | ----------------- | ---------------- | ---------- | --------------------- |
| 40        | aa73 | 38       | 46       | 4802   | 011a | 0141 | 5b          | 6046990601 | 0b410575da405000 | 0c                 | 07                | 41207363656e65 | 6046990602 | 0b5caa3c0bbbb000 | 0c                 | 08                | 41207363656e6531 | 6046990603 | 0b5caa                |

| Data Size |      | CMD Size | CMD Type | CMD ID |      | Scene 3 Serial Part 2 | Scene 3 Icon Index | Scene 3 Name Size | Scene 3 Name     | Scene 4 ID | Scene 4 Serial   | Scene 4 Icon Index | Scene 4 Name Size | Scene 4 Name     |
| --------- | ---- | -------- | -------- | ------ | ---- | --------------------- | ------------------ | ----------------- | ---------------- | ---------- | ---------------- | ------------------ | ----------------- | ---------------- |
| 2e        | aa73 | 26       | 46       | 4802   | 022b | bb04bbb000            | 0c                 | 08                | 41207363656e6532 | 6046990604 | 0b5caad174805000 | 0c                 | 08                | 41207363656e6533 |

13aa730d44474b02410a60469906056046990606
40aa7338464802011a01415b60469906010b410575da4050000c0741207363656e6560469906020b5caa3c0bbbb0000c0841207363656e653160469906030b5caa
2eaa7326464802022bbb04bbb0000c0841207363656e653260469906040b5caad1748050000c0841207363656e6533

### 5 scenes set
| Data Size |      | CMD Size | CMD Type |      |      | Params Size | Not Used Scene IDs |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ------------------ |
| 0e        | aa73 | 08       | 44       | 494e | 0241 | 05          | 60469c2606         |

| Data Size |      | CMD Size | CMD Type | CMD ID |      |      | Params Size | Scene 1 ID | Scene 1 Serial   | Scene 1 Icon Index | Scene 1 Name Size | Scene 1 Name   | Scene 2 ID | Scene 2 Serial   | Scene 2 Icon Index | Scene 2 Name Size | Scene 2 Name     | Scene 3 ID | Scene 3 Serial Part 1 |
| --------- | ---- | -------- | -------- | ------ | ---- | ---- | ----------- | ---------- | ---------------- | ------------------ | ----------------- | -------------- | ---------- | ---------------- | ------------------ | ----------------- | ---------------- | ---------- | --------------------- |
| 40        | aa73 | 38       | 46       | 4a03   | 0117 | 0141 | 72          | 60469c2601 | 0b410575da405000 | 0c                 | 07                | 41207363656e65 | 60469c2602 | 0b5caa3c0bbbb000 | 0c                 | 08                | 41207363656e6531 | 60469c2603 | 0b5caa                |

| Data Size |      | CMD Size | CMD Type | CMD ID |      | Scene 3 Serial Part 2 | Scene 3 Icon Index | Scene 3 Name Size | Scene 3 Name     | Scene 4 ID | Scene 4 Serial   | Scene 4 Icon Index | Scene 4 Name Size | Scene 4 Name     | Scene 5 ID | Scene 5 Serial   | Scene 5 Icon Index | Scene 5 Name Size | Scene 5 Name Part 1 |
| --------- | ---- | -------- | -------- | ------ | ---- | --------------------- | ------------------ | ----------------- | ---------------- | ---------- | ---------------- | ------------------ | ----------------- | ---------------- | ---------- | ---------------- | ------------------ | ----------------- | ------------------- |
| 40        | aa73 | 38       | 46       | 4a03   | 0216 | bb04bbb000            | 0c                 | 08                | 41207363656e6532 | 60469c2604 | 0b5caad174805000 | 0c                 | 08                | 41207363656e6533 | 60469c2605 | 0b5caf6c7b7bb000 | 0c                 | 08                | 412073              |

| Data Size |      | CMD Size | CMD Type | CMD ID |      | Scene 5 Name Part 2 |
| --------- | ---- | -------- | -------- | ------ | ---- | ------------------- |
| 0d        | aa73 | 05       | 46       | 4a03   | 0348 | 63656e6534          |

0eaa730844494e02410560469c2606
40aa7338464a03011701417260469c26010b410575da4050000c0741207363656e6560469c26020b5caa3c0bbbb0000c0841207363656e653160469c26030b5caa
40aa7338464a030216bb04bbb0000c0841207363656e653260469c26040b5caad1748050000c0841207363656e653360469c26050b5caf6c7b7bb0000c08412073
0daa7305464a03034863656e6534

### 6 scenes set
| Data Size |      | CMD Size | CMD Type | CMD ID |      |      | Params Size | Scene 1 ID | Scene 1 Serial   | Scene 1 Icon Index | Scene 1 Name Size | Scene 1 Name   | Scene 2 ID | Scene 2 Serial   | Scene 2 Icon Index | Scene 2 Name Size | Scene 2 Name     | Scene 3 ID | Scene 3 Serial Part 1 |
| --------- | ---- | -------- | -------- | ------ | ---- | ---- | ----------- | ---------- | ---------------- | ------------------ | ----------------- | -------------- | ---------- | ---------------- | ------------------ | ----------------- | ---------------- | ---------- | --------------------- |
| 40        | aa73 | 38       | 46       | 5003   | 0111 | 0141 | 89          | 60469dc001 | 0b410575da405000 | 0c                 | 07                | 41207363656e65 | 60469dc002 | 0b5caa3c0bbbb000 | 0c                 | 08                | 41207363656e6531 | 60469dc003 | 0b5caa                |

| Data Size |      | CMD Size | CMD Type | CMD ID |      | Scene 3 Serial Part 2 | Scene 3 Icon Index | Scene 3 Name Size | Scene 3 Name     | Scene 4 ID | Scene 4 Serial   | Scene 4 Icon Index | Scene 4 Name Size | Scene 4 Name     | Scene 5 ID | Scene 5 Serial   | Scene 5 Icon Index | Scene 5 Name Size | Scene 5 Name Part 1 |
| --------- | ---- | -------- | -------- | ------ | ---- | --------------------- | ------------------ | ----------------- | ---------------- | ---------- | ---------------- | ------------------ | ----------------- | ---------------- | ---------- | ---------------- | ------------------ | ----------------- | ------------------- |
| 40        | aa73 | 38       | 46       | 5003   | 0210 | bb04bbb000            | 0c                 | 08                | 41207363656e6532 | 60469dc004 | 0b5caad174805000 | 0c                 | 08                | 41207363656e6533 | 60469dc005 | 0b5caf6c7b7bb000 | 0c                 | 08                | 412073              |

| Data Size |      | CMD Size | CMD Type | CMD ID |      | Scene 5 Name Part 2 | Scene 6 ID | Scene 6 Serial   | Scene 6 Icon Index | Scene 6 Name Size | Scene 6 Name     |
| --------- | ---- | -------- | -------- | ------ | ---- | ------------------- | ---------- | ---------------- | ------------------ | ----------------- | ---------------- |
| 24        | aa73 | 1c       | 46       | 5003   | 032b | 63656e6534          | 60469dc006 | 0b5caf81b4bbb000 | 0c                 | 08                | 41207363656e6535 |

40aa7338465003011101418960469dc0010b410575da4050000c0741207363656e6560469dc0020b5caa3c0bbbb0000c0841207363656e653160469dc0030b5caa
40aa73384650030210bb04bbb0000c0841207363656e653260469dc0040b5caad1748050000c0841207363656e653360469dc0050b5caf6c7b7bb0000c08412073
24aa731c465003032b63656e653460469dc0060b5caf81b4bbb0000c0841207363656e6535

## Set a CT Bulb

Light serial = MAC of the bulb

Bulb No. = A digit of the bulb in the logic order (for example, for slot 0 make this 1 and 1=2, 2=3 etc...)

Light No. = The slot of the light in the Panel's GUI (seems to have 5 slots available [0-4])

### Seems to configure the basics and On/Off functionality (This command is longer than 40 [Hex] in size so it separated to 2 commands)
| Data Size |      | CMD Size | CMD Type | CMD ID |      |      | Params Size |          | Bulb No. |   |   Panel Serial   |   Light Serial   |          | Size |                                                          |
| --------- | ---- | -------- | -------- | ------ | ---- | ---- | ----------- | -------- | -------- | - | ---------------- | ---------------- | -------- | ---- | -------------------------------------------------------- |
| 40        | aa71 | 38       | 46       | 6502   | 01ff | 0241 | 40          | 60462b17 | 1        | a | 04cf8cdf3c88ced8 | 00158d00054e6c16 | 04010055 | 26   | 0a0508bfaab9d8d7b4 ccac08bfaab9d8d7b4 ccac08bfaab9d8d7b4 |

### A continue of the command
| Data Size |      | CMD Size | CMD Type | CMD ID |      |                   | Light No. |      |
| --------- | ---- | -------- | -------- | ------ | ---- | ----------------- | --------- | ---- |
| 13        | aa71 | 0b       | 46       | 6502   | 022b | ccac0000000000015 | 0         | 3300 |

40aa713846650201ff02414060462b171b04cf8cdf3c88ced800158d00054e6c1604010055260a0508bfaab9d8d7b4ccac08bfaab9d8d7b4ccac08bfaab9d8d7b4
13aa710b466502022bccac000000000001503300
40aa7138460202016202414060464ee22104cf8cdf3c88ced800158d000573136604010055260a0508bfaab9d8d7b4ccac08bfaab9d8d7b4ccac08bfaab9d8d7b4
13aa710b460202028eccac000000000001513300

### Seems to configure the Brightness functionality
| Data Size |      | CMD Size | CMD Type |      |      | Params Size |          | Bulb No. |   |   Panel Serial   |   Light Serial   |          | Size |                                           | Light No. |      |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | -------- | -------- | - | ---------------- | ---------------- | -------- | ---- | ----------------------------------------- | --------- | ---- |
| 3a        | aa71 | 34       | 44       | 6607 | 0241 | 31          | 60462b17 | 1        | b | 04cf8cdf3c88ced8 | 00158d00054e6c16 | 0e010055 | 17   | 0a050ac1c1b6c8b0d9b7d6b1c8000000000000015 | 0         | 0400 |

3aaa713444660702413160462b171c04cf8cdf3c88ced800158d00054e6c160e010055170a050ac1c1b6c8b0d9b7d6b1c800000000000001500400
3aaa713444036a02413160464ee22204cf8cdf3c88ced800158d00057313660e010055170a050ac1c1b6c8b0d9b7d6b1c800000000000001510400

### Seems to configure the Color Temperature functionality (I need to send this command to enable the light page, but if i want only see brightness option i can set the Light No. to anything out of the Lights slots range [Light No. + 5] and it will just avoid it and remove the CT options from the screen, i need to inspect how to avoid this need...)
| Data Size |      | CMD Size | CMD Type |      |      | Params Size |          | Bulb No. |   |   Panel Serial   |   Light Serial   |          | Size |                                   | Light No. |      |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | -------- | -------- | - | ---------------- | ---------------- | -------- | ---- | --------------------------------- | --------- | ---- |
| 36        | aa71 | 30       | 44       | 670a | 0241 | 2d          | 60462b17 | 1        | c | 04cf8cdf3c88ced8 | 00158d00054e6c16 | 0e020055 | 13   | 0a0506c9abcec2d6b5000000000000015 | 0         | 0300 |

36aa713044670a02412d60462b171d04cf8cdf3c88ced800158d00054e6c160e020055130a0506c9abcec2d6b500000000000001500300
36aa713044046d02412d60464ee22304cf8cdf3c88ced800158d00057313660e020055130a0506c9abcec2d6b500000000000001510300

### Seems to configure the Light Name functionality
| Data Size |      | CMD Size | CMD Type |      |      | Params Size |          | Bulb No. |   |   Panel Serial   |   Light Serial   |          | Size |                                     | Light No. |      |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | -------- | -------- | - | ---------------- | ---------------- | -------- | ---- | ----------------------------------- | --------- | ---- |
| 37        | aa71 | 31       | 44       | 6907 | 0241 | 2e          | 60462b17 | 1        | e | 04cf8cdf3c88ced8 | 00158d00054e6c16 | 08001fa5 | 14   | 0a0508c9e8b1b8c3fbb3c60000000000015 | 0         | 0b00 |

37aa713144690702412e60462b171f04cf8cdf3c88ced800158d00054e6c1608001fa5140a0508c9e8b1b8c3fbb3c6000000000001500b00
37aa713144056b02412e60464ee22504cf8cdf3c88ced800158d000573136608001fa5140a0508c9e8b1b8c3fbb3c6000000000001510b00

### Seems to configure the Online/Offline state functionality
| Data Size |      | CMD Size | CMD Type |      |      | Params Size |          | Bulb No. |   |   Panel Serial   |   Light Serial   |          | Size |                                         | Light No. |      |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | -------- | -------- | - | ---------------- | ---------------- | -------- | ---- | --------------------------------------- | --------- | ---- |
| 39        | aa71 | 33       | 44       | 6a04 | 0241 | 30          | 60462b17 | 1        | f | 04cf8cdf3c88ced8 | 00158d00054e6c16 | 080007fd | 16   | 0a050ac9e8b1b8d4dacfdfc0eb0000000000015 | 0         | 3d00 |

39aa7133446a0402413060462b172004cf8cdf3c88ced800158d00054e6c16080007fd160a050ac9e8b1b8d4dacfdfc0eb000000000001503d00
39aa713344076702413060464ee22604cf8cdf3c88ced800158d0005731366080007fd160a050ac9e8b1b8d4dacfdfc0eb000000000001513d00

### Light Name
| Data Size |      | CMD Size | CMD Type |      |      | Params Size |   Light Serial   |          | Name Length | The name                     |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ---------------- | -------- | ----------- | ---------------------------- |
| 24        | aa71 | 1e       | 44       | 7013 | 0541 | 1b          | 00158d00054e6c16 | 08001fa5 | 0e          | 4c4544204c696768742042756c62 |

24aa711e44701305411b00158d00054e6c1608001fa50e4c4544204c696768742042756c62
26aa7120440b7605411d00158d000573136608001fa5104c4544204c696768742042756c622d31

### On/Off
| Data Size |      | CMD Size | CMD Type |      |      | Params Size |   Light Serial   |          | On/Off   |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ---------------- | -------- | -------- |
| 19        | aa71 | 13       | 44       | 6826 | 0541 | 10          | 00158d00054e6c16 | 04010055 | 00000001 |

19aa711344682605411000158d00054e6c160401005500000001
19aa711344068805411000158d00057313660401005500000001

### Brightness (00-64[0-100])
| Data Size |      | CMD Size | CMD Type |      |      | Params Size |   Light Serial   |          | Brightness |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ---------------- | -------- | ---------- |
| 19        | aa71 | 13       | 44       | 6b23 | 0541 | 10          | 00158d00054e6c16 | 0e010055 | 00000057   |

19aa7113446b2305411000158d00054e6c160e01005500000057
19aa711344088605411000158d00057313660e01005500000064

### Color temperature (9a[154]-172[370])
| Data Size |      | CMD Size | CMD Type |      |      | Params Size |   Light Serial   |          | Color Temperature |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ---------------- | -------- | ----------------- |
| 19        | aa71 | 13       | 44       | 6d21 | 0541 | 10          | 00158d00054e6c16 | 0e020055 | 00000100          |

19aa7113446d2105411000158d00054e6c160e02005500000100
19aa711344098505411000158d00057313660e02005500000099

### Online/Offline (Same as Thermostats)
| Data Size |      | CMD Size | CMD Type |      |      | Params Size |   Light Serial   |          | Errors Data (01 at the end is all OK and 00 at the end is Offline mode) |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | ---------------- | -------- | -------- |
| 19        | aa71 | 13       | 44       | 6f1f | 0541 | 10          | 00158d00054e6c16 | 080007fd | 00000001 |

19aa7113446f1f05411000158d00054e6c16080007fd00000001 // Online
19aa7113440c8205411000158d0005731366080007fd00000000 // Offline


## Remove a CT Bulb
It seems that the first command (per bulb) is enough to just disable and remove its page from the panel...

| Data Size |      | CMD Size | CMD Type |      |      | Params Size |          | Bulb No. |   |   Panel Serial   | Erasing data (probably)  |
| --------- | ---- | -------- | -------- | ---- | ---- | ----------- | -------- | -------- | - | ---------------- | ------------------------ |
| 22        | aa71 | 1c       | 44       | 4441 | 0441 | 19          | 6046aee4 | 1        | a | 04cf8cdf3c88ced8 | 000000000000000000000000 |
| 22        | aa71 | 1c       | 44       | 4540 | 0441 | 19          | 6046aee4 | 1        | b | 04cf8cdf3c88ced8 | 000000000000000000000000 |
| 22        | aa71 | 1c       | 44       | 463f | 0441 | 19          | 6046aee4 | 1        | c | 04cf8cdf3c88ced8 | 000000000000000000000000 |
| 22        | aa71 | 1c       | 44       | 473e | 0441 | 19          | 6046aee4 | 1        | e | 04cf8cdf3c88ced8 | 000000000000000000000000 |
| 22        | aa71 | 1c       | 44       | 483d | 0441 | 19          | 6046aee4 | 1        | f | 04cf8cdf3c88ced8 | 000000000000000000000000 |

22aa711c4444410441196046aee41a04cf8cdf3c88ced8000000000000000000000000
22aa711c4445400441196046aee41b04cf8cdf3c88ced8000000000000000000000000
22aa711c44463f0441196046aee41c04cf8cdf3c88ced8000000000000000000000000
22aa711c44473e0441196046aee41e04cf8cdf3c88ced8000000000000000000000000
22aa711c44483d0441196046aee41f04cf8cdf3c88ced8000000000000000000000000


## Configure the settings
### There is many configurations available on the cluster (via separate attributes), so here's a comments on their limits and how to use them.

| Attribute | Type    | Description            | Comments/Options                                                                                      |
| --------- | ------- | ---------------------- | ----------------------------------------------------------------------------------------------------- |
| 0x020f    | ostring | Settings Passowrd      | Need to inspect how this is working... TODO!!!                                                        |
| 0x0210    | u8      | Language               | 0=Chinese, 1=English                                                                                  |
| 0x0211    | u8      | LCD Brightness         | 1 to 100                                                                                              |
| 0x0212    | u8      | Beep Volume            | 0=Muted, 1=Low, 2=Medium, 3=High                                                                      |
| 0x0213    | bool    | Standby Enabled        | True/False                                                                                            |
| 0x0214    | u8      | Screen Saver Style     | 1=Classic, 2=Analog Clock                                                                             |
| 0x0215    | u8      | Theme                  | 0=Classic, 1=Concise                                                                                  |
| 0x0216    | u32     | Standby Time           | In seconds. Never = 65535 (Notice you can set the standby setting [0x0213] to off regardless if this) |
| 0x0217    | u8      | Font Size              | 3, 4 and 5 available only                                                                             |
| 0x0218    | bool    | LCD Auto Brightness    | True/False                                                                                            |
| 0x0219    | u8      | Homepage               | 0=Scene Page, 1=Feel Page (Date, time and temperature), 2=Thermostat, 3=Switches                      |
| 0x0220    | Unknown | Unknown                | (Gesture? Some devcies don't have this, looks light first production units)                           |
| 0x0221    | bool    | Screen Saver Enabled   | True/False                                                                                            |
| 0x0222    | u8      | Standby LCD Brightness | 1 to 100                                                                                              |
| 0x0223    | ostring | Switch 1 Text and Icon | See below                                                                                             |
| 0x0224    | ostring | Switch 2 Text and Icon | See below                                                                                             |
| 0x0225    | ostring | Switch 3 Text and Icon | See below                                                                                             |
| 0x022b    | u8      | Available Switches     | See below                                                                                             |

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
