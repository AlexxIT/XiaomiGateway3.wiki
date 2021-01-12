Original author in community. Discuss [here](https://github.com/AlexxIT/XiaomiGateway3/issues/87).

Works if you bought a Gateway with Telnet password from the factory.

## Solder UART

Same step from [this instruction](https://github.com/AlexxIT/XiaomiGateway3/wiki/Downgrade-Firmware#solder-uart).

## Go to bootloader

Same step from [this instruction](https://github.com/AlexxIT/XiaomiGateway3/wiki/Downgrade-Firmware#go-to-bootloader).

## Read factory

1. Enable flash

   `<RealTek>snwbi`

2. Read factory from nand to memory

   `<RealTek>snwbrecc a0000000 180 1e0`

3. Display factory in memory

   `<RealTek>db a0000000 1e0`

4. Paste result to [this form](https://coderus.openrepos.net/mgl3telnet)

   Also paste gateway MAC-address (from router or Mi Home application).

5. Setup Home Assistant [component](https://github.com/AlexxIT/XiaomiGateway3#config) - it will open Telnet on gateway.

   Or use any miio client:

   ```
   php miio-cli.php --ip 192.168.1.123 --token 7766634c72хххххххх50743165 --sendcmd '{"id":0,"method":"enable_telnet_service", "params":[]}'
   ```

6. Enter gateway Telnet from your PC

   `telnet 192.168.1.123`, use `admin` for username and decoded password from step 4

7. Remove Telnet password:

   `passwd -d admin` (leave blank)