This applies for Xiaomi smart plugs ZNCZ04LM (lumi.plug.mmeu01) and SP-EUC01 (lumi.plug.maeu01). It is mandatory that RaspBee/ConBee I fw 0x26400500 (or higher) or RaspBee/ConBeeII fw 0x266f0700 (or higher) is installed.

Both should look like this from a deCONZ GUI perspective:

![grafik](https://user-images.githubusercontent.com/4005212/192047220-afac610d-f814-41bc-8a7d-7f2f9ce90908.png)

If they don't, the following is recommended:
- Update the device firmware
Activate the OTA update plugin under plugins (in the menu bar), select the device and then select OTA update pane (bottom left). Then press the query button until you get some result. Once vendor, image and version are queried, select the downloaded firmware file and press update (if the update doesn't already start automatically).

[ZNCZ04LM (lumi.plug.mmeu01)](https://github.com/Koenkk/zigbee-OTA/blob/master/images/Xiaomi/20220210104855_OTA_lumi.plug.mmeu01_0.0.0_0024_20220123_3B6A73.ota)

[SP-EUC01 (lumi.plug.maeu01)](https://github.com/Koenkk/zigbee-OTA/blob/master/images/Xiaomi/20211209165104_OTA_lumi.plug.maeu01_0.0.0_0041_20211206_0C22EC.ota)

![grafik](https://user-images.githubusercontent.com/4005212/192048230-cd4e1a8b-ccd8-4d5e-9a43-a321b92fcb9a.png)

![grafik](https://user-images.githubusercontent.com/4005212/192048960-e030a9b2-6d64-4d26-aa64-f1586ed86b07.png)


- Delete the node in deCONZ GUI (right click on the node), reset and re-pair the device

![grafik](https://user-images.githubusercontent.com/4005212/192049771-83830d77-fbf9-407e-93ad-ff451e9eb3f4.png)


If the devices still do not look like illustrated at the very top after firmware update (or if they already run on the referenced firmware), reset and re-pair it again. This can happen, if the so called _node descriptor reponse_ from the coordinator is not received at all or too late.