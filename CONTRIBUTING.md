**English** | [العربية](CONTRIBUTING.ar.md)

# Contributing to ESP32 Smart Home

Suggestions, corrections and improvements are welcome. This is a hardware design, so a change to the schematic or the board can affect safety and manufacturing. The steps below keep changes easy to review.

## Ways to help

- **Report a problem.** A wrong pin, a part that does not fit its footprint, a mistake in the documents, or a result from a board you built.
- **Suggest an improvement.** A feature, a better part, a clearer label or a layout change.
- **Fix something yourself** and send it as a pull request.
- **Ask a question, or get help with a board.** Start a discussion in [Q&A](https://github.com/engsheriffathymohamed/ESP32_Home_Automation/discussions/new?category=q-a). Its form covers a plain question, and also a board that is not behaving as expected when you are not sure whether the cause is the design or your build. To show a board you built, use [Show and tell](https://github.com/engsheriffathymohamed/ESP32_Home_Automation/discussions/new?category=show-and-tell).

## Reporting a problem or suggesting a change

Not sure yet that the problem is in the design? Ask in [Q&A](https://github.com/engsheriffathymohamed/ESP32_Home_Automation/discussions/new?category=q-a) first; a mistake that is confirmed there then gets an issue.

Open an issue on the repository's **Issues** tab. Check first that the same point is not already open. In the issue, please give:

- What you found or what you propose, in one or two sentences.
- Where it is: the sheet name, the part reference (for example `U2` or `J7`) or the file.
- Why it matters: what goes wrong, or what gets better.
- Evidence where you have it: a datasheet link and page, a measurement, a photo or a screenshot.

For a change to parts or footprints, a link to the manufacturer's datasheet is the most useful thing you can add.

## Sending a pull request

1. Fork the repository and create a branch for your change.
2. Open the project in **KiCad 10**. A file saved by a newer KiCad cannot be opened by an older one, so please do not save with a later version.
3. Make **one change per pull request**. KiCad files cannot be merged line by line the way program code can, so small, separate changes are much easier to review and combine.
4. When you change the schematic, update the board from it (Tools → Update PCB from Schematic), so the two stay in agreement.
5. Run both checks and fix what they report:
   - Schematic editor: Inspect → Electrical Rules Checker.
   - PCB editor: Inspect → Design Rules Checker, with "Test for parity between PCB and schematic" ticked.

   The project currently passes both with 0 errors and 0 warnings. Please keep it that way, or explain in the pull request why a finding should be accepted. GitHub runs the same two checks automatically on every pull request, under the name "ERC and DRC", and a pull request cannot be merged until they pass.
6. Add a line to `CHANGELOG.md` under **Unreleased** saying in one sentence what changed. For a change to the board, say whether you regenerated the manufacturing files. Add the same line in Arabic to `CHANGELOG.ar.md` under the matching heading, or note in the pull request that the Arabic entry still needs adding. A pull request that only corrects small spelling or typing mistakes in the documents, without changing their meaning, does not need an entry.
7. Describe the change in the pull request: what you changed, why, and what you checked. Add a before and after screenshot for anything visible on the schematic or the board.

### Rules for this board

- **Keep the isolation distances.** Relay contact copper stays at least 8 mm from all low-voltage copper and 3 mm from the other relay channels. These are enforced by the custom rules in `esp32-smart-home.kicad_dru`; do not relax or remove them.
- **Do not replace the project footprints** in `esp32-smart-home-parts.pretty` with the KiCad library versions. They differ on purpose; the design report explains each one.
- **Give every part a real part number.** A new or changed part needs its `Manufacturer` and `MPN` fields, and the `LCSC` field when the part has an LCSC number.
- **Say where a value comes from.** For a pinout, rating or dimension, name the datasheet. State plainly what you could not verify.
- **Do not claim safety compliance.** The board has not been reviewed or tested against a product safety standard, and the documents must keep saying so.

### Files not to commit

The `.gitignore` already leaves these out. Please do not add them back:

- KiCad's per-user and temporary files: `*.kicad_prl`, lock files, backup folders.
- Netlists (`*.net`): they are generated from the schematic and record your computer's folder path.

You do not need to regenerate the files in `esp32-smart-home-manufacturing` or the images in `docs`. They are produced from the board after a change is accepted. If you do regenerate them, say so in the pull request.

## Documentation and translations

Corrections to `README.md`, `README.ar.md`, `CONTRIBUTING.md`, `CONTRIBUTING.ar.md`, `CHANGELOG.md`, `CHANGELOG.ar.md` and the files in `docs` are welcome as ordinary pull requests. When you change a file that exists in both languages, please update the other version so the English and Arabic say the same thing, or note in the pull request that the other still needs updating.

## Licence of contributions

The project is released under the MIT licence (see `LICENSE`). By sending a contribution you agree that it is released under the same licence.

Footprints and symbols taken from the KiCad libraries remain under KiCad's own licence, CC BY-SA 4.0 with its exception for use in designs. If you add material from another source, name the source and its licence in the pull request.
