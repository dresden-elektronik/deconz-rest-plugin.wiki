Xiaomi Aqara double key wireless battery powered rocker switch.

Model: WXKG02LM

## Joining

1. Start sensor search in Phoscon App
2. Press and hold both buttons for more than 5 seconds until LED blinks

## REST-API

    GET /sensors/<id>

```json
{
    "manufacturername": "LUMI",
    "modelid": "lumi.sensor_86sw2",
    "type": "ZHASwitch",
    "uniqueid": "00:15:8d:00:01:2a:34:44-01-0006",
    "state":
    {
        "buttonevent": 1002,
        "lastupdated": "2017-11-04T19:14:12"
    }
}
```

### Button events

| Event | Name                     |
|-------|--------------------------|
| 1002  | Button one short press   |
| 2002  | Button two short press   |
| 3002  | Both buttons short press |
