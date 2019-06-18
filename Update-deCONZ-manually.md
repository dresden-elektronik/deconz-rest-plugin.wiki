As this question came up recently, this one should come in handy for some people having trouble to update deCONZ and the firmware via Phoscon App.

#### Requirements
* RaspBee, ConBee or ConBee II
* Raspberry Pi
* Raspbian Linux

### Update with Docker
If you are using the deCONZ Docker image the steps in this guide won't work.  
Please refer to the following guide, which describes how to update the firmware inside Docker.

https://github.com/marthoc/docker-deconz#updating-conbeeraspbee-firmware

### Update within Raspbian
1. Login to your machine and stop the deCONZ service.

    `sudo systemctl stop deconz` (Headless version), or<br>
    `sudo systemctl stop deconz-gui` (GUI version)

2. Download latest deCONZ firmware. Check [https://www.dresden-elektronik.de/rpi/deconz-firmware](https://www.dresden-elektronik.de/rpi/deconz-firmware/?C=M;O=D) for the latest release.<br>Replace the filename accordingly.

    RaspBee and ConBee  
    `wget https://www.dresden-elektronik.de/rpi/deconz-firmware/deCONZ_Rpi_0x26330500.bin.GCF`

    ConBee II  
    `wget https://www.dresden-elektronik.de/rpi/deconz-firmware/deCONZ_ConBeeII_0x26490700.bin.GCF`

4. Flash deCONZ firmware. Change the filename according to your download in step 2.<br>

    RaspBee  
    `sudo GCFFlasher_internal -f deCONZ_Rpi_0x26330500.bin.GCF`

    ConBee  
    `sudo GCFFlasher_internal -d 0 -f deCONZ_Rpi_0x26330500.bin.GCF`

    ConBee II  
    `sudo GCFFlasher_internal -d /dev/ttyACM0 -f deCONZ_ConBeeII_0x26490700.bin.GCF`

5. [Optional] Update the deCONZ package as well.

    `wget https://www.dresden-elektronik.de/rpi/deconz/beta/deconz-latest-beta.deb`<br>
    `sudo dpkg -i deconz-latest-beta.deb`

6. Have deCONZ up and running again.<br>

    `sudo systemctl start deconz` (Headless version), or<br>
    `sudo systemctl start deconz-gui` (GUI version)
