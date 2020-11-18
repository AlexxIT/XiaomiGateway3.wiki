Original author [@serrj-sv](https://github.com/serrj-sv), [@CODeRUS](https://github.com/CODeRUS) and community. Discuss [here](https://github.com/AlexxIT/XiaomiGateway3/issues/87).

Gateway keeps the previous firmware before the update and you can be loaded from it.  
If you update twice to a bad firmware, this method does not work.  
If you have bad firmware from the factory - this method does not work.  

## Solder UART

- UART adapter MUST be in 3.3V mode. The Gateway board is 5V intolerant
- Do not feed VCC from UART to Board. Use stock external power supply and micro-USB cable
- Do NOT touch any other test points (like TP16, TP17, etc), this is NOT NEEDED

1. Open Gateway

   <img src="https://user-images.githubusercontent.com/511909/98269111-6da8b980-1f9e-11eb-82ef-d435a900edf1.jpg" width="640">

2. Solder [USB UART](https://www.google.com/search?q=usb-uart) adapter (GND to GND, RX to TX, TX to RX)

   <img src="https://user-images.githubusercontent.com/511909/98268507-a8f6b880-1f9d-11eb-80f6-3ae2bee27c5e.png" width="640">

3. Connect adapter to USB. UART setting: 38400 8n1, disable flow control (rts/cts)

   ![](https://user-images.githubusercontent.com/511909/98331078-d6c71600-200c-11eb-8a18-592237dd2b62.png)

4. Power gateway with build-in USB power

5. Сheck if boot is OK and there are no artifacts in console. If there are artifacts - check the wires, change the USB UART.

## Go to bootloader

1. Turn off gateway power

2. Hold letter `u` on your keyboard in UART console and turn on gateway

3. When `<RealTek>` appears release letter `u` and enter two commands:

   `dbgmsg 9`

   and

   `ri 0 1 1`

## Switch boot to old firmware

**Attention:** ALWAYS keep all UART logs and/or backups!

1. Enable flash

   `<RealTek>snwbi`

2. Read boot_info from nand to memory

   `<RealTek>snwbrecc a0000000 140 800`

3. Display boot_info in memory

   `<RealTek>db a0000000 40`

   You will get something similar:

   ```
    [Addr]   .0 .1 .2 .3 .4 .5 .6 .7 .8 .9 .A .B .C .D .E .F
   A0000000: 7C 91 00 00 E4 58 01 01 01 01 00 20 EC 04 C8 CF     |....X..... ....
   A0000010: 00 00 20 EC 04 CB 19 00 00 82 80 04 62 C6 00 00     .. .........b...
   A0000020: 9A 40 04 72 E8 00 00 00 01 31 2E 30 2E 32 2E 30     .@.r.....1.0.2.0
   A0000030: 30 35 00 00 00 00 00 FF FF FF FF FF FF FF FF FF     05..............
   ```

4. Paste result to [this form](https://coderus.openrepos.net/mgl3bootinfo).

   Scroll down to **Swapped bootinfo dump** section
   
   It should change 4 bytes for first line:

   `A0000000: __ __ __ __ XX XX __ __ YY YY __ __ __ __ __ __`

5. Copy first command from **Bootinfo patch commands** section:

   `<RealTek>eb A0000000 7C 91 00 00 E5 59 01 01 00 00 00 20 EC 04 C8 CF`

   You usually don't need to use the rest of the commands because they don't change anything.

6. Check changes. Repeat step 3

   All lines must match **Swapped bootinfo dump** section from the calculator!

7. Clear nand before write

   `<RealTek>snwbeb 140`

8. Write boot_info from memory to nand

   `<RealTek>snwbwecc a0000000 140 800`

9. Reboot gateway (power off/on)

   Gateway should starts with previous firmware.

## Useful links

- https://community.home-assistant.io/t/xiaomi-mijia-smart-multi-mode-gateway-zndmwg03lm-support/159586/92
- https://community.home-assistant.io/t/xiaomi-mijia-smart-multi-mode-gateway-zndmwg03lm-support/159586/108
- https://github.com/AlexxIT/XiaomiGateway3/issues/87#issuecomment-719348076