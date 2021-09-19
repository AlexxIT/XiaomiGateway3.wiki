All commands executed with `remote.send_command` service (Developer Tools > Services):

```yaml
script:
  reboot_gateway:
    sequence:
    - service: remote.send_command
      entity_id: remote.0x0123456789abcdef_pair  # change to your gateway
      data:
        command: reboot
```

## Update Zigbee device firmware

- Works only on gateway firmware `v1.4.6_0012` and more, integration version `master`
- You can check update progress in device page (firmware attribute)

```yaml
command: ota
device: 158d000829daf55  # change to your device IEEE without leading zeros
```

Thanks to [zigbee2mqtt](https://www.zigbee2mqtt.io/) project! You can check available firmwares [here](https://github.com/Koenkk/zigbee-OTA/blob/master/index.json).

## Send raw miio command

- Works only on integration version `master`
- Command result will be in Hass Notifications
- You don't need to send `"id":123` or `"params":[]` - the component will insert them automatically

```yaml
command: miio {"method":"miIO.info"}
```

### Set Aqara Bulb power-off memory

- Works only on gateway firmware `v1.4.7_0063` and more, integration version `master`
- Change `sid` to your zigbee bulb IEEE number, example: `light.0x158d000829daf55_light` => `lumi.158d000829daf55`

```yaml
command: miio {"method":"set_device_prop","params":{"sid":"lumi.158d000829daf55","poweroff_memory":1}}
```

### Set Aqara Relay interlock mode

- Works only on integration version `master`
- Change `sid` to your zigbee device IEEE number, example: `switch.0x158d000829daf55_channel_1` => `lumi.158d000829daf55`

```yaml
command: miio {"method":"set_device_prop","params":{"sid":"lumi.158d000829daf55","enable_motor_mode":1}}
```

### Change Aqara Wall Button E1 Mode

- Works only on integration version `master`
- Change `did` to your zigbee device IEEE number, example: `switch.0x158d000829daf55_channel_1` => `lumi.158d000829daf55`
- Use `"value":1` for **Speed Mode** and `"value":2` for **Multi Function Mode**
- use `"siid":6` for **Single Wall Button E1** and `"siid":5` for **Double Wall Button E1**
- Fast click any button five times, gateway beeps, you have 5-10 seconds for send command

```yaml
command: miio {"method":"set_properties","params":[{"did":"lumi.158d000829daf55","siid":6,"piid":1,"value":2}]}
```

## Reboot Gateway

```yaml
command: reboot
```

## Change Zigbee channel

```yaml
command: channel 15  # I saw values: 11, 15, 20, 25
```

## Change Zigbee TX power

**Attention:** I don’t know if it’s safe to change the channel and power of the gateway. Use at your own risk.

```yaml
command: power 7  # I saw values: 0, 7, 30
```

## Dump data folder

After running this command, a file should appear in the HA configuration folder: `/config/192.168.1.123_main.tar.gz`. It contains private information from your gateway, including your WiFi password. Do not post this file publicly.

```yaml
command: dump
```

## Run FTP server

```yaml
command: ftp  # user guest without password
```