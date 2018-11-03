Xiaomi Aqara single key wireless battery powered switch.

Model: WXKG12LM

## Joining

1. Start sensor search in Phoscon App
2. Press and hold the small button on the side for more than 5 seconds until LED blinks

## REST-API

    GET /sensors/<id>

```json
{
    "manufacturername": "LUMI",
    "modelid": "lumi.sensor_switch.aq3",
    "type": "ZHASwitch",
    "uniqueid": "00:15:8d:00:01:6c:48:86-01-0006",
    "state":
    {
        "buttonevent": 1007,
        "lastupdated": "2018-11-03T04:29:12"
    },
    "config":
    {
        "battery": 100,
        "on": true,
        "reachable": true,
        "temperature": 2100
    }
}
```

### Button events

| Event | Button  | Action              |
|-------|---------|---------------------|
| 1002  | One     | single short press  |
| 1004  | One     | double short press  |
| 1001  | One     | hold                |
| 1003  | One     | hold release        |
| 1007  | One     | shake               |
