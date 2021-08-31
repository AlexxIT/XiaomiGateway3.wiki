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

## Send raw miio command

**Works only on latest master version**

- Command result will be in Hass Notifications
- You don't need to send `"id":123` or `"params":[]` - the component will insert them automatically

```yaml
command: miio {"method":"miIO.info"}
```

### Update Zigbee device firmware

1. Change `did` to your zigbee device IEEE number, example: `switch.0x158d000829daf55_switch` => `lumi.158d000829daf55`
2. Change OTA link to your device model:
   - find zigbee model in device page, example `ZNCZ02LM` => `lumi.plug`
   - find OTA link [here](https://github.com/Koenkk/zigbee-OTA/blob/master/index.json), thanks to [zigbee2mqtt](https://www.zigbee2mqtt.io/) project!
   - change host in link: `github.com` => `raw.githubusercontent.com`

```yaml
command: miio {"method":"miIO.subdev_ota","params":{"did":"lumi.158d000829daf55","subdev_url":"https://raw.githubusercontent.com/Koenkk/zigbee-OTA/master/images/Xiaomi/OTA_lumi.plug_V90_20191220_E2AB53.20200106152408.ota"}}
```

### Set Aqara Bulb power-off memory

Change `did` to your zigbee bulb IEEE number, example: `light.0x158d000829daf55_light` => `lumi.158d000829daf55`

```yaml
command: miio {"method":"set_device_prop","params":{"sid":"lumi.158d000829daf55","poweroff_memory":1}}
```

### Set Aqara Relay interlock mode

Change `did` to your zigbee device IEEE number, example: `switch.0x158d000829daf55_channel_1` => `lumi.158d000829daf55`

```yaml
command: miio {"method":"set_device_prop","params":{"sid":"lumi.158d000829daf55","enable_motor_mode":1}}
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