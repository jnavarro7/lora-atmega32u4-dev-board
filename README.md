# LoRa Dev Board

LoRa development board based on Microchip's RN2903 LoRaWAN module and Atmel MCU ATmega32U4.

![Board](/pictures/board.jpg)

## Overview

Designed in 2016, this open-sourced project was made available in 2022 when I found the original board and completed development. Designed using **DipTrace** for schematic capture and PCB layout.

### Sensors Integrated

The board integrates sensors for environmental monitoring:
- **Bosch BME280**: Temperature, humidity, pressure, altitude
- **Vishay VEML7700**: Ambient light detection (2.5-3.6V, 16-bit I²C)

### Power Management

Single-cell LiPo battery charger circuit using Microchip MCP73831SOT23-5

## Documentation

Documentation and schematics in progress - check the main branch for updates.

## EDA Tools

- **DipTrace** — Designed and exported in DipTrace open-source EDA suite

## License

Released under the Creative Commons Attribution 4.0 License: https://creativecommons.org/licenses/by/4.0/
