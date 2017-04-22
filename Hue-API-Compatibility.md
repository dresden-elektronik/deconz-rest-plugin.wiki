These pages document the differences between the [deCONZ REST API](http://dresden-elektronik.github.io/deconz-rest-doc/), v2_04_40 beta, and the [Philips Hue API](https://developers.meethue.com/philips-hue-api), v1.17.0.  Ultimately, we would like Philips Hue applications (like my [Homebridge plugin](https://github.com/ebaauw/homebridge-hue)) to work unaltered with deCONZ.

Section | Resource | Conclusion
------- | -------- | -------
[Bridge Discovery](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Bridge-Discovery) | | Major application changes needed, see issue #19.
[Lights](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Lights) | `/lights` | Minor application changes needed.  <br>Handling of colours seems to be slightly different.
[Groups](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Groups) | `/groups` | Major application changes needed. <br>Notably deCONZ doesn't return the details per group on a GET of `/groups`, so groups need to be polled individually.
[Schedules](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Schedules) | `/schedules` | t.b.d.
[Scenes](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Scenes) | `/scenes` | Major application changes needed, but not used by homebridge-hue.
[Sensors](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Sensors) | `/sensors` | t.b.d.<br>Minor application changes needed, as deCONZ reports a different sensor type (e.g. `ZHASwitch` vs `ZLLSwitch` for the Hue dimmer switch).
[Rules](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Rules) | `/rules` | t.b.d.
[Configuration](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Configuration) | `/config` | t.b.d.
[Info](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Info) | | Deprecated.
[Resourcelinks](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Resourcelinks) | `/resourcelinks` | Missing from the deCONZ API, but not used by homebridge-hue.
[Capabilities](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Capabilities) | `/capabilities` | Missing from the deCONZ API, but not used by homebridge-hue.

### Notes
#### JSON formatting
Typically the deCONZ REST API returns the key/value pairs of an object in alphabetical order of the key, whereas the Hue API returns them in some pre-defined order.  This is not an issue from an API perspective, as JSON doesn't assign any meaning to the order of the key/value pairs in a JSON object.  Likewise, the formatting of JSON (whitespace, newlines) has no meaning.  
For readability, the JSON examples used in this Wiki are formatted and sorted.