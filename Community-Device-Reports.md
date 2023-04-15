This page collects community reports for device support. A report here is just telling you the experience of another user from the community, but it does not mean the device is officially supported:

#### Sections

  * [Supported Lights](#lights)
  * [Supported Sensors](#supported-sensors)
  * [Supported Wireless Switches](#supported-wireless-switches)
  * [Supported Smart Plugs / In-Wall Switches / Power Meters](#supported-smart-plugs--in-wall-switches--power-meters)
  * [Other supported devices](#other-supported-devices)

## Lights
| Vendor  | Product            | Description  | Remark/Issues  
| ------- | ------------------ | ------------ | -----------------
| 3A Smart Home DE | RGBW-LED-Strip-Controller (Model: LXT56-LS27LX1.7) | [Amazon product page](https://www.amazon.de/gp/product/B07XCWSZCS/ref=ppx_yo_dt_b_asin_title_o05_s00?ie=UTF8&psc=1) | Working out of the Box (CCT or Hue/Sat) |
| Sengled | Smart Bulb A19 | [Amazon product page](https://www.amazon.com/gp/product/B01N7I4X94/ref=ppx_yo_dt_b_asin_title_o01_s00?ie=UTF8&psc=1) | Working out of the box |
| Müller | Tint LED Panel 404046| [Müller product page](https://www.mueller-licht.de/produktinformationen/artikel/404046/) | Working since Deconz 2.9.1 |
| Gledopto| all| [Gledopto product page](https://www.gledopto.eu/zigbee-led-indoor-stripe-bulb-light) | Working out of the Box |
## Sensors
| Vendor  | Product            | Description  | Remark/Issues  
| - | ---------------------- | --------- | -----------------
## Wireless Switches
| Vendor  | Product            | Description  | Remark/Issues  
| - | ---------------------- | --------- | -----------------
## Smart Plugs / In-Wall Switches / Power Meters
| Vendor  | Product            | Description  | Remark/Issues  
| ------- | ------------------ | ------------ | -------------
| tuya | QS-Zigbee-S04-2C-LN | 2 Gang Zigbee Switch Module [aliexpress](http://aliexpress.com/wholesale?SearchText=2+Gang+Zigbee+Switch+Module) | reported manufacturer Heiman, product TS0003, discovered as 2 'light' in phoscon, works as 2 'switch' in HA
| Merten |MEG1971-3005 |  Wiser Relais-Schalter ready2use System M in Wall switch | reported as Schneider Electric 1GANG/SWITCH/1,  for pairing see:  https://github.com/dresden-elektronik/deconz-rest-plugin/issues/1615#issuecomment-713817648
| Modemix | MOD037 | Smart plug | Reported as TS011F by _TZ3000_gjnozsaz, working out of the box
| Modemix | MOD006 | Smart plug - 2 ch | Reported as TS002 by _TZ3000_gjnozsaz, working out of the box, no option to set "startup state on/off"
| SILVERCREST/Lidl | HG06338 | [3 sockets with 4 USB ports](https://www.lidl.de/p/silvercrest-steckerleiste-zigbee-smart-home/p100335221) | Working out of the Box