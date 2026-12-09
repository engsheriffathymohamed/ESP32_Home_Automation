**English** | [العربية](README.ar.md)

# ESP32 Smart Home V1.0

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**An open-source ESP32 relay controller for home automation: four relays, four wall-switch inputs, and connectors for temperature, motion and light sensors and an OLED display. For use with ESPHome, Home Assistant, MQTT or Arduino firmware.**

The board is built around the ESP32-WROOM-32E. This repository holds the complete KiCad 10 project: schematic, two-layer PCB, bill of materials, design report and manufacturing files.

Designed by Sherif Fathy.

![3D render of the board](docs/pcb-3d-render.png)

> **Status: designed and checked in KiCad, not yet built or tested.**
> The relay contacts are laid out for mains voltage, but **no electrical safety compliance is claimed**. Nothing here has been reviewed or tested against a product safety standard. Do the first tests with low-voltage loads only, and have any mains use reviewed by a qualified person.

## What it does

- Four independent relay outputs, each with COM, NO and NC on a screw terminal.
- Four inputs for wall switches (dry contacts, active low, filtered and ESD protected).
- Connectors for a DHT22 temperature and humidity sensor, an HC-SR501 PIR motion sensor, a light sensor (LDR, on board or external) and an SSD1306 I2C OLED display.
- Wi-Fi and Bluetooth through the ESP32 module.
- USB-C for programming and debugging, with automatic boot and reset (CP2102N), plus BOOT and RESET buttons.
- Power, Wi-Fi and per-relay status LEDs, and 14 labelled test points.

No firmware is included. The pin map below is all a firmware needs; it suits ESPHome, Home Assistant, MQTT firmware, the Arduino IDE, PlatformIO and ESP-IDF.

## Pin map

| ESP32 pin | Function |
|---|---|
| GPIO16, 17, 18, 19 | Relay 1, 2, 3, 4 (high = on) |
| GPIO25, 26, 32, 33 | Switch input 1, 2, 3, 4 (low = pressed) |
| GPIO21, GPIO22 | I2C SDA, SCL (OLED) |
| GPIO23 | DHT22 data |
| GPIO27 | PIR motion input |
| GPIO34 | Light sensor (ADC1) |
| GPIO13 | Wi-Fi status LED |
| GPIO1, GPIO3 | UART TX, RX to the USB bridge |
| GPIO0, EN | BOOT, RESET |

The relays stay off during power-up, reset and programming: each relay input has a 10 kΩ pull-down, and the outputs are buffered.

## Hardware summary

| Item | Value |
|---|---|
| Board | 100 × 90 mm, 2 layers, FR4 1.6 mm, 1 oz copper, four M3 mounting holes |
| Supply | External isolated 5 V DC, 2 A, on a screw terminal; resettable fuse, reverse-polarity and surge protection |
| Current drawn | About 0.52 A typical, 0.76 A peak with all relays on (calculated) |
| Logic supply | 3.3 V from an AP7361C-33E regulator (1 A) |
| USB | Powers the logic and programming only; the relay coils are never powered from USB |
| Relays | TE Schrack RT114005, 5 V coil, one changeover contact rated 12 A |
| Contact current | About 8 A continuous per channel, limited by the board copper (calculated) |
| Relay drive | ESP32 → 74AHCT125 buffer → AO3400A MOSFET with flyback diode |
| Isolation | At least 8 mm between relay contact copper and all low-voltage copper; 3 mm between channels (design target) |
| Parts | 138 footprints, 121 parts to buy on 53 BOM lines |

Four parts differ from the original brief, each for a stated reason: MOSFET drivers instead of a ULN2003A, a 74AHCT125 instead of a 74HCT125, the RT114005 relay instead of the SRD-05VDC-SL-C, and the AP7361C-33E instead of the AP2112K-3.3. The reasons and the calculations are in the design report.

## Connectors

| Reference | Purpose |
|---|---|
| J1 | 5 V DC input |
| J2 | USB-C (programming) |
| J3 to J6 | Relay 1 to 4 outputs: COM, NO, NC |
| J7 to J10 | Switch inputs 1 to 4 |
| J11 | DHT22 (3V3, data, GND) |
| J12 | PIR HC-SR501 (5 V, signal, GND) |
| J13 | External light sensor |
| J14 | OLED display, I2C (GND, 3V3, SCL, SDA) |

## What is in this repository

| Path | Contents |
|---|---|
| `esp32-smart-home.kicad_pro` | KiCad 10 project; open this file |
| `esp32-smart-home.kicad_sch` and five more `.kicad_sch` files | Schematic: top sheet plus power, microcontroller, USB and UART, relays, inputs and sensors |
| `esp32-smart-home.kicad_pcb` | Board layout |
| `esp32-smart-home.kicad_dru` | Custom design rules for the relay isolation distances |
| `esp32-smart-home-parts.pretty/` | Project footprints: relay, screw terminals, USB-C connector |
| `docs/design-verification.md` | Design report: calculations, checks, and what was not verified |
| `docs/supplier-check.md` | Supplier part numbers and stock as read on 2026-12-09 |
| `docs/esp32-smart-home-bom.csv` | Bill of materials |
| `docs/esp32-smart-home-schematic.pdf` | Schematic as a PDF |
| `esp32-smart-home-manufacturing/` | Gerbers and drill file (also zipped), placement file, assembly BOM |
| [`CHANGELOG.md`](CHANGELOG.md) | History of changes to the design and the documents |

## Checks done

- KiCad electrical rules check: 0 errors, 0 warnings.
- KiCad design rules check with the custom isolation rules: 0 errors, 0 warnings, 0 unconnected, schematic and board in agreement.
- Calculations for supply current, regulator heating, relay coil voltage, LED currents and input filters, and a simulation of the automatic boot and reset circuit. See the design report.
- The relay footprint was compared with the manufacturer's land pattern drawing, and the USB-C connector with GCT's drawing.

## Before ordering boards

These points are open and are described in the design report:

- The placement file has not been checked in an assembler's preview. For JLCPCB, the ESP32 module and the USB-C connector are expected to need a rotation or position correction.
- Fourteen parts have no LCSC number, so an assembler that buys from LCSC will not fit them with the files as they are. Each one has a manufacturer part number in the BOM:
  - Relays K1 to K4: `RT114005` from TE/Schrack. Not sold by LCSC.
  - Switch terminals J7 to J10: `1984617` from Phoenix Contact. Not sold by LCSC.
  - Fuse F1: `MF-MSMF110/16-2` from Bourns. Not sold by LCSC, which has only the 6 V version.
  - Diode D1: `SMBJ5.0A` from Littelfuse. No LCSC listing found.
  - Diodes D2 and D3: `SS14-E3/61T` from Vishay. No LCSC listing found.
  - Transistors Q2 and Q3: `MMBT3904LT1G` from onsemi. No LCSC listing found. LCSC `C20526` is another maker's MMBT3904 and has not been checked for this design.
  - DigiKey and Mouser were reported to stock the relays, the terminals and the fuse on 2026-12-09.
- The ground test point TP3 has no part chosen and is not in the assembly BOM, so it will be left unfitted. Keystone `5001` was reported to fit its 1.0 mm hole.
- Only the drill sizes and the USB-C connector were compared with JLCPCB's published limits. Track width, clearance, hole spacing and edge clearance were not.
- The regulator pinout and the CP2102N exposed pad were taken from reported datasheet values and should be confirmed against the datasheets.
- The USB-C connector stands 0.5 mm proud of the board edge; its maker draws it flush.
- Stock figures change daily.

## Contributing

Suggestions and corrections are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for how to report a problem or send a change.

For a question, an idea you want to talk over first, or to show a board you built, use [Discussions](https://github.com/engsheriffathymohamed/ESP32_Home_Automation/discussions).

## Licence

The design is released under the MIT licence; see `LICENSE`.

The footprints in `esp32-smart-home-parts.pretty/` are modified copies of KiCad library footprints, which KiCad publishes under CC BY-SA 4.0 with an exception for use in designs.
