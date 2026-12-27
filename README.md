# nodemcu-sensor-mqtt
Reports home alarm door sensors to [Home Assistant](https://www.home-assistant.io/) from a NodeMCU (ESP8266) board.

It runs [ESPHome](https://esphome.io/) and uses its native Home Assistant API. The NodeMCU Lua script it replaced is kept in `archive/lua/`, see [Original Lua version](#original-lua-version).

## Hardware
* NodeMCU Development Board (can easily be found on [Amazon](https://www.amazon.com/HiLetgo-Version-NodeMCU-Internet-Development/dp/B010O1G1ES/) or [AliExpress](https://www.aliexpress.com/item/1PCS-Wireless-module-CH340-NodeMcu-V3-Lua-WIFI-Internet-of-Things-development-board-based-ESP8266/32665100123.html))

* Door sensors (any kind of switch will do)

## Wiring
Each switch connects one pin to ground. The ESP8266's internal pull-up resistors are used, so no other parts are needed.

| Door | Board pin | GPIO |
|---|---|---|
| Front Door | D1 | GPIO5 |
| Garage Entry | D2 | GPIO4 |
| Back Door | D5 | GPIO14 |

When a door is closed, its switch is closed and the pin reads low. When the door is open, the pin reads high.

![Wiring diagram: Front Door on D1, Garage Entry on D2 and Back Door on D5, each switched to GND](extra/wiring.svg)

If you add more doors, avoid D3, D4 and D8. The ESP8266 reads those pins when it starts, so a switch on one of them can stop the board from booting. Older versions of this diagram showed other pins for the garage and back doors; the table above matches the installed wiring.

## ESPHome setup
**esphome/door-sensor.yaml** contains the device settings and the door pins. The device is named `door-sensor` and connects to Home Assistant over the encrypted native API, with no MQTT broker.

**esphome/secrets.yaml.example** lists the secrets it needs:

| Key | Value |
|---|---|
| `wifi_ssid` | WiFi network name |
| `wifi_password` | WiFi password |
| `door_sensor_api_key` | Encryption key, a random 32-byte value in base64. Create one with `openssl rand -base64 32`. |

1. Copy `door-sensor.yaml` to your ESPHome configuration folder.
2. Add the three keys to the `secrets.yaml` in that folder. If you already have a `secrets.yaml`, add to it instead of replacing it. Never commit it.
3. Install over a USB data cable the first time. Later updates can go over WiFi and use the same encryption key. See ESPHome's [connection guide](https://esphome.io/guides/physical_device_connection/).
4. Add the device in Home Assistant under **Settings > Devices & services**, and enter the encryption key if asked.

Home Assistant then shows **Front Door**, **Back Door** and **Garage Entry**, plus a diagnostic **Status** sensor.

Flashing ESPHome replaces the Lua firmware and script, and the old `door/alarm/...` MQTT topics stop. Point any automations that use them at the new entities.

## Original Lua version
The Lua files are in `archive/lua/` and are no longer used. The script publishes `open` or `closed` over MQTT to one topic per door. It uses the same three pins, but `config.lua` names pin 2 Back Door and pin 5 Garage Entry, the opposite of the wiring above. Swap those two names if you go back to it.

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
