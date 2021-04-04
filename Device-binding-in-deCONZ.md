**NOTE** This page is misleading: the procedure described has nothing to do with creating a binding. The switch has already been bound to the group (as indicated by `config.group`), and this page simply describes adding a light to the group.

To be able to control a device even when deCONZ or your Conbee/Raspbee is unavailable, we can create a binding between the two devices. There are multiple ways to achieve this, but I'll start with the manual way. You need an API key to do this, see https://dresden-elektronik.github.io/deconz-rest-doc/getting_started/ for further information.

As an example, we will setup binding between an IKEA On/Off switch, and an IKEA bulb.

1. Get config.group value of your switch:

```
$ curl http://IP/api/KEY/sensors/6 | jq

  "config": {
    "alert": "none",
    "battery": 87,
    "group": "5",
    "on": true,
    "reachable": true
```

We are interested in the group attribute, which in this case is 5.

2. Open deCONZ GUI, find the bulb, click the rightmost radio button, open the groups cluster. Under "Add group" and "Group ID", you enter "0x0005", then click "exec". We expect the message "success" back.

![Screenshot](https://i.imgur.com/SwejHCo.png)

NOTE: The format expected here is in HEX format. So in case you got something like group 12 back from the first step, this needs to be converted to hex. Meaning if your switch group is 12, you enter "0x000C".

3. Now try out your binding.