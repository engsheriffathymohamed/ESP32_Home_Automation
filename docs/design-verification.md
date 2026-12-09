# ESP32 SMART HOME V1.0 - design and verification report

Date: 2026-12-08. Status: schematic complete and checked, PCB not started.
KiCad 10 project: `esp32-smart-home.kicad_pro`, six sheets (top level + five functional sheets), 138 parts, 111 nets.

## 1. Result of the checks

| Check | Result |
|---|---|
| KiCad electrical rules check, all severities, published project | 0 errors, 0 warnings on all 6 sheets |
| Netlist review, every net pin by pin against the intended circuit | matches |
| Symbol pin numbers against footprint pad numbers, all 138 parts | no mismatch, every part has a footprint |
| Drawing check (wire across a pin end, loose ends, parts joined only by a label) | none |
| SPICE (KiCad ngspice): auto boot / reset circuit with EN RC | see section 4 |

## 2. Architecture and deviations from the brief

| Brief | Implemented | Why |
|---|---|---|
| ULN2003A relay driver | 4 x AO3400A logic-level MOSFET + 1N4148W flyback diodes | ULN2003A VCE(sat) is 0.9 V typ / 1.1 V max at 100 mA. Coil voltage would be 4.0 V nominal and 3.45 V worst case, against a must-operate voltage of 3.5 V at 23 C and about 4.35 V with a hot coil. With the MOSFET the coil sees 4.9 V nominal, 4.54 V worst case. The brief allowed this replacement. |
| 74HCT125 | 74AHCT125 (SN74AHCT125DR), same pinout and TTL thresholds, powered from the +5V relay rail | 74HCT inputs have clamp diodes to VCC: with USB only, a high GPIO would back-power the relay rail. AHCT inputs have no clamp to VCC. To go back to 74HCT125, add about 2.2 k in series with each input. |
| SRD-05VDC-SL-C | TE Schrack RT114005 (1 CO, 12 A, 5 V coil 62 ohm) | The Songle datasheet states 1500 VAC coil to contact and no creepage, clearance or impulse rating, so reinforced insulation between mains contacts and the touchable low-voltage side cannot be shown. RT1: 5 kV, 10 mm clearance and creepage, reinforced (TE datasheet, as reported). It is larger: 29 x 12.7 mm. |
| AP2112K-3.3 | AP7361C-33E (1 A, SOT-223) | AP2112K is rated 600 mA and 184 K/W: junction rise 41 K typical but 111 K at 0.5 A continuous. AP7361C: 25 K typical, 66 K at 0.5 A continuous (110 K/W, before copper area). |
| Power LED | on +5VL (green InGaN, 1 k) | lit from either supply; a green InGaN LED has too little headroom on 3.3 V. |
| LDR divider | 10 k to +3V3, LDR to GND, plus 27 k across the LDR | limits the ADC node to 2.41 V, inside the calibrated 11 dB range (0.15 to 2.45 V). |

Power rails: `+5V` protected relay rail (external supply only), `+5VL` logic 5 V (external 5 V or USB VBUS through Schottky OR D2/D3), `+3V3`, `VBUS`.
USB alone powers the logic and programming; relay coils are never powered from USB.

## 3. Calculations

Assumptions: external supply 5 V +/-5 %, ESP32 average 150 mA with Wi-Fi active and 379 mA 802.11b TX peak (Espressif datasheet, as reported), all four relays on, Schottky drop 0.40 V typical / 0.50 V worst.

| Quantity | Formula | Value |
|---|---|---|
| Relay coil current | I = V / R = 5 / 62 | 80.6 mA each |
| +5V relay rail load | 4 coils + 4 LEDs + bleed | 331.5 mA |
| +3V3 load | ESP32 + CP2102N + OLED + DHT22 + LED + pull-ups | 186 mA typ, 425 mA peak |
| Input current at J1 | sum | 519 mA typ, 758 mA peak |
| Input power | P = V I | 2.6 W typ, 3.79 W peak |
| Margin on a 2 A supply | (2 - Ipeak) / 2 | 62 % |
| F1 hold current | MF-MSMF110/16: 1.10 A at 23 C, 0.87 A at 50 C, 0.80 A at 60 C | peak 0.76 A stays below hold up to 60 C; trip 2.2 A is reachable from a 2 A or larger supply only in a hard fault |
| +5V rail | Vin - I (R_F1 + R_Q1) | 4.9 V nominal, 4.55 V worst |
| +5VL rail | +5V - VF | 4.5 V nominal, 4.05 V worst |
| LDO headroom, worst | +5VL - 3.3 | 0.75 V against 0.34 V dropout at 1 A |
| LDO loss | P = (Vin - Vout) I | 0.22 W typ, 0.51 W at peak, 0.6 W at 0.5 A continuous |
| Relay MOSFET loss | I^2 R_DS(on) | 0.21 mW |
| Reverse-polarity FET loss | I^2 R_DS(on) at peak | 34.5 mW |
| LED currents | I = (V - VF) / R | relay 1.97 mA (1.5 k), power 1.6-2.1 mA (1 k, KT-0603G with VF 2.6-3.1 V on about 4.7 V), Wi-Fi 2.77 mA (470 R) |
| Relay input if a GPIO pull-up (45 k) were enabled | 3.3 x 10 / 55 | 0.6 V, below VIL 0.8 V: relay stays off |
| EN delay | t = -RC ln(0.25) | 13.9 ms |
| Switch input filter | tau = RC | 1.1 ms release, 0.1 ms press |
| LDR node | 3.3 Rp / (10 k + Rp), Rp = LDR parallel 27 k | dark 2.391 V, 10 lux 1.392 to 1.764 V, bright 0.29 V, no sensor 2.408 V |
| PIR high level at GPIO27 | 3.3 x 100 / 101 | 3.27 V (VIH min 2.475 V) |
| CP2102N VBUS pin | VBUS x 47.5 / 69.6 | 3.41 V at 5.0 V, 3.58 V at 5.25 V (limit 5.8 V) |
| I2C | sink = 3.3 / R, rise = 0.8473 R C at 100 pF | 0.7 mA and 398 ns with board pull-ups, 1.4 mA and 199 ns with 4.7 k also on the module |

## 4. Simulation: automatic boot and reset

Circuit simulated: R4 10 k, C8 1 uF on EN, R5 10 k on GPIO0, Q2 and Q3 with R14, R15 10 k, DTR and RTS driven through the esptool sequence. Transistors use a generic small-signal NPN model, not the maker's model; the logic states do not depend on it.

| | EN | GPIO0 |
|---|---|---|
| DTR = 1, RTS = 1 (idle) | 3.30 V | 3.30 V |
| DTR = 0, RTS = 0 | 3.30 V | 3.30 V |
| DTR = 1, RTS = 0 (reset) | 0.04 V, reached in 0.08 ms | 3.30 V |
| DTR = 0, RTS = 1 (download) | rises: 0.25 VDD after 2.8 ms, 0.75 VDD after 13.7 ms | 0.04 V for the whole 50 ms window |

GPIO0 is low while EN crosses its threshold, so the ESP32 enters serial download. Formula check for EN: 13.9 ms.

## 5. GPIO assignment check (ESP32-WROOM-32E)

All assignments of the brief are valid on this module. GPIO16 and GPIO17 are free on the WROOM-32E (no PSRAM). GPIO34 is input only, on ADC1 (works with Wi-Fi). GPIO16 to 19 are high-impedance inputs with no pull at reset and during download, so the 10 k pull-downs keep all relays off. Strapping pins: GPIO0 pull-up and button, GPIO2 and GPIO12 pulled down, GPIO5 and GPIO15 left open. Module pins 17 to 22 are not connected.

## 6. What was checked against what, and what was not

Datasheet values in this report and in the part fields come from web searches of the manufacturers' datasheets (Espressif, Silicon Labs, TE, TI, Diodes Inc., AOS, Bourns, Littelfuse, Vishay, Phoenix Contact). They are values those pages were reported to state; the PDFs themselves were not read here.

- Pin numbers: checked symbol against footprint for every part, and against the reported datasheet pin tables for ESP32-WROOM-32E, CP2102N QFN-28, USBLC6-2SC6, SRV05-4, AO3400A, AO3401A, MMBT3904, AP7361C SOT-223 (1 IN, 2 and tab GND, 3 OUT), USB4105-GF-A, 74xx125.
- Footprints are KiCad library footprints, except the relay, the screw terminals and the USB-C connector, which are in the project library (sections 8.10 and 8.11). Package dimensions were compared with known package data (pitch, row spacing). The relay footprint was checked against TE's land pattern drawing (section 8.8: 7.5 and 20.3 mm in the datasheet, 7.62 and 20.32 mm in the footprint, inside the stated tolerance). The Phoenix terminal part numbers 1715721, 1715734 and 1984617 were checked against the Phoenix Contact product pages as reported by web search: designation, positions, pitch and drill diameter agree with the footprints. Still to confirm before ordering: USB4105-GF-A land pattern, AP7361C-33E pinout, CP2102N QFN-28 exposed pad.
- Supplier numbers: all 41 LCSC numbers in the bill of materials were read directly from LCSC's product data on 2026-12-09 and name the part in the bill of materials, with two notes: J2's number is the USB4105-GF-A-060 variant (0.60 mm shell stakes) and R44's is another maker's GL5528. Four parts that were short of stock (C1, D4, D5, U6 / U7) were then replaced by in-stock alternates, whose numbers were read from LCSC the same way; for U6 / U7 the pin table of the ProTek SRV05-4-P-T7 datasheet was read and matches the board (1, 3, 4, 6 I/O; 2 GND; 5 REF). Stock on that day, the parts replaced and the lines without a number are in `supplier-check.md`. Stock changes daily: check again when ordering. TP3 (ground test loop, 2.5 mm loop, 1.0 mm hole) has no manufacturer part number yet: it is the only part in the bill of materials chosen by footprint only. It is now marked do not populate (section 8.13). The numbers of D1, D2 and D3 were the last two to be added (section 8.14); the nine parts still without a number, F1, J7 to J10 and K1 to K4, are parts LCSC does not sell.
- Not verified here: relay contact behaviour under real loads, EMC, thermal behaviour of the assembled board. These need measurement.

## 7. Carried into the PCB stage

- Isolation target for the relay contact nets against every low-voltage net: at least 8 mm creepage and clearance (reinforced insulation at 250 V needs 5.0 mm creepage and 3.0 mm clearance at pollution degree 2, 8.0 mm creepage at pollution degree 3; IEC 60664-1 values as reported). Between different relay channels: at least 3 mm. No pours, vias, test points or low-voltage tracks in that zone.
- Contact current rating is set by copper: calculated in section 8.5 (8 A continuous per channel on 1 oz). The terminals are rated 17.5 A, the relay 12 A.
- ESP32 antenna at the board edge with the keep-out of the Espressif guidelines.
- Board size: 100 x 80 mm is tight with four 29 mm relays; expect about 100 x 90 mm. (Done: the board is 100 x 90 mm, section 8.)
- Net class `POWER_5V` included GND through its pattern; GND is a pour, so the pattern was removed (section 8.3).


## 8. PCB layout (rev 1.0)

Board file: `esp32-smart-home.kicad_pcb`. Two layers, FR4 1.6 mm, 1 oz copper, 100 x 90 mm, 2 mm corner radius, four M3 holes (3.2 mm) 4 mm from the corners. The board is 10 mm taller than the 100 x 80 mm starting size: four 29 mm relays, their terminals and an 8 mm isolation gap do not fit in 80 mm together with the low-voltage circuit.

### 8.1 Result of KiCad's own checks

| Check (KiCad 10.0.8, zones filled, all severities) | Result |
|---|---|
| Schematic electrical rules check | 0 findings |
| Board: unconnected items | 0 |
| Board: errors | 0 |
| Board: warnings | 0 |
| Schematic parity (`--schematic-parity`) | 0 notes |

Earlier in the project the board carried 25 warnings and 155 parity notes. They were cleared without hiding or excluding anything; section 8.10 says how.

### 8.2 Zones and placement

- Relay contact zone (top 32 mm): terminals J3-J6 on the top edge, relays K1-K4 below them. Contact copper lies between y = 3.8 mm and y = 24.1 mm from the top edge. Nothing else is in that zone: no pour, no via, no test point, no low-voltage track.
- Isolation gap: from y = 24.1 mm to y = 32.4 mm (8.3 mm) there is no copper on either layer; a dashed silkscreen line marks it at y = 28.25 mm. The ground pours start at y = 32.4 mm.
- Relay driver strip (y = 36-50 mm): flyback diodes, MOSFETs, gate resistors, relay LEDs, then the 74AHCT125.
- Low-voltage control: ESP32 on the left edge with the antenna overhanging the board by 6.2 mm (no copper or parts under or beside it), BOOT / RESET beside it, power entry (J1, fuse, reverse-polarity MOSFET, TVS, 470 uF) and USB-C on the right edge, regulator and CP2102N beside them, the test point row across the middle, switch terminals and sensor connectors on the bottom edge.
- Relay terminal pin order was changed in the schematic to suit the layout: pin 1 = NC, pin 2 = NO, pin 3 = COM (left to right on the board: COM, NO, NC). U4 (USBLC6-2SC6) channels were swapped (D+ on I/O1, D- on I/O2) so the pair does not cross.

### 8.3 Net classes and custom rules

| Net class | Track | Clearance | Via (pad / drill) | Used for |
|---|---|---|---|---|
| LOGIC_SIGNALS / Default | 0.25 mm | 0.2 mm | 0.6 / 0.3 mm | GPIO, UART, I2C, sensors |
| POWER_3V3 | 0.5 mm | 0.2 mm | 0.8 / 0.4 mm | +3V3 |
| POWER_5V | 1.0 mm | 0.2 mm | 0.9 / 0.5 mm | input chain, +5V, +5VL, VBUS |
| RELAY_COIL | 0.5 mm | 0.2 mm | 0.8 / 0.4 mm | coil low side |
| USB_DIFFERENTIAL | 0.3 mm, gap 0.2 mm | 0.2 mm | 0.6 / 0.3 mm | D+ / D- |
| RELAY_CONTACTS | 2.5 mm laid (class 3.0 mm) | 2.4 mm | 1.6 / 0.8 mm | COM / NO / NC |

Custom rules in `esp32-smart-home.kicad_dru`: relay contact nets to every other net at least 8.0 mm; contacts of one channel to another channel at least 3.0 mm. The earlier 0.15 mm hole-clearance exception for the USB-C connector's own locating holes was removed on 2026-12-09 (section 8.11): the standard 0.25 mm now holds there too. Board minimum drill is 0.2 mm because the ESP32 footprint has 0.2 mm thermal vias in its ground pad; a manufacturer limited to 0.3 mm needs those changed. GND was taken out of the POWER_5V pattern because ground is a pour.

### 8.4 Routing

- Ground: pours on both layers over the low-voltage area (zone clearance 0.25 mm, thermal reliefs), one connected piece of copper after KiCad's fill, 176 stitching vias on a 4 mm grid plus a via at each surface-mount ground pad. Both layers carry signals, so the pours are fill between tracks, not an unbroken plane: there are 376 places where a track passes over a gap that another track cuts in the pour. The board is slow (UART, I2C, full-speed USB over 9-12 mm), so this is acceptable; it is not a controlled-return design.
- Relay contacts: laid by hand, 2.5 mm wide on both layers in parallel, no vias.
- +5V trunk 1.0 mm, +3V3 trunk 0.5 mm, input chain 0.8-1.0 mm, USB pair and connector fan-out: laid by hand. Everything else by a grid search written for this board, followed by a pass that re-laid the nets with the most vias (EN, I2C_SDA, I2C_SCL, RELAY_4).
- 322 vias in total, of which about 96 are on signals. EN still has 10 vias and 145 mm of track for a 76 mm tree; I2C_SDA has 5. They work, but are the first candidates if the board is tidied by hand.
- Tracks were not all reviewed one by one.

### 8.5 Physics checks (estimates, IPC-2221 outer-layer formula, 1 oz copper)

| Path | Current assumed | Narrowest track | Resistance | Drop |
|---|---|---|---|---|
| J1 to fuse to Q1 (input) | 2.0 A | 0.8 mm (needs 0.78 mm for 10 K) | 4.6 mOhm | 9 mV |
| +5V to the farthest relay coil (K1) | 80 mA per coil | 0.8 mm | 53 mOhm | 4 mV |
| +5VL (diode OR) to LDO input | 0.7 A | 0.8 mm | 4.2 mOhm | 3 mV |
| +3V3 from LDO to the ESP32 supply pin | 0.5 A peak | 0.4 mm (needs 0.15 mm) | 96 mOhm | 48 mV |
| VBUS from USB-C | 0.5 A | 0.4 mm | 28 mOhm | 14 mV |

- +3V3 runs 81 mm from the regulator on the right to the module on the left. 48 mV at the Wi-Fi transmit peak leaves 3.25 V at the module (minimum 3.0 V), with 10 uF + 100 nF + bulk at the module pin.
- Relay contacts: one 2.5 mm, 35 um track carries about 4.7 A for a 10 K rise and 6.3 A for 20 K. Two in parallel on opposite faces heat each other, so the board is rated here at 8 A continuous per channel (resistive), below the relay's 12 A and the terminal's 17.5 A. For 10 A or more order 2 oz copper. Motor, LED-driver and other inrush loads need their own derating and external protection.
- Decoupling, copper length from the nearest 100 nF to the supply pin: ESP32 2.2 mm, CP2102N 1.8 mm, 74AHCT125 1.4 mm, regulator 1.5 mm (output) and 2.8 mm (input). The three TVS arrays (U4 on VBUS, U6 and U7 on +3V3) have no capacitor of their own; the nearest 100 nF is 23-27 mm away for U6 / U7. Their supply pin is only the clamp rail, but a 100 nF at each would be an improvement in a later revision.
- USB: full speed only (CP2102N, 12 Mbit/s). Pair length connector to TVS 8.6 / 11.6 mm including the links that join the two sides of the Type-C receptacle, TVS to CP2102N 3.4 / 3.4 mm. Impedance is not controlled on a 1.6 mm two-layer board; at this speed and length it does not need to be.
- LDR_ADC is 67 mm long and crosses pour gaps; the 100 nF filter is at the ESP32 end. Expect to average readings in firmware.
- Regulator heat: unchanged from section 3 (LDO from the +5VL rail); the SOT-223 tab is on the ground pour with vias.
- Isolation: 8 mm copper-to-copper between contact nets and everything else is enforced by rule and passes. No slots were milled: the relay itself provides 10 mm coil-to-contact creepage as reported for the RT1 series, and the board gap is 8.3 mm of bare FR4. A slot under each relay between coil and contact pins could be added if the product standard or pollution degree asks for more.
- Mounting holes H1 and H2 are in the relay contact zone margin. The nearest contact pad edge is about 6.6 mm from the hole edge and about 4.7 mm from the rim of a 7 mm washer. Use nylon screws and spacers there, or an enclosure that keeps earthed or touchable metal away.

### 8.6 Silkscreen

Front: project name, V1.0 and REV 1.0, CAUTION / HIGH VOLTAGE marking, isolation line, RELAY 1-4, COM / NO / NC at each terminal, 5V DC IN with +5V and GND, BOOT, RESET, PWR, WIFI, RLY1-4 at the LEDs, the function at every test point (5V, 3V3, EN, BOOT, TX, RX, SDA, SCL, RLY1-4, ADC, GND), connector names (SW1-4, LDR EXT, PIR, DHT22, OLED, USB-C) and a pin table for the bottom-edge connectors, because the parts directly above those connectors leave no room for a legend at each pin. Back: the legend at each pin of every connector, relay channel names, power polarity. All reference designators are on the silkscreen except the test points and mounting holes (on F.Fab).

### 8.7 Not verified

- Footprints were checked against package data, not against each maker's land pattern drawing (see section 6), except the relay (section 8.8). The USB4105 position at the board edge was compared with GCT's drawing on 2026-12-09 (section 8.11): GCT draws the connector flush with the edge, this board has it 0.5 mm proud.
- No manufacturer was named: the rules are ordinary low-cost two-layer limits (0.2 mm track and gap, 0.3 mm via drill, 0.2 mm only in the ESP32 pad). Check them against the chosen manufacturer.
- Creepage and clearance requirements depend on the end product's standard, pollution degree, overvoltage category and altitude. 8 mm is a design target; no compliance is claimed. Radiated emissions, relay contact life under real loads and temperature rise need measurement.

### 8.8 Relay footprint against the TE land pattern

Checked `Relay_THT:Relay_SPDT_Schrack-RT1-FormC_RM3.5mm` as placed (K1-K4) against the drawing "PCB layout / terminal assignment, bottom view on solder pins, 12 A, pinning 3.5 mm" and the dimension drawing in TE's datasheet "Power PCB Relay RT1", rev. 1014 (10-2014).

| Dimension | Datasheet | Footprint | Verdict |
|---|---|---|---|
| Hole diameter | 1.3 +0.1 / -0 mm | 1.35 mm drill, 3.0 mm pad (KiCad library: 1.3 mm) | inside the range; see note |
| Coil pin to coil pin (A1-A2) | 7.5 +/-0.2 mm | 7.62 mm | within tolerance |
| Coil pins to common pin (11) | 20.3 +/-0.2 mm | 20.32 mm | matches |
| Common to NC (12) and to NO (14), along the relay | 3.5 +/-0.15 mm each | 3.50 mm each | matches |
| Body | 29.0 x 12.7 mm, 15.7 mm high | outline 29.2 x 12.7 mm (KiCad library: 30.1 mm) | matches; 0.2 mm long at the coil end |
| Pin length below the body | 3.6 +/-0.2 mm | - | 2.0 mm through a 1.6 mm board |

- The datasheet states that with the recommended hole size a 2.5 mm to 2.54 mm grid may be used; the footprint is on the 2.54 mm grid (7.62 and 20.32 mm).
- Contact pins: 11 (common) alone in one row, 12 (NC, nearer the coil) and 14 (NO) in the other. The footprint has the same arrangement once the bottom view is mirrored to the top view, and the nets agree: 11 = COM, 12 = NC, 14 = NO.
- Coil pin names: the library footprint and symbol have A1 and A2 the other way round from the datasheet (the datasheet puts A2 in the row of pin 11). Corrected in this project: on K1-K4 the coil pad beside the common pin is now named A2 and the other A1, and in the schematic +5V is on pin A2 and the driver on pin A1 (relay symbols and their terminal symbols J3-J6 are drawn flipped top to bottom so that no wires cross). The copper did not change. The coil has no polarity, so this is naming only. A1 and A2 are printed on the silkscreen just outside each relay outline at the coil end: A2 below its pad, A1 2.5 mm to the left of its pad because the MOSFET's drain pad is directly below.
- Hole size: the datasheet tolerance is one-sided (1.3 to 1.4 mm). A manufacturer's finished-hole tolerance of about +/-0.08 mm on a 1.3 mm hole can give 1.22 mm. The 20 relay pads on the board (K1-K4) were therefore changed to 1.35 mm, pad still 3.0 mm (annular ring 0.825 mm). These changes are now in the project's own footprint (section 8.10), so the board matches its library.
- The KiCad library outline is 0.2 mm longer than the body at the coil end and 0.9 mm longer at the contact end. The project footprint corrects the contact end (section 8.10).
- RT114005 itself is not in the datasheet's list of common types (which says it is not complete); the code decodes as version 1 = 12 A, 3.5 mm pinning, flux proof; 1 = changeover; 4 = AgNi 90/10; 005 = 5 VDC coil, 62 Ohm, 403 mW. Confirm the orderable part number with the distributor.

### 8.9 3D models

All 138 parts were checked. 115 have a KiCad library model that loads and sits on its pads. The mounting holes H1-H4 and the 13 flat test point pads have none by design. Two library footprints point to model files that KiCad 10 does not ship; on the board they carry stand-ins from the installed library:

- K1-K4: `Relay_SPDT_Schrack-RT1-FormC_RM5mm.step` (the 5 mm pinning version of the same relay), moved 7.62 mm so the body (29 x 12.7 x 15.7 mm) and the coil and common pins sit where they belong. The NO and NC pins of the model are about 1.5 mm from their holes, visible only from underneath.
- F1: `Fuse_1210_3225Metric.step` stretched to 4.5 x 3.2 mm. Appearance only; its height is not the real part's.

Use the maker's STEP files instead if the 3D view is used for an enclosure.

### 8.10 Project footprint library and the last warnings

The project has its own footprint library, `esp32-smart-home-parts.pretty`, listed in the project's `fp-lib-table`. It holds four footprints, and the schematic and the board both point to them:

- `Relay_SPDT_TE_RT1_FormC_RM3.5mm` (K1-K4): the KiCad RT1 footprint with the corrections of section 8.8 (1.35 mm holes, A1 / A2 as in the datasheet), the stand-in 3D body of section 8.9, and the outline at the contact end redrawn to the 29.0 mm body of the datasheet (the library drew it 0.9 mm longer).
- `TerminalBlock_Phoenix_MKDS-1,5-2-5.08...` (J1), `...MKDS-1,5-3-5.08...` (J3-J6) and `...PT-1,5-2-3.5-H...` (J7-J10): copies of the KiCad footprints without the pin 1 silkscreen arrow, which the library draws outside the body and which fell over the board edge because the terminals sit flush with it. Pin 1 is still the square pad, and the board carries a legend at every terminal.

What this cleared:

- 4 footprint-differs-from-library warnings: the board footprints of K1-K4 now are the library footprints.
- 9 silkscreen-at-the-edge warnings: the arrows are gone.
- 12 text-height warnings: with the relay outline at its real length there are 2.1 mm between each terminal and its relay, and the COM / NO / NC legends are now 1.0 mm high.
- 155 parity notes: every footprint now carries its symbol's fields (part number, manufacturer, supplier number, description, datasheet, simulation fields), hidden on the fabrication layer. The mounting holes H1-H4 and the 13 flat test point pads are marked "exclude from bill of materials" in the schematic as they already were on the board; they are not parts to buy. TP3, the ground loop, stays in the bill of materials.

Updating K1-K4 or the terminals from the project library is safe. Do not swap them back to the KiCad library footprints.

### 8.11 USB-C connector ground pads and manufacturing files (2026-12-09)

- The KiCad library footprint for the GCT USB4105 draws its four outer ground pads (A1 / B12 and A12 / B1) 0.194 mm from the connector's two 0.65 mm non-plated locating holes. JLCPCB's capabilities page (https://jlcpcb.com/capabilities/pcb-capabilities, read 2026-12-09) gives "NPTH to Track 0.2mm".
- At the user's request those four pads are 0.06 mm shorter at the end that faces the hole (0.6 x 1.09 mm instead of 0.6 x 1.15 mm, centre moved 0.03 mm away from the hole). The gap is now 0.253 mm. The far end of each pad, the other 12 pads, the shell slots and the locating holes are as the library draws them.
- The changed footprint is `USB_C_Receptacle_GCT_USB4105-xx-A_16P_TopMnt_Horizontal` in the project library `esp32-smart-home-parts`; J2 in the schematic and on the board points to it. Do not update J2 from the KiCad library footprint.
- Checked against GCT's drawing USB4105 revision B4 (https://gct.co/files/drawings/usb4105.pdf, read 2026-12-09, "Recommended PCB Layout", tolerance +/-0.05 mm). GCT draws these pads 0.60 x 1.15 mm with their inner end on the centre line of the rear shell stakes (4.18 mm from the front stakes) and the 0.65 mm locating holes at 3.68 mm: the KiCad library footprint was exactly GCT's pattern, and GCT's own pattern leaves about 0.18 mm between pad and hole.
- The shortened pads are 0.60 x 1.09 mm: 0.01 mm shorter than GCT's tolerance allows (1.10 mm minimum). The user accepted this on 2026-12-09 and the 0.06 mm shortening stays. The removed 0.06 mm lies under the connector housing. The solder tail ends 0.94 mm from the pad's original inner end (stake half-width 0.55 mm plus 0.38 mm of tail), so the pad still reaches 0.21 mm beyond the tail's tip, unchanged. At the inner end the pad now reaches about 0.16 mm beyond the visible foot of the contact instead of about 0.22 mm; that figure is scaled from a drawing marked "not to scale" and is approximate.
- The same drawing puts the board edge 2.60 mm in front of the front stakes, which makes the connector's face flush with the edge. On this board the edge is 2.10 mm in front of them: the connector stands 0.5 mm proud of the board. This was already listed in section 8.7 as to be confirmed; it is a deviation from GCT's recommended layout, left as it is.
- Other JLCPCB figures read from the same page and compared: drill 0.15 to 6.3 mm on two layers (board: 0.2 mm smallest, 12 holes in the ESP32 ground pad, 0.6 mm pads); minimum non-plated hole 0.50 mm (board: 0.65 mm); minimum plated slot 0.5 mm wide and at least twice as long (board: 0.6 x 1.4 and 0.6 x 1.7 mm). Track width, clearance, hole spacing and edge clearance were not compared.
- After the change: zones refilled by KiCad, electrical rules check 0, design rules check 0 errors, 0 warnings, 0 unconnected, parity 0, with the exception rule removed from `esp32-smart-home.kicad_dru`.
- Manufacturing files are in `esp32-smart-home-manufacturing`: gerbers and drill (zipped), `positions.csv` in JLCPCB's column form, `bom.csv`. The placement file is not checked against the assembler's parts.
- Prediction for JLCPCB's placement preview, from JLCPCB's own library footprints (EasyEDA data for C701341 and C3025063, read 2026-12-09) set against the board's footprints. Not seen in the preview itself, and no correction is applied to `positions.csv`:
  - U2: JLCPCB's footprint is drawn a quarter turn counter-clockwise from KiCad's and is centred on its pads, 3.68 mm from KiCad's footprint origin. With the file as it is, the module is expected to appear a quarter turn counter-clockwise from its pads and 3.7 mm towards the left board edge. Rotation 0 and Mid X 110.24 would match.
  - J2: same orientation as KiCad's footprint; JLCPCB's centre is 1.32 mm behind KiCad's origin. With the file as it is, the connector is expected to appear 1.3 mm too far towards the right board edge. Mid X 195.51 would match.

### 8.12 Q2 and Q3 changed to JSCJ MMBT3904 (2026-12-09)

- At the user's request Q2 and Q3 are now JSCJ MMBT3904, LCSC C20526, in place of onsemi MMBT3904LT1G, for which no LCSC listing was found. Only fields changed (Manufacturer, MPN, LCSC, LCSC_Status, Datasheet) in the schematic and on the board. Footprint `Package_TO_SOT_SMD:SOT-23`, nets, copper and the gerbers are unchanged; the gerbers were regenerated from the changed board and compared, and none differs.
- Read, not reported: JSCJ's datasheet Rev. 2.1 as linked by LCSC's listing for C20526, and onsemi's MMBT3904LT1/D Rev. 15 from onsemi.com, both on 2026-12-09.
- The same in both datasheets: pin 1 base, pin 2 emitter, pin 3 collector, with pins 1 and 2 on the two-lead side; VCEO 40 V, VCBO 60 V, VEBO 6 V, IC 200 mA; hFE 100 to 300 at 10 mA, 60 minimum at 50 mA, 30 minimum at 100 mA; VCE(sat) 0.3 V maximum at 50 mA with 5 mA base current; ICEX 50 nA maximum; switching times; marking 1AM.
- Different: onsemi also guarantees hFE of 40 at 0.1 mA and 70 at 1 mA, and VCE(sat) of 0.2 V at 10 mA. JSCJ gives no guaranteed figure below 10 mA; its typical curves show hFE about 220 from 0.1 to 10 mA and VCE(sat) about 70 mV at 1 mA with a tenth of that as base current. Power rating is 200 mW against 225 mW.
- What this circuit asks of the part: base current (3.3 V - 0.65 V) / 10 kOhm = 0.27 mA through R14 or R15; steady collector current 3.3 V / 10 kOhm = 0.33 mA through R4 or R5, so a gain of 1.25 is enough. Discharging C8 (1 uF on EN) is limited to hFE x base current, at most 300 x 0.27 mA = 80 mA, the same for both parts. The highest collector-emitter voltage and the highest reverse emitter-base voltage are both 3.3 V. Dissipation is far below 1 mW.
- Footprint against JSCJ's package drawing: lead tips 1.125 to 1.275 mm from the centre line, pads reach 1.675 mm, so 0.40 to 0.55 mm of pad lies beyond the tips; lead width 0.3 to 0.5 mm on 0.6 mm pads; lead pitch 0.95 mm as the pads.
- Limit of this check: at the 0.3 mA this circuit runs at, JSCJ's suitability rests on its typical curves and on the large margin, not on a guaranteed minimum. The simulation in section 4 used a generic transistor model and was not repeated. No board has been built.
- After the change: electrical rules check 0, design rules check 0 errors, 0 warnings, 0 unconnected, parity 0.

### 8.13 TP3 marked do not populate (2026-12-09)

- At the user's request TP3, the ground test loop, carries KiCad's "do not populate" flag in the schematic and on the board. No part was ever chosen for it. Its footprint, its 1.0 mm hole, its connection to GND and its silkscreen label stay, so a loop can still be soldered in by hand.
- `positions.csv` no longer lists TP3 and holds 120 parts. The assembly `bom.csv` never listed it. The two bills of materials in `docs` keep its line and have a new DNP column that marks it. The schematic PDF was regenerated and draws TP3 crossed out; its text is otherwise unchanged.
- The gerbers and the drill file were regenerated from the changed board and compared: none differs. The board revision stays V1.0.
- After the change: electrical rules check 0, design rules check 0 errors, 0 warnings, 0 unconnected, parity 0. KiCad's own placement and bill of materials exports, told to skip unpopulated parts, give 120 parts without TP3.

### 8.14 LCSC numbers for D1, D2 and D3 (2026-12-09)

- At the user's request D1 carries LCSC C83333 and D2 and D3 carry LCSC C47460, with `LCSC_Status` "verified on LCSC listing 2026-12-09", in the schematic and on the board, and the same in the three bills of materials. No part changed: C83333 is Littelfuse SMBJ5.0A and C47460 is Vishay SS14-E3/61T, the parts chosen from the start. The earlier check found no listing only because LCSC's search could not be queried; the numbers were found through JLCPCB's parts search and then read from LCSC's own product data.
- Read, not reported: the two datasheets LCSC links for these listings, on 2026-12-09.
- D1, Littelfuse SMBJ series (revised 07/04/25), line SMBJ5.0A: unidirectional, 600 W at 10/1000 us, stand-off 5.0 V, breakdown 6.40 to 7.00 V at 10 mA, clamp 9.2 V at 65.3 A, as in the bill of materials; leakage 800 uA maximum at the stand-off voltage.
- D2 and D3, Vishay document 88746 (04-Aug-15), column SS14: 40 V, 1.0 A, 0.50 V maximum at 1.0 A, 0.2 mA maximum at 40 V and 25 C (6.0 mA at 100 C), surge 40 A, case DO-214AC (SMA). SS14-E3/61T is the ordering code for the 7 inch reel. The 0.50 V worst-case drop assumed in section 3 is this datasheet's maximum.
- Only the fields LCSC and LCSC_Status were added. Footprints `Diode_SMD:D_SMB` and `Diode_SMD:D_SMA`, nets and copper are unchanged; the gerbers and the drill file were regenerated from the changed board and compared, and none differs. `positions.csv` is unchanged and the schematic PDF shows no difference, since the new fields are hidden. The board revision stays V1.0.
- Limit of this check: stock was read once (40,370 and 44,514) and changes daily. The footprints were not compared again with these two datasheets' package drawings.
- After the change: electrical rules check 0, design rules check 0 errors, 0 warnings, 0 unconnected, parity 0.

No mains safety compliance is claimed. First tests with low-voltage loads only.
