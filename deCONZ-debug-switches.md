[s6-init] making user provided files available at /var/run/s6/etc...exited 0.
[s6-init] ensuring user provided files have correct perms...exited 0.
[fix-attrs.d] applying ownership & permissions fixes...
[fix-attrs.d] done.
[cont-init.d] executing container initialization scripts...
[cont-init.d] firmware.sh: executing... 
[21:51:53] INFO: GCFFlasher V3_16 (c) dresden elektronik ingenieurtechnik gmbh
Path             | Vendor | Product | Serial     | Type
-----------------+--------+---------+------------+-------
/dev/ttyAMA0     | 0x0000 | 0x0000  |            | RaspBee 
/dev/ttyACM0     | 0x1CF1 | 0x0030  |            | ConBee II 
[cont-init.d] firmware.sh: exited 0.
[cont-init.d] nginx.sh: executing... 
[cont-init.d] nginx.sh: exited 0.
[cont-init.d] novnc.sh: executing... 
[cont-init.d] novnc.sh: exited 0.
[cont-init.d] done.
[services.d] starting services
[services.d] done.
[20:51:53] INFO: Running the IKEA OTA updater...
[20:51:53] INFO: Running the OSRAM LEdvance OTA updater...
[21:51:53] INFO: Websockify waiting for VNC to start
[20:51:53] INFO: Starting udevd...
[20:51:53] INFO: Running the deCONZ OTA updater...
[20:51:53] INFO: Can't fetch data from osram!
[21:51:54] INFO: Starting VNC server (local/yes)...
[21:51:54] INFO: Starting websockify...
WebSocket server settings:
  - Listen on 127.0.0.1:5901
  - Flash security policy server
  - Web server. Web root: /usr/share/novnc
  - No SSL/TLS support (no cert file)
  - proxying from 127.0.0.1:5901 to 127.0.0.1:5900
[21:51:57] INFO: deCONZ waiting for VNC to start
[21:51:58] INFO: Starting the deCONZ gateway...
QCoreApplication::arguments: Please instantiate the QApplication object first
libpng warning: iCCP: known incorrect sRGB profile
libpng warning: iCCP: known incorrect sRGB profile
[20:52:01] INFO: Starting Nginx...
2020/12/09 20:52:01 [notice] 325#325: using the "epoll" event method
2020/12/09 20:52:01 [notice] 325#325: nginx/1.14.2
2020/12/09 20:52:01 [notice] 325#325: OS: Linux 4.19.127-v7
2020/12/09 20:52:01 [notice] 325#325: getrlimit(RLIMIT_NOFILE): 1048576:1048576
2020/12/09 20:52:01 [notice] 325#325: start worker processes
2020/12/09 20:52:01 [notice] 325#325: start worker process 902
172.30.32.2 - - [09/Dec/2020:20:52:05 +0000] "GET /pwa/devices-sensors.html?_v=f1740c4a4426c9ec6990387e5a845d1f1d7ede92,11,3,21&gwid=0000000000000000 HTTP/1.1" 200 131983 "http://192.168.0.26:8123/api/hassio_ingress/3QAlU10-wd2Uu7tE9SF2DmBu7HZ7hI4Rwlnleqb6Az4/pwa/settings-gateway2.html?_v=f1740c4a4426c9ec6990387e5a845d1f1d7ede92,11,3,21&gwid=0000000000000000" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/87.0.4280.88 Safari/537.36"
172.30.32.2 - - [09/Dec/2020:20:52:06 +0000] "GET /api/235159C37F/config?_=1607547125919 HTTP/1.1" 200 1977 "http://192.168.0.26:8123/api/hassio_ingress/3QAlU10-wd2Uu7tE9SF2DmBu7HZ7hI4Rwlnleqb6Az4/pwa/devices-sensors.html?_v=f1740c4a4426c9ec6990387e5a845d1f1d7ede92,11,3,21&gwid=0000000000000000" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/87.0.4280.88 Safari/537.36"
172.30.32.2 - - [09/Dec/2020:20:52:06 +0000] "GET /api/235159C37F/config?_=1607547125920 HTTP/1.1" 200 1977 "http://192.168.0.26:8123/api/hassio_ingress/3QAlU10-wd2Uu7tE9SF2DmBu7HZ7hI4Rwlnleqb6Az4/pwa/devices-sensors.html?_v=f1740c4a4426c9ec6990387e5a845d1f1d7ede92,11,3,21&gwid=0000000000000000" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/87.0.4280.88 Safari/537.36"
172.30.32.2 - - [09/Dec/2020:20:52:06 +0000] "GET /api/235159C37F/sensors/new HTTP/1.1" 200 34 "http://192.168.0.26:8123/api/hassio_ingress/3QAlU10-wd2Uu7tE9SF2DmBu7HZ7hI4Rwlnleqb6Az4/pwa/devices-sensors.html?_v=f1740c4a4426c9ec6990387e5a845d1f1d7ede92,11,3,21&gwid=0000000000000000" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/87.0.4280.88 Safari/537.36"
172.30.32.2 - - [09/Dec/2020:20:52:06 +0000] "GET /pwa/images/favicon/favicon-32x32.png HTTP/1.1" 200 1122 "http://192.168.0.26:8123/api/hassio_ingress/3QAlU10-wd2Uu7tE9SF2DmBu7HZ7hI4Rwlnleqb6Az4/pwa/devices-sensors.html?_v=f1740c4a4426c9ec6990387e5a845d1f1d7ede92,11,3,21&gwid=0000000000000000" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/87.0.4280.88 Safari/537.36"
QObject::connect: Cannot queue arguments of type 'QTextBlock'
(Make sure 'QTextBlock' is registered using qRegisterMetaType().)
QObject::connect: Cannot queue arguments of type 'QTextCursor'
(Make sure 'QTextCursor' is registered using qRegisterMetaType().)
172.30.32.2 - - [09/Dec/2020:20:52:06 +0000] "GET /api/235159C37F/sensors?_=1607547125921 HTTP/1.1" 200 440 "http://192.168.0.26:8123/api/hassio_ingress/3QAlU10-wd2Uu7tE9SF2DmBu7HZ7hI4Rwlnleqb6Az4/pwa/devices-sensors.html?_v=f1740c4a4426c9ec6990387e5a845d1f1d7ede92,11,3,21&gwid=0000000000000000" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/87.0.4280.88 Safari/537.36"
172.30.32.2 - - [09/Dec/2020:20:52:06 +0000] "GET /api/235159C37F/sensors?_=1607547125922 HTTP/1.1" 200 440 "http://192.168.0.26:8123/api/hassio_ingress/3QAlU10-wd2Uu7tE9SF2DmBu7HZ7hI4Rwlnleqb6Az4/pwa/devices-sensors.html?_v=f1740c4a4426c9ec6990387e5a845d1f1d7ede92,11,3,21&gwid=0000000000000000" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/87.0.4280.88 Safari/537.36"
172.30.32.2 - - [09/Dec/2020:20:52:07 +0000] "GET /api/235159C37F/sensors/new?_=1607547125923 HTTP/1.1" 200 34 "http://192.168.0.26:8123/api/hassio_ingress/3QAlU10-wd2Uu7tE9SF2DmBu7HZ7hI4Rwlnleqb6Az4/pwa/devices-sensors.html?_v=f1740c4a4426c9ec6990387e5a845d1f1d7ede92,11,3,21&gwid=0000000000000000" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/87.0.4280.88 Safari/537.36"
172.30.32.2 - - [09/Dec/2020:20:52:09 +0000] "GET /pwa/settings-gateway2.html?_v=f1740c4a4426c9ec6990387e5a845d1f1d7ede92,11,3,21&gwid=0000000000000000 HTTP/1.1" 200 53610 "http://192.168.0.26:8123/api/hassio_ingress/3QAlU10-wd2Uu7tE9SF2DmBu7HZ7hI4Rwlnleqb6Az4/pwa/devices-sensors.html?_v=f1740c4a4426c9ec6990387e5a845d1f1d7ede92,11,3,21&gwid=0000000000000000" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/87.0.4280.88 Safari/537.36"
172.30.32.2 - - [09/Dec/2020:20:52:09 +0000] "GET /websocket HTTP/1.1" 101 0 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/87.0.4280.88 Safari/537.36"
172.30.32.2 - - [09/Dec/2020:20:52:09 +0000] "GET /api/235159C37F/config?_=1607547129848 HTTP/1.1" 200 1977 "http://192.168.0.26:8123/api/hassio_ingress/3QAlU10-wd2Uu7tE9SF2DmBu7HZ7hI4Rwlnleqb6Az4/pwa/settings-gateway2.html?_v=f1740c4a4426c9ec6990387e5a845d1f1d7ede92,11,3,21&gwid=0000000000000000" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/87.0.4280.88 Safari/537.36"
172.30.32.2 - - [09/Dec/2020:20:52:09 +0000] "GET /api/235159C37F/config?_=1607547129850 HTTP/1.1" 200 1977 "http://192.168.0.26:8123/api/hassio_ingress/3QAlU10-wd2Uu7tE9SF2DmBu7HZ7hI4Rwlnleqb6Az4/pwa/settings-gateway2.html?_v=f1740c4a4426c9ec6990387e5a845d1f1d7ede92,11,3,21&gwid=0000000000000000" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/87.0.4280.88 Safari/537.36"
172.30.32.2 - - [09/Dec/2020:20:52:09 +0000] "GET /api/235159C37F/config?_=1607547129849 HTTP/1.1" 200 1977 "http://192.168.0.26:8123/api/hassio_ingress/3QAlU10-wd2Uu7tE9SF2DmBu7HZ7hI4Rwlnleqb6Az4/pwa/settings-gateway2.html?_v=f1740c4a4426c9ec6990387e5a845d1f1d7ede92,11,3,21&gwid=0000000000000000" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/87.0.4280.88 Safari/537.36"
172.30.32.2 - - [09/Dec/2020:20:52:16 +0000] "GET /api/235159C37F/config?_=1607547129851 HTTP/1.1" 200 1977 "http://192.168.0.26:8123/api/hassio_ingress/3QAlU10-wd2Uu7tE9SF2DmBu7HZ7hI4Rwlnleqb6Az4/pwa/settings-gateway2.html?_v=f1740c4a4426c9ec6990387e5a845d1f1d7ede92,11,3,21&gwid=0000000000000000" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/87.0.4280.88 Safari/537.36"
172.30.32.2 - - [09/Dec/2020:20:52:17 +0000] "GET /api/235159C37F/config?_=1607547129852 HTTP/1.1" 200 1977 "http://192.168.0.26:8123/api/hassio_ingress/3QAlU10-wd2Uu7tE9SF2DmBu7HZ7hI4Rwlnleqb6Az4/pwa/settings-gateway2.html?_v=f1740c4a4426c9ec6990387e5a845d1f1d7ede92,11,3,21&gwid=0000000000000000" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/87.0.4280.88 Safari/537.36"