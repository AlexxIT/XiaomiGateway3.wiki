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