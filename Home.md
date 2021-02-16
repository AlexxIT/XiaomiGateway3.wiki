## Main method

Gateway with **any firmware** can be [flashed to custom firmware](https://github.com/serrj-sv/lumi.gateway.mgl03/tree/main/uart_recovery).

Recommended version [custom/mgl03_1.4.6_0012](https://github.com/serrj-sv/lumi.gateway.mgl03/tree/main/firmware/custom/mgl03_1.4.6_0012_mod20210127). And that's why:
- custom can remove telnet password, stock version - can't
- custom has fix for offline BLE
- v1.4.6 is more stable than v1.4.7
- for now I'm developing and testing component on v1.4.6

Article about flashing in [Russian](https://simple-ha.ru/posts/261) language and [Google Translate](https://translate.google.com/translate?sl=ru&tl=en&u=https://simple-ha.ru/posts/261).

## Other options

If you accidentally updated from **v1.4.6_0030 and lower** to any firmware - [downgrade firmware](https://github.com/AlexxIT/XiaomiGateway3/wiki/Downgrade-Firmware)

If you bought gateway with **v1.4.6_0043** firmware (2020.10 on the box) - [decode telnet password](https://github.com/AlexxIT/XiaomiGateway3/wiki/Decode-Telnet-Password)

If you bought gateway with **v1.4.7_0063** firmware (2020.11 on the box) - only main method suits for you

## Useful links

- [USB TO TTL 5V 3.3V](https://www.aliexpress.com/item/32340783857.html) or [this](https://www.aliexpress.com/item/32827321415.html) model - `3.3v` important!
- [PCB Clamp](https://www.aliexpress.com/item/4001197263516.html) **no need to solder!** Size: `2.54mm` and `3P` or more
- [Ethernet Connector](https://www.aliexpress.com/item/33017447953.html) if you want to [solder it](https://raw.githubusercontent.com/serrj-sv/lumi.gateway.mgl03/main/media/mgl03_back_uart_eth.jpg)

## Opening the case

[![Opening the case Xiaomi Gateway 3](https://img.youtube.com/vi/4Ooh6WABJXU/mqdefault.jpg)](https://www.youtube.com/watch?v=4Ooh6WABJXU)

<img src="https://user-images.githubusercontent.com/511909/101882008-50bb6380-3ba6-11eb-8a86-1953ba36ea19.jpg" width="320">