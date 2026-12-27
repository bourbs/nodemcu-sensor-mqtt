# nodemcu-sensor-mqtt
Reports home alarm door sensors to [Home Assistant](https://www.home-assistant.io/) from a NodeMCU (ESP8266) board.

The project is moving from a NodeMCU Lua script that used MQTT to [ESPHome](https://esphome.io/) and its native Home Assistant API. The original script is still here, see [Original Lua version](#original-lua-version).

## Hardware
* NodeMCU Development Board (can easily be found on [Amazon](https://www.amazon.com/HiLetgo-Version-NodeMCU-Internet-Development/dp/B010O1G1ES/) or [AliExpress](https://www.aliexpress.com/item/1PCS-Wireless-module-CH340-NodeMcu-V3-Lua-WIFI-Internet-of-Things-development-board-based-ESP8266/32665100123.html))

* Door sensors (any kind of switch will do)

## Wiring
Each switch connects one pin to ground. The ESP8266's internal pull-up resistors are used, so no other parts are needed.

| Door | Board pin | GPIO |
|---|---|---|
| Front Door | D1 | GPIO5 |
| Back Door | D2 | GPIO4 |
| Garage Entry | D5 | GPIO14 |

When a door is closed, its switch is closed and the pin reads low. When the door is open, the pin reads high.

![Wiring diagram: Front Door on D1, Back Door on D2 and Garage Entry on D5, each switched to GND](extra/wiring.svg)

**Check the garage door wire before you power the board.** Older versions of this diagram showed it on D3 (GPIO0). The ESP8266 reads GPIO0 when it starts, so a closed door on that pin stops the program from running. If you add more doors, avoid D3, D4 and D8 for the same reason.

## Original Lua version
The Lua script publishes `open` or `closed` over MQTT to one topic per door. It uses the same wiring.

**secrets.lua** contains the WiFi SSID/PSK and the MQTT broker credentials. Use `secrets.lua.example` as a base.

**config.lua** contains the pin to door mappings, the MQTT topic prefix and the payloads. It uses the board's pin numbers (1, 2 and 5 for D1, D2 and D5), not GPIO numbers.

It needs a NodeMCU firmware build from the [Cloud Build Service](http://nodemcu-build.com/) with these modules:
* file
* gpio
* mqtt
* net
* node
* tmr
* uart
* wifi

## Other Links
This project is based on [patrickeasters/nodemcu-sensor-mqtt](https://github.com/patrickeasters/nodemcu-sensor-mqtt).

[Original blog post](https://patrickeasters.com/integrating-existing-home-security-sensors-with-mqtt/)

[Patrick Easters' full Home Assistant Configuration](https://github.com/patrickeasters/smart-house)
