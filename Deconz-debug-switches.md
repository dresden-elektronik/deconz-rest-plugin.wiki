Deconz can generate quite a lot of different debug output depending on the individual needs and requirements. This overview is intended to briefly explain what kind of information the individual switches provide and what available levels they have.

Assuming you run a pure Raspian with no middleware requiring or taking care of any deconz configuration, the switches can be used as follows:

`/usr/bin/deCONZ --dbg-info=2`

To write the output to a file, simply do

`/usr/bin/deCONZ --dbg-info=2 > debug`

You can add multiple switches, seperated by a space.

# Available debug switches

### dbg-info
Available levels: `1` or `2`

This is the most comprehensive source of information for what is currently going on in deconz. It already provides lots of information on level 1, but sometimes in brevity and some data is spared out (node descriptor patching, full payloads, IAS enrollemnt, etc.). Therefore, if any debugging is required, it's always recommended to use level 2. The used level impacts the level of detail (the higher the level, the more information is provided).

### dbg-error
Available levels: `1` or `2`

This switch provides elaborate information while any errors are encountered while running deconz. The used level impacts the level of detail (the higher the level, the more information is provided).

### dbg-aps
Available levels: `1` or `2`

This switch provides further insights on the APS packages received by deconz. It may help to gain a better understanding which clusters and commands are involved in communication.The used level impacts the level of detail (the higher the level, the more information is provided).

### dbg-ota
Available levels: `1`

Use this switch to get any information regarding the STD OTAU plugin which is involved in updating device firmwares.

### dbg-prot
Available levels: `1` or `2`
The used level impacts the level of detail (the higher the level, the more information is provided).

### dbg-protbuf
Available levels: `1`

### dbg-air
Available levels: `1`

### dbg-wire
Available levels: `1`

### dbg-zdp
Available levels: `1`

### dbg-zcl
Available levels: `1`

### dbg-zcldb
Available levels: `1`

### dbg-tlink
Available levels: `1`