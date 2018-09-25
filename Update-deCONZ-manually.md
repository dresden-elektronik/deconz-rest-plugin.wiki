As this question came up recently, this one should come in handy for some people having trouble to update deCONZ firmware manually via Phoscon.

1. Login to your machine and make sure to stop deCONZ service.<br>
`sudo systemctl stop deconz`

2. Download latest deCONZ firmware. Check [https://www.dresden-elektronik.de/rpi/deconz-firmware/](https://www.dresden-elektronik.de/rpi/deconz-firmware/) for the latest release and replace the filename accordingly.<br>
`wget https://www.dresden-elektronik.de/rpi/deconz-firmware/deCONZ_Rpi_0x26240500.bin.GCF`

3. [Optional] If not already done, download and install GCFFlasher. The steps are taken from the official manual ([https://www.dresden-elektronik.de/fileadmin/Downloads/Dokumente/Produkte/ZLL/RaspBee-BHB-en.pdf](https://www.dresden-elektronik.de/fileadmin/Downloads/Dokumente/Produkte/ZLL/RaspBee-BHB-en.pdf)).<br>
`wget https://www.dresden-elektronik.de/rpi/gcfflasher/gcfflasher-latest.deb`<br>
`sudo dpkg -i gcfflasher-latest.deb`<br>
`sudo apt update`<br>
`sudo apt install –f`

4. Flash deCONZ firmware. Change the filename according to your download in step 3. That's also included in the official manual btw ;)<br>
`sudo GCFFlasher -f deCONZ_Rpi_0x26240500.bin.GCF`

5. [Optional] Update the deCONZ package as well.<br>
`wget https://www.dresden-elektronik.de/rpi/deconz/beta/deconz-latest-beta.deb`<br>
`sudo dpkg -i deconz-latest-beta.deb`

6. Have deCONZ up and running again. If you previously made any changes to the service file, be sure redo them again (start under a different user, etc.).<br>
`sudo systemctl start deconz`