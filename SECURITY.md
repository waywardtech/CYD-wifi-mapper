# Security

## Reporting a problem

Please report vulnerabilities **privately** through GitHub:
[Security → Report a vulnerability](https://github.com/waywardtech/CYD-wifi-mapper/security/advisories/new).
Don't open a public issue with exploit details. You'll get a reply as soon as the maintainer
can, usually within a week; this is a one-person hobby project, not a service with an SLA.

## What to know about running it

The CYD is a hobby board, and the mapper is built to be used briefly, at home, by its owner.

- **The setup hotspot has no real access control.** While the *HOTSPOT SETUP* screen is open,
  anyone who joins the `CYD-WiFiMap` network (default password `mapmywifi`, set by `AP_PASS` in
  [`src/main.cpp`](src/main.cpp)) can read and change the scan sets on the card. The hotspot
  is off the rest of the time. Change the password before sharing a build, and don't leave
  the setup screen open.
- **Your home Wi-Fi password is stored on the device, unencrypted.** It is optional, entered on
  the setup page, kept in the ESP32's flash, and used only so each reading can record which
  mesh node the CYD joined (and to set the clock from a public NTP server while joined). Treat
  the board like any other device that holds that password.
- **Scan sets contain what the CYD heard.** Each reading lists nearby access points: their
  addresses, names and signal strength, which can identify neighbours' networks, plus the
  positions where you stood. Don't publish `samples.jsonl` without looking through it.
- **Floor plans reveal addresses.** Real floor plans often carry the property address and the
  drafter's copyright. This repository ignores `local/` so they stay out of git.
- **The plan image never leaves your browser.** Tracing runs locally on the setup page; only the
  traced lines are saved. Opening a PDF fetches the pdf.js renderer from a public CDN once, and
  nothing about your file is sent.

## Supported versions

Only the latest release is supported.
