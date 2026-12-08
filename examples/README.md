# Examples

The examples load the checked-out component from `../components`. To use the examples outside this repository, replace their `external_components` blocks with the [GitHub source declaration](../README.md#install).

| Setup | Sender | Receiver | Channel |
| --- | --- | --- | --- |
| Wi-Fi hub with lights off Wi-Fi | [1-hub.yaml](1-hub.yaml) | [1-light.yaml](1-light.yaml) | Match `radio_channel` to the hub's 2.4 GHz Wi-Fi channel. |
| Hub with a dedicated UART radio | [1-hub-serial.yaml](1-hub-serial.yaml) | [1-light.yaml](1-light.yaml) | Match `radio_channel` to the relay sketch's `WIFI_CHANNEL`. Both default to 7. |
| Physical switch and a light on Wi-Fi | [2-switch.yaml](2-switch.yaml) | [2-light.yaml](2-light.yaml) | Connect both devices to access points on the same 2.4 GHz channel. |

Replace the placeholder MAC addresses with the receivers' Wi-Fi station MAC addresses and set your Wi-Fi credentials. Both hub entries use light number `1` because each targets a separate receiver. For one receiver, keep the first hub entry. For two, give each receiver its own ESPHome name and use its own MAC address on the hub.

The ESP-01 examples use RX (`GPIO3`) for the LED data line. Disconnect the serial programmer's TX wire during normal operation so the ESP8266 can drive that pin. The D1 mini switch uses a button between D1 (`GPIO5`) and ground. Adjust the board, pins, and LED type for your hardware.

The two hub examples include optional relay-controlled power for the lights. Adjust the power supply pin and its inversion for your relay, or remove the `power_supply` block and its references for independently powered lights. The UART setup also needs the [ESP8266 relay sketch](../README.md#uart-relay).

From the repository root, validate a configuration with `esphome config examples/1-hub.yaml` or build it with `esphome compile examples/1-hub.yaml`.
