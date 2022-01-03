# Debugging 101 – Setup issues. 

This page describes my (Dennis / @mimiix) personal way on how to help others debug. This is a small path I follow with users to figure out what’s wrong. I write this so others can figure issues out themselves and see whats wrong with their setup.  I often first link wiki articles on known issues. It is always useful to see if the issue is already described. 
For example, users reporting that devices have funny names I always ask if they can provide a screenshot of the basic cluster and then search the github for the Model identifier / Manufacturer name. Most of the time if a device has a Hex name, it isn’t supported yet. It could also be that a device is supported but not paired fully. In that case, this [page](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Xiaomi:-Lost-devices-or-functional-issues) helps with that. 

# Step 1: Did anything change?
The first step is always to determine if something has changed. Especially with setups being stable for a long time, it could be wise to see if you changed something.  Best practice is to undo the change and see if it fixes things. If it doesn’t, let’s move on. 
Step 2: Gather logs. 
If stuff stops working, it’s generally a good idea to gather logs.  We can get logs in 2 ways:

Option 1: To get debug logs in a GUI installation, open deCONZ and click Help. After that, click Debug View. The following debug levels need to be enabled for proper logging: INFO, INFO_L2, ERROR, ERROR_L2, APS, APS_L2.
Please note that in the HA Addon and Docker webVNC you can't copy paste. You need to use a Native VNC Client. [HA Addon How-To](https://community.home-assistant.io/t/deconz-addon-how-to-enable-vnc-set-port-in-network-configuration/137597) , [Docker Environment Vars](https://github.com/deconz-community/deconz-docker#environment-variables).	

Option 2: To get debug logs in a headless installation / ssh session, use the following commands:
      sudo systemctl stop deconz-gui
      sudo systemctl stop deconz
      /usr/bin/deCONZ -platform minimal --dbg-aps=2 --dbg-info=2 --dbg-error=2 | tee debug.txt


When done, exit the process with CTRL+C. You can now start the systemctl service again. Your logs will be printed in the console, as well as saved to a file named debug.txt in the current directory. Be sure to capture at least a few minutes worth of logs. When sharing these logs, DO NOT attempt to paste them into a channel. Instead use a pastebin service such as this or this.

Afterwards, don't forget to disable logging. This is especially important when running off an SD card, as the debug logging will cause unnessecary writes, and might shorten the life of your media.

I generally ask for 2 a 3 minutes of logging. In case of a device not joining, I always ask to include logging while trying to pair. This often gives a clear example. 

# Step 3: Process the logs.

Depending on the issues, I often look for error codes. I just Search for error codes listed here: 
https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Zigbee-Error-Codes-in-the-Log
Just doing an Ctrl F trough them with each code. There’s also codes not listed there(as they are rare) so I also search for “error” in the logs. Often this gives a good idea. If you see a of 0xD0, it is helpful to check the deCONZ GUI and see the connections around the device that is giving them.  Perhaps there’s some weak connections in your setup and that’s why stuff is dropping out. If you see a lot of 0xE1, you might need to add an extension cable as it is interference.

TODO: See indications of new devices when pairing fails for whatever reason. 

# concluding
If I am sure it's a bug that can be reproduced, i refer people to the github. If it is not clear, i always redirect them to the forums. We really want to keep the Github clear of user questions and if we can't be sure, it's best to ask on the forums. 


