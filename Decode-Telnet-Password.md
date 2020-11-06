Original author [@rezmus](https://github.com/rezmus). Discuss [here](https://github.com/AlexxIT/XiaomiGateway3/issues/87)

Works if you bought a Gateway with Telnet password from the factory.

## Solder UART

Same step from [this instruction](https://github.com/AlexxIT/XiaomiGateway3/wiki/Downgrade-Firmware#solder-uart).

## Go to bootloader

Same step from [this instruction](https://github.com/AlexxIT/XiaomiGateway3/wiki/Downgrade-Firmware#go-to-bootloader).

## Read boot_info

1. Enable flash

`<RealTek>snwbi`

2. Read boot_info to from nand to memory

`<RealTek>NANDR 0xc0000 0xa0a00000 480`

3. Display boot_info in memory

`<RealTek>db 0xa0a00000 480`

4. Paste result in Telegram [community](https://t.me/xiaomi_gw_v3_hack) or [github](https://github.com/AlexxIT/XiaomiGateway3/issues/87)

5. Also paste gateway MAC-address (from router or Mi Home application).

6. Wait for answer with your password for Telnet.

7. Disable Telnet password on gateway...