**English** | [العربية](CHANGELOG.ar.md)

# Changelog

Changes to the ESP32 Smart Home design and its documents, newest first.

The version number is the board revision printed on the silkscreen. It goes up when the schematic or the board changes in a way that matters to someone building it: a different circuit, part, footprint, copper or outline. Changes to documents, and cosmetic changes to the board, are listed under the revision they belong to without raising it.

Each entry that touches the board says whether the manufacturing files in `esp32-smart-home-manufacturing` were regenerated, so it is clear which Gerbers match which board file.

## Unreleased

Nothing yet.

## V1.0

### 2026-12-09

First published version of the design.

#### Hardware

- Schematic on six sheets: top sheet, power, microcontroller, USB and UART, relays, inputs and sensors.
- Two-layer board, 100 mm × 90 mm, 138 footprints, all assembled parts on the top side.
- ESP32-WROOM-32E, CP2102N USB-to-UART bridge on USB-C with automatic boot and reset, four relay channels driven through a 74HCT125 buffer and a ULN2003A, four switch inputs, and connectors for a DHT22, a PIR sensor, a light sensor and an I2C OLED display.
- Custom design rules in `esp32-smart-home.kicad_dru` keep relay contact copper at least 8 mm from low-voltage copper and 3 mm from the other relay channels.
- Project footprints in `esp32-smart-home-parts.pretty` for the relay, the screw terminals and the USB-C connector. The USB-C footprint has its ground pads shortened by 0.06 mm to clear the locating holes.
- Designer name added to the front silkscreen (commit `b017832`). No copper, part or outline changed, so the revision stays V1.0.
- Q2 and Q3, the transistors of the automatic boot and reset circuit, changed from onsemi MMBT3904LT1G to JSCJ MMBT3904 (LCSC C20526), which LCSC stocks. It is an equivalent part with the same footprint and pinout, compared datasheet against datasheet in section 8.12 of the design report, so the revision stays V1.0 and a board built with either part is the same board.
- TP3, the ground test loop, marked do not populate in the schematic and on the board. No part was chosen for it; its hole, its connection to GND and its label stay. No copper or outline changed, so the revision stays V1.0.
- LCSC numbers added for D1 (C83333) and for D2 and D3 (C47460), in the schematic and on the board. The parts are the ones chosen from the start, Littelfuse SMBJ5.0A and Vishay SS14-E3/61T, which LCSC lists and stocks; the earlier check had not found the listings. Only the LCSC fields were added, so the revision stays V1.0 (section 8.14 of the design report).

#### Manufacturing files

- Gerbers, drill file, placement file and assembly BOM generated from the board. The Gerbers and their zip were regenerated after the silkscreen change; the placement file and BOM were not affected by it. The files in the repository match the current board file. After the change to Q2 and Q3 the assembly BOM was updated; the Gerbers, drill file and placement file were regenerated, compared and found unchanged. After TP3 was marked do not populate it was removed from the placement file, which now holds 120 parts; the Gerbers and drill file were again unchanged. After the LCSC numbers for D1, D2 and D3 were added the assembly BOM was updated with them; the Gerbers and drill file were regenerated, compared and found unchanged.

#### Checks

- Electrical rules check: 0 errors, 0 warnings.
- Design rules check with the custom isolation rules: 0 errors, 0 warnings, 0 unconnected items, schematic and board in agreement.
- The open points that remain are listed under "Before ordering boards" in `README.md`.
- Both checks now also run automatically on GitHub for every pull request and every push to the main branch (workflow `.github/workflows/kicad-checks.yml`, KiCad 10.0.8).

#### Documents

- Design report, supplier check, bill of materials and schematic PDF in `docs`. The two BOM files there have a DNP column, and the PDF was regenerated to show TP3 crossed out.
- Ray-traced 3D render of the board.
- `README.md` and its Arabic version `README.ar.md`. The ordering checklist names each part that has no LCSC number (nine, after the change to Q2 and Q3 and after LCSC numbers were found for D1, D2 and D3), with its maker and part number, and notes that TP3 is not populated.
- `CONTRIBUTING.md` and its Arabic version `CONTRIBUTING.ar.md`. Both ask for a changelog entry with each pull request, except small spelling fixes.
- Pull request template in `.github/pull_request_template.md`, with a checklist that follows the steps of the contributing guide.
- Issue templates for bug reports and feature requests in `.github/ISSUE_TEMPLATE`, with links on the new issue page to the contributing guides, the discussions page, the known open points and the design report.
- Code owners file `.github/CODEOWNERS`, and a protection rule on the main branch: a pull request needs the designer's approving review and a passing "ERC and DRC" check before it can be merged.
- GitHub Discussions turned on for questions and for showing built boards, and linked from both READMEs. The "Show and tell" category has a form for reporting a built board, and the "Q&A" category has one for questions and for troubleshooting a board, both in `.github/DISCUSSION_TEMPLATE`. The contributing guides point to both forms.
- Security and safety policy in `SECURITY.md`: how to report a safety hazard or a security weakness in private.
- Project log for the day in `docs/project-log/2026-12-09.md`.
- MIT licence.
- This changelog and its Arabic version `CHANGELOG.ar.md`.
