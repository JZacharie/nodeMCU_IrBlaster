# NodeMCU Infra Red Blaster

This arduino code allow using nodeMCU as an IRBalster with TLS MQTT
The main idea is having an WIFI IR Blaster IOT device connecter to your own Broker with a good Security Level.
This is the first step to allow you using any Infra Red Device @home with IOT commande.

First you need edit the user_config.h with your MQTT broker and the fingerprint of your TLS certificate
const char*       broker      = ""; 
const char*       fingerprint = "";

After flashing, you should connect to the new Access point and finish the configuration.
WIFI and user configuration are store in the EEPROM.

You could subscribe to MQTT topic : "MCUMAC"/IR/get to get the IR signal from any device.

You could send to MQTT topic : "MCUMAC"/IR/send with JSON format as example:

<code>{"IR_RAW_DATA":"91-11-35-11-35-11-35-11-12-12-13-11-13-13-10-11-13-11-34-12-35-11-35-11-13-11-11-15-11-11-13-11-13-11-12-11-35-11-12-11-13-11-13-11-13-11-13-11-12-12-35-11-13-11-35-11-35-11-35-11-35-11-35-11-35-11-",
"IR_PROTOCOL":"SAMSUNG",
"IR_RAW_DATA_LENGTH":"68" ,
"HEXCODE" : "0xE0E040BF" }
</code>

The number in the nomal code divided by 50 to reduce the size of the message.

## Requirements & Tested Versions

### Board Support & IDE
- **Arduino IDE**: 1.8.x / 2.x (or `arduino-cli`)
- **ESP8266 Board Package**: `esp8266` (`https://arduino.esp8266.com/stable/package_esp8266com_index.json`) — tested with **3.1.2** (`esp8266:esp8266:nodemcuv2`)

### Required Libraries
Install via Arduino Library Manager:
- **IRremoteESP8266** (`crankyoldgit/IRremoteESP8266`) — tested with **2.9.0** (compatible with 1.x & 2.x)
- **WiFiManager** (`tzapu/WiFiManager`) — tested with **2.0.17** (requires **>= 0.12.0** for `setConfigPortalTimeout`)
- **PubSubClient** (`knolleary/pubsubclient`) — tested with **2.8.0** (requires **>= 2.6.0** for `setServer` / `setCallback`)
- **ArduinoJson** (`bblanchon/ArduinoJson`) — tested with **7.4.3** (compatible with 5.x, 6.x, and 7.x)

> **Note:** Arduino IDE / `arduino-cli` requires the sketch folder name to match `NodeMCU_IRBLASTER.ino` (rename the cloned folder to `NodeMCU_IRBLASTER` if needed).

## Troubleshooting Compilation Errors
- `'class WiFiManager' has no member named 'setConfigPortalTimeout'`: Upgrade `WiFiManager` to `>= 0.12.0` (2.0.x recommended).
- `'class PubSubClient' has no member named 'setServer'` / `'setCallback'` or `'MQTT_MAX_PACKET_SIZE' was not declared`: Ensure you have **knolleary/PubSubClient** (`>= 2.6.0`) installed (not an older v1.x or conflicting fork). `NodeMCU_IRBLASTER.ino` also defines a fallback `MQTT_MAX_PACKET_SIZE` of `512` if not already defined.
