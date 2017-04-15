These pages document the differences between the [deCONZ REST API](http://dresden-elektronik.github.io/deconz-rest-doc/), v2_04_40 beta, and the [Philips Hue API](https://developers.meethue.com/philips-hue-api), v1.17.0.  Ultimately, we would like Philips Hue applications (like my [Homebridge plugin](https://github.com/ebaauw/homebridge-hue)) to work unaltered with deCONZ.

Section | Resource | Conclusion
------- | -------- | -------
[Bridge Discovery](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Bridge-Discovery) | | Incompatible.
[Lights](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Lights) | `/lights` | Largely compatible from an API perspective.  Handling of colours is different.
[Groups](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Groups) | `/groups` | Incompatible.
[Schedules](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Schedules) | `/schedules` | t.b.d.
[Scenes](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Scenes) | `/scenes` | Incompatible, but not used by homebridge-hue.
[Sensors](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Sensors) | `/sensors` | t.b.d.
[Rules](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Rules) | `/rules` | t.b.d.
[Configuration](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Configuration) | `/config` | Incompatible - deCONZ doesn't provide an unauthenticated GET `/api/config` (vs. GET `/api/<username>/config`).
[Info](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Info) | | Deprecated.
[Resourcelinks](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Resourcelinks) | `/resourcelinks` | Not used by homebridge-hue.
[Capabilities](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Capabilities) | `/capabilities` | Not used by homebridge-hue.