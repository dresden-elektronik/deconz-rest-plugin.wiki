As this question came up recently, this one should come in handy for some people having trouble to update deCONZ and the firmware via Phoscon App.

**Warning: It is strongly advised to use a native installation of one of the update methods. Virtual Machines _may_ work but are not supported, using a VM while trying to update firmware is on your own risk.**

* [Update in Docker](#update-in-docker)
* [Update in Raspbian](#update-in-raspbian)
* [Update in Ubuntu or Debian](#update-in-ubuntu-or-debian)
* [Update in Windows](#update-in-windows)

### Supported platforms
* RaspBee, RaspBee II, ConBee, ConBee II and ConBee III
* Raspbian ~~Jessie~~, ~~Stretch~~ Buster and Bullseye
* ~~Ubuntu 16.04 LTS 64-Bit PC (AMD64)~~
* Ubuntu 18.04 LTS 64-Bit PC (AMD64)
* Ubuntu 20.04 LTS 64-Bit PC (AMD64)
* Debian ~~Jessie~~, ~~Stretch~~, Buster and Bullseye
* Windows 7, 10 and 11

**Please make also sure you've read the [FAQ](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Update-deCONZ-manually#faq) in case flashing doesn't succeed.**

## Update in Docker
If you are using *deconz-community/deconz-docker* deCONZ Docker image the steps in this guide won't work.  
Please refer to the following guide, which describes how to update the firmware inside Docker.

https://github.com/deconz-community/deconz-docker#updating-conbeeraspbee-firmware

This method can also be used for Home Assistant OS users. Stop the deCONZ add-on in HA and use the 'SSH & Web Terminal' add-on.
In the terminal you can install the above mentioned docker container and use the same steps to flash you firmware. After flashing you may remove that docker container again. More info: https://community.home-assistant.io/t/how-to-update-conbee-ii-on-hassio-with-deconz-phoscon-integration/402826/12


## Update in Raspbian

**Important** On Raspberry Pi 4B with a RaspBee you need to update the WiringPi package manually to version 2.52, otherwise the update will fail.

    cd /tmp
    wget https://project-downloads.drogon.net/wiringpi-latest.deb
    sudo dpkg -i wiringpi-latest.deb

1. Login to your machine and stop the deCONZ service.

    `sudo systemctl stop deconz` (Headless version), or<br>
    `sudo systemctl stop deconz-gui` (GUI version)

2. Download latest deCONZ firmware. Check [https://deconz.dresden-elektronik.de/deconz-firmware](https://deconz.dresden-elektronik.de/deconz-firmware?C=M;O=D) for the latest release and replace the filename accordingly.

    RaspBee and ConBee  
    `wget https://deconz.dresden-elektronik.de/deconz-firmware/deCONZ_Rpi_0x26400500.bin.GCF`

    ConBee II  
    `wget https://deconz.dresden-elektronik.de/deconz-firmware/deCONZ_ConBeeII_0x26780700.bin.GCF`


    ConBee III  
    `wget https://deconz.dresden-elektronik.de/deconz-firmware/deCONZ_ConBeeIII_0x264e0900.bin.GCF`

    RaspBee II  
    `wget https://deconz.dresden-elektronik.de/deconz-firmware/deCONZ_RaspBeeII_0x26780700.bin.GCF`

3. Flash deCONZ firmware. 

    Before starting the update, stop ModemManager: `sudo systemctl stop ModemManager`.

    Change the filename according to your download in step 2. If you are using multiple USB devices, use `ls -la /dev/serial/by-id/` to check for the correct serial port.<br>

    RaspBee  
    `sudo GCFFlasher_internal -t 60 -f deCONZ_Rpi_0x26400500.bin.GCF`

    RaspBee II   
    `sudo GCFFlasher_internal -t 60 -f deCONZ_RaspBeeII_0x26780700.bin.GCF`

    ConBee  
    `sudo GCFFlasher_internal -t 60 -d 0 -f deCONZ_Rpi_0x26400500.bin.GCF`

    ConBee II  
    `sudo GCFFlasher_internal -t 60 -d /dev/ttyACM0 -f deCONZ_ConBeeII_0x26780700.bin.GCF`

    ConBee III  
    `sudo GCFFlasher_internal -t 60 -d /dev/ttyUSB0 -f deCONZ_ConBeeIII_0x264e0900.bin.GCF`

    You may run GCFFlasher with the additional parameter `-x 3` for verbose logging. In case manual flashing ConBee II fails with an error message similar to:  
    `flashing 160930 bytes: |======error: timeout flashing firmware after 3002 ms` 

4. [Optional] Update the deCONZ package as well.

    `wget -O deconz-latest-beta.deb https://deconz.dresden-elektronik.de/raspbian/beta/deconz-latest-beta.deb` (Latest Beta Version), or<br>
    `wget -O deconz-latest.deb https://deconz.dresden-elektronik.de/raspbian/stable/deconz-latest.deb` (Latest Stable Version)<br>
    `sudo dpkg -i deconz-latest-beta.deb` or `sudo dpkg -i deconz-latest.deb`

5. [Optional] Check if ConBee II still uses the desired port and will start after a reboot of the Pi

    `sudo nano /lib/systemd/system/deconz.service`<br>
    Check existing of following line (minimal and port at your desire)<br>
    `ExecStart=/usr/bin/deCONZ -platform minimal --http-port=8081`

6. Have deCONZ up and running again.<br>

    `sudo systemctl start deconz` (Headless version), or<br>
    `sudo systemctl start deconz-gui` (GUI version)

## Update in Ubuntu or Debian

*Note: If you have not yet installed deCONZ, you will need to do so in order to use the `GCFFlasher_internal` command below. You install the utility following the instructions here: [https://phoscon.de/en/conbee/install#ubuntu](https://phoscon.de/en/conbee/install#ubuntu)*

1. Login to your machine and stop the deCONZ service

    `sudo systemctl stop deconz` (Headless version), or<br>
    `sudo systemctl stop deconz-gui` (GUI version)

2. Download latest deCONZ firmware. Check [https://deconz.dresden-elektronik.de/deconz-firmware](https://deconz.dresden-elektronik.de/deconz-firmware/?C=M;O=D) for the latest release and replace the filename accordingly.

    ConBee  
    `wget https://deconz.dresden-elektronik.de/deconz-firmware/deCONZ_Rpi_0x26400500.bin.GCF`

    ConBee II  
    `wget https://deconz.dresden-elektronik.de/deconz-firmware/deCONZ_ConBeeII_0x26780700.bin.GCF`

    ConBee III  
    `wget https://deconz.dresden-elektronik.de/deconz-firmware/deCONZ_ConBeeIII_0x264e0900.bin.GCF`

3. Flash deCONZ firmware. Change the filename according to your download in step 2. If you are using multiple USB devices, use `ls -la /dev/serial/by-id/` to check for the correct serial port.<br>

    Before starting the update, stop ModemManager: `sudo systemctl stop ModemManager`.

    ConBee  
    `sudo GCFFlasher_internal -t 60 -d 0 -f deCONZ_Rpi_0x26400500.bin.GCF`
    
    ConBee II  
    `GCFFlasher_internal -t 60 -d /dev/ttyACM0 -f deCONZ_ConBeeII_0x26780700.bin.GCF`

    ConBee III  
    `GCFFlasher_internal -t 60 -d /dev/ttyUSB0 -f deCONZ_ConBeeIII_0x264e0900.bin.GCF`

4. [Optional] Update the deCONZ package as well.

    `wget https://deconz.dresden-elektronik.de/ubuntu/stable/deconz-2.23.02-qt5.deb`<br>
    `sudo dpkg -i deconz-2.23.02-qt5.deb`

5. Start deCONZ again.<br>

    `sudo systemctl start deconz` (Headless version), or<br>
    `sudo systemctl start deconz-gui` (GUI version)

## Update in Windows

### Requirements

- **GCFFlasher**. Can be downloaded here: https://deconz.dresden-elektronik.de/win/

Are you performing the update from a system, where you also have the deCONZ software running? Then continue to [this chapter](#update-on-a-system-where-deconz-is-already-installed).

### Update on a system without deCONZ software

1. Unzip the downloaded GCFFlasher, you will get a folder named `GCFFlasher_Vx_x` (where **x** is a version number).

2. Download latest deCONZ firmware. Check [https://deconz.dresden-elektronik.de/deconz-firmware](https://deconz.dresden-elektronik.de/deconz-firmware/?C=M;O=D) for the latest release and put it in the same folder.

3. Open a command prompt in the `GCFFlasher_Vx_x` folder.
   - In Windows Explorer <kbd>Shift</kbd>+<kbd>Right Click</kbd> in a free area of the folder and select "Open command window here" from the context menu. In new versions of Windows 10, select "Open PowerShell window here" - if using Powershell, you will need to add a `.\` before every command.
**Make sure to run the PowerShell or CMD window as Administrator!**

4. Plug the ConBee, ConBee II or ConBee III in and wait 10 seconds

5. List all available devices and their COM ports with: `GCFFlasher -l`
```txt
GCFFlasher V3_10 (c) dresden elektronik ingenieurtechnik gmbh
Path             | Vendor | Product | Serial     | Type
-----------------+--------+---------+------------+-------
\\.\COM7         | 0x1CF1 | 0x0030  | DE214xxxx  | ConBee II
```
  **Do not proceed, if there is no ConBee Stick listed here!**

6. Update the firmware. (Replace **X** with COM number and **Y** with firmware filename)
```bash
GCFFlasher -d COMX -t 60 -f Y
```
Example: `GCFFlasher -d COM3 -t 60 -f deCONZ_ConBeeII_0x26780700.bin.GCF`

7. Output in Windows if flashing is successful
```txt
GCFFlasher V3_17 (c) dresden elektronik ingenieurtechnik gmbh
Reboot device COM7 (ConBee II)
deCONZ firmware version 266f0700
action: update firmware after 7166 ms
flashing 164373 bytes: |==============================|
verify: .
SUCCESS
Wait 10 seconds until application starts
```

### Update on a system where deCONZ is already installed

1. Close deCONZ if it is running

2. Download latest deCONZ firmware. Check [https://deconz.dresden-elektronik.de/deconz-firmware](https://deconz.dresden-elektronik.de/deconz-firmware/?C=M;O=D) for the latest release and replace the filename accordingly. 

3. Open the deCONZ installation folder in Windows Explorer 

   If deCONZ is installed in your user profile, like `C:\Users\bob\AppData\Local\deCONZ`, 
   you can quickly open the folder with the command prompt:

   * <kbd>Windows</kbd>+<kbd>R</kbd> 

   * `%APPDATA%\..\local\deconz\bin`

   * press enter

   If the folder doesn't exist deCONZ is probably installed in: `C:\Program Files (x86)\deCONZ\bin`, 
   navigate here in Windows Explorer.

4. Place the files from the **GCFFlasher** zip file in to the `deCONZ\bin` folder.

5. Open a command prompt in the `deCONZ\bin` folder.
   - In Windows Explorer <kbd>Shift</kbd>+<kbd>Right Click</kbd> in a free area of the `bin` folder and select "Open command window here" from the context menu.  In new versions of Windows 10, select "Open PowerShell window here" - if using Powershell, you will need to add a `.\` before every command.
**Make sure to run the PowerShell or CMD window as Administrator!**

6. Unplug the ConBee or ConBee II for 10 seconds

7. Plug the ConBee or ConBee II in again and wait 10 seconds

8. List all available devices and their COM ports with: `GCFFlasher -l`
```txt
GCFFlasher V3_10 (c) dresden elektronik ingenieurtechnik gmbh
Path             | Vendor | Product | Serial     | Type
-----------------+--------+---------+------------+-------
\\.\COM7         | 0x1CF1 | 0x0030  | DE214xxxx  | ConBee II
```
  **Do not proceed, if there is no ConBee Stick listed here!**

9. Update the firmware. **Use the COM port from the previous step.**

    ConBee  
    `GCFFlasher -d COM7 -t 60 -f ../firmware/deCONZ_Rpi_0x26400500.bin.GCF`

    ConBee II  
    `GCFFlasher -d COM7 -t 60 -f ../firmware/deCONZ_ConBeeII_0x26780700.bin.GCF`

    ConBee III  
    `GCFFlasher -d COM7 -t 60 -f ../firmware/deCONZ_ConBeeIII_0x264e0900.bin.GCF`

10. Output in Windows if flashing is successful
```txt
GCFFlasher V3_17 (c) dresden elektronik ingenieurtechnik gmbh
Reboot device COM7 (ConBee II)
deCONZ firmware version 266f0700
action: update firmware after 7166 ms
flashing 164373 bytes: |==============================|
verify: .
SUCCESS
Wait 10 seconds until application starts
```

### FAQ

#### `The term './GCFFlasher' is not recognized as the name of ...`

![image](https://user-images.githubusercontent.com/20448157/153686477-a67ece7d-cf19-4fae-af1d-6ace105c4c54.png)

You get this message when the files **GCFFlasher.exe** and **GCFFlasherCommandline.bat** are missing from the folder where you opened the command prompt. Perform step 4 again to resolve the issue.

#### What if Conbee II still refuses to flash

There might be occasions where the stick still refuses to flash. In that case, issue the command to flash, make sure you you've selected the correct device on your system for the `-d` parameter and also ensure to use `-t 60 -x 3`. **Remove the stick prior to issuing the flash command and put it back in roughly 10 seconds after the command has been executed.** That typically gets the flash process going.

### Other methods

There is a method using the serial number, if others recommanded method realy don't work :   
- Use `GCFflasher -l` to get the serial number   
- Use `GCFFlasher -d COM7 -f ../firmware/deCONZ_ConBeeII_0x26780700.bin.GCF -sn serial_number`
