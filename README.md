# ESP-NOW integration for ESPHome

This project builds on [iphong's ESPHome ESP-NOW integration](https://github.com/iphong/esphome-espnow) and [MeshRC](https://github.com/iphong/lib-esp-rc).

## Introduction

### Purpose

The purpose of this software is to enable communication between ESP devices without requiring them to join a Wi-Fi network. In the example, the hub controls the light on another node. I have tried to make the communication as lightweight as possible and similar to service calls in Home Assistant. The diagram shows how the hub passes commands to the lights.

![Communication diagram](./img/Dataflow_example.svg)

### Features

- An ESPHome node can control the colour, effects, and brightness of a light on another node, depending on the light type. The MAC address selects the receiver and `light_number` selects a light on that receiver.
- Hubs and receivers support ESP32 and ESP8266. Light types include binary, monochromatic, RGB, RGBW, and RGBWW.
- The hub sends its configured `default_transition_length` with dimmable light commands.
- Nodes can use [ESPHome Wi-Fi](https://esphome.io/components/wifi/) or operate on a fixed ESP-NOW channel without joining a network. The [fixed-channel light example](examples/1-light.yaml) uses `espnow.channel`.
- I have my lights connected behind a relay that turns on their power when they need to produce light. With `power_supply` configured, the hub gives a newly powered receiver time to boot before sending the command.
- An optional [dedicated ESP8266](examples/1-hub-serial.yaml) can relay commands from the hub over UART.

## Install

Use **ESPHome 2026.11.0 or later** on ESP8266 or ESP32. Add this block to each ESPHome device that uses the integration. [ESPHome external components documentation](https://esphome.io/components/external_components/)

```yaml
external_components:
  - source: github://tomrusteze/esphome-esp-now@feat/use-esphome-package
    components: [esp_now_light]
```

For a local checkout, see the [example configurations](examples/README.md).

### Configure a hub and receiver

Set `mac_address` on the hub to the receiver's Wi-Fi station MAC address. For a receiver in Wi-Fi access-point-only mode, use its soft-AP MAC address. The package registers outgoing peers with ESPHome's built-in `espnow` component. A hub that joins Wi-Fi uses the access point's channel. A hub using ESP-NOW directly without Wi-Fi needs an explicit `espnow.channel`. [ESPHome ESP-NOW documentation](https://esphome.io/components/espnow/)

```yaml
# Hub entries for a device already configured with wifi:
espnow:
  id: radio

light:
  - platform: esp_now_light
    name: "Garden Light"
    espnow_id: radio
    mac_address: "02:00:00:00:00:01"
    light_type: rgb
    light_number: 1
```

On the receiver, point `light_id` at an existing ESPHome light. Use the same light type and number at both ends. If the receiver joins Wi-Fi, omit `channel` and make sure its access point uses the sender's channel.

```yaml
# Receiver entries for a device that uses ESP-NOW without wifi:
espnow:
  id: radio
  channel: 7

esp_now_light:
  espnow_id: radio
  receivers:
    - light_id: garden_light
      light_type: rgb
      light_number: 1
```

- `light_type` accepts `binary`, `monochromatic`, `rgb`, `rgbw`, and `rgbww`.
- `light_number` defaults to `1` and accepts `1` through `9`. Give each light on the same receiver a different number. Lights on different devices can reuse a number.
- `espnow_id` is optional on the receiver when there is only one `espnow` instance. Set `source_address` on the receiver to accept commands from a specific transmitter MAC.
- For RGBW, either target a single RGBW light or set `white_light_id` to a separate monochromatic light alongside the RGB target.
- Define effects on the physical light. To expose those effects on the hub, add automation effects with the same names and a no-op sequence such as `delay: 0ms`. The sender forwards the effect name and the configured default transition length for dimmable lights.
- An optional `power_supply` on each hub light holds an ESPHome power supply on while the light is on. Set its `enable_time` to allow the receiver to boot and its `keep_on_time` to allow an off command and transition to finish.

The hub state is optimistic. A change made on the receiver is independent of the hub's state.

### UART relay

Flash [serial-to-espnow.ino](serial-to-espnow/serial-to-espnow.ino) with the Arduino ESP8266 core. Set the `WIFI_CHANNEL` constant in the sketch to match the receivers. Connect the hub's TX to the relay's RX, the hub's RX to the relay's TX, and share ground. Use 3.3 V logic and supply appropriate power to the relay.

Use `uart_id` in place of `espnow_id` on each hub light. Set the UART to 115200 baud, 8 data bits, no parity, and one stop bit. The optional `sensor` platform `esp_now_light` reads the relay's cumulative transmission error count on the same bus. See the [UART hub example](examples/1-hub-serial.yaml).

Fixed-channel ESP8266 light receivers without a `wifi:` configuration automatically switch to station mode at startup and apply the configured channel once the radio is ready. Address them by their station MAC and match their channel to the relay. This works with existing hubs and UART relays using the same light commands. Send directed commands to these receivers because the ESP8266 SDK requires an active soft AP or an associated station to receive broadcasts. [ESPHome ESP-NOW documentation](https://esphome.io/components/espnow/)

## Background

### Communication protocol

ESP-NOW uses the receiver's MAC address to deliver a directed frame. The two radios must be on the same Wi-Fi channel. Within the payload, `>SETLIGHT` is followed by the receiver's light number, then semicolon-delimited values whose order depends on the light type.

This command for RGB light `1` carries full red, 50% brightness, a 1,000 ms transition setting, and `None` as the effect name.

```text
>SETLIGHT11.00;0.00;0.00;0.50;1000;None
```

When using the UART relay, the hub prepends the six MAC bytes as space-separated decimal numbers and terminates the line with a newline. The relay uses the MAC as the ESP-NOW destination and forwards the `>SETLIGHT` payload.

![Communication diagram](./img/Communication_example.svg)

The [original data frame sketch](./img/Data_frame.svg) shows the earlier design with a separate direction field.

### Goal

I wanted to have some nice lights in my garden, controllable by Home Assistant so that they eventually would be able to react to movement.

#### First attempt

Firstly, I decided to use [cheap commercial solar lights](https://offers.kd2.org/en/gb/lidl/pFpK/) and replace the hardware with some NeoPixel LEDs (WS2812 Ring). These LEDs would be controlled via an ESP chip from indoors. So all the data would travel underground to all the lights. All lights would be chained together so that every led in every light could be controlled individually. Unfortunately carrying the data over such a long distance underground proved almost impossible.

#### Second attempt

As a second attempt, I decided to give each light its own ESP-01S controller. They were inexpensive and had Wi-Fi capability. I wanted to keep the four garden lights I had at the time off my home Wi-Fi, so I decided to use ESP-NOW to communicate between a hub and the lights.

#### Third attempt

ESP-NOW requires the sender and receiver to use the same radio channel. I added a second ESP8266 to transmit the ESP-NOW signal. The hub communicates with it over UART, and the ESP8266 relays the commands on the lights' channel. This lets the hub join Wi-Fi on a different channel or use [Ethernet on a supported ESP32 board](https://esphome.io/components/ethernet/).
