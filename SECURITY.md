# Security and safety policy

This repository holds a hardware design: a schematic, a board layout and their documents. It contains no firmware. For this project a "vulnerability" is therefore something in the design or the documents that could put a person, a building or someone's data at risk.

## What to report privately

Please report these in private first, so a warning or a fix can be prepared before the details are public:

- **An electrical safety hazard.** Anything in the design that could cause electric shock, fire or overheating: an isolation distance that is too small, a problem on the relay contact side, a missing or wrongly rated protection part, a track too thin for its current.
- **A hardware security weakness.** A way the board could be made to switch a relay, be reprogrammed or leak information that the design does not intend and the documents do not mention.
- **Private information published by mistake.** A password, key, personal address or similar that is found in the files or in the history of this repository.

An ordinary mistake that puts nobody at risk, such as a wrong label, a part that does not fit or an error in a document, is not a security report. Open a normal issue for it; `CONTRIBUTING.md` explains how.

## Known by design

These points are intended and are not vulnerabilities:

- Anyone who can reach the USB-C connector or the test points can reprogram the ESP32 or reset it. The board has no protection against a person with physical access. Install it where only trusted people can reach it.
- Wi-Fi passwords and other secrets live in the firmware you load, not in this repository. Their safety depends on that firmware and its settings.
- The board has not been reviewed or tested against any product safety standard, and no compliance is claimed. This is stated in `README.md` and is not news; a specific fault that makes the board more dangerous than the documents say is.

## Which version is covered

Only the current design on the `main` branch, board revision V1.0. Older commits are not corrected.

## How to report

1. Open the repository's **Security** tab on GitHub and choose **Report a vulnerability**. The report is visible only to you and the maintainer.
2. If that button is not shown, open a normal issue that says only "I have a security report" and gives no details. A private way to continue will be arranged from there.

Please do not put the details in a public issue, a discussion or a pull request.

In the report, give:

- What the problem is and what could happen because of it.
- Where it is: the schematic sheet, the part reference (for example `K1` or `J3`), the area of the board or the file.
- How you found it: by reading the design, by calculation, or on a board you built. For a built board, describe the test and the conditions.
- Evidence where you have it: a datasheet or standard with the page or clause, a measurement, a photo.
- The commit you looked at, if you know it.

You may write in English or Arabic.

## What happens next

This is a one-person project, so replies are on a best-effort basis and no response time is promised.

- The report is read and, if the problem is confirmed, the design or the documents are corrected.
- A problem that makes the board unsafe to build is announced with a clear warning at the top of `README.md` as soon as it is confirmed, even before a fix is ready.
- The correction is recorded in `CHANGELOG.md`. You are credited there if you would like to be.

There is no reward programme.

## Firmware and other projects

Problems in firmware or software you run on the board belong to those projects, not here: for example ESPHome, Home Assistant, the Arduino core for ESP32 or Espressif's ESP-IDF. Please report them to the project concerned.
