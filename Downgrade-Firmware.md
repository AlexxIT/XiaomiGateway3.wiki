Original authors [@serrj-sv](https://github.com/serrj-sv) and [@rezmus](https://github.com/rezmus). Discuss [here](https://github.com/AlexxIT/XiaomiGateway3/issues/87).

Works only if the previous firmware was with an open Telnet.  
If you upgraded twice to a bad firmware, it does not work.  
If you have bad firmware from the factory - it does not work.  

## Solder UART

1. Open Gateway

<img src="https://user-images.githubusercontent.com/511909/98269111-6da8b980-1f9e-11eb-82ef-d435a900edf1.jpg" width="640">

2. Solder **USB UART** adapter (GND to GND, RX to TX, TX to RX)

<img src="https://user-images.githubusercontent.com/511909/98268507-a8f6b880-1f9d-11eb-80f6-3ae2bee27c5e.png" width="640">

3. Connect adapter to USB. UART setting: 38400 8n1, disable flow control (rts/cts)

4. Power gateway with build-in USB power

## Useful links

- https://community.home-assistant.io/t/xiaomi-mijia-smart-multi-mode-gateway-zndmwg03lm-support/159586/92
- https://community.home-assistant.io/t/xiaomi-mijia-smart-multi-mode-gateway-zndmwg03lm-support/159586/108
- https://github.com/AlexxIT/XiaomiGateway3/issues/87#issuecomment-719348076