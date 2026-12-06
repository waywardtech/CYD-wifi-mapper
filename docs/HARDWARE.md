# Hardware

The mapper runs on the **ESP32-2432S028R**, the board the community calls the *Cheap Yellow
Display* (CYD). It's sold under many names for about $15. This page covers which boards work, how
it uses them, and what the board can't do.

## Which board do I have?

There are two common revisions, and each has its own firmware build:

| You have | Panel | Build | Flash with |
|---|---|---|---|
| **One** micro-USB port | ILI9341 | `cyd` | `pio run -e cyd -t upload` |
| **Micro-USB and USB-C** ports | ST7789 | `cyd2usb` | `pio run -e cyd2usb -t upload` |

Picked wrong? Nothing is damaged. The splash screen just looks wrong (colours inverted, or red and
blue swapped). Flash the other build. Clones vary, so if neither looks right,
[open a hardware report](https://github.com/waywardtech/CYD-wifi-mapper/issues/new?template=hardware_report.yml).

## What the firmware uses

| Part | Detail | Pins |
|---|---|---|
| Display | 2.8" 320×240, on the HSPI bus, driven by [TFT_eSPI](https://github.com/Bodmer/TFT_eSPI) | MOSI 13, MISO 12, SCK 14, CS 15, DC 2, backlight 21 |
| Touch | XPT2046, resistive, read by a small bit-banged driver | CLK 25, CS 33, DIN 32, DOUT 39, pen IRQ 36 |
| microSD | On the separate VSPI bus, so it works alongside the display | MOSI 23, MISO 19, SCK 18, CS 5 |
| Wi-Fi | The ESP32's own 2.4 GHz radio | n/a |

The speaker, RGB LED and light sensor on the board are not used.

The pin numbers live in [`platformio.ini`](../platformio.ini) (display) and
[`src/main.cpp`](../src/main.cpp) (touch and SD). They're the ones commonly published for this
board; clones occasionally differ.

## What you need besides the board

- A **microSD card formatted FAT32**. Cards of 32 GB or less are the safest choice. A scan set is
  tiny: a surveyed floor is a few kilobytes.
- A **USB cable that carries data.** A charge-only cable powers the board but won't flash it.
- A power source for walking around: a USB power bank works. A survey is a lot of standing and
  tapping, so a screen that's awake and a cable that isn't tugging help.

## Things the hardware can't do

- **Multi-touch.** The resistive screen reads two fingers as one point halfway between them, so
  pinch-to-zoom is impossible on the device. Zoom is on the *+* and *−* buttons (0.5× to 12×). The
  browser build does support pinch, because your computer's screen can.
- **5 GHz and 6 GHz.** The ESP32 radio is 2.4 GHz only.
- **Measure clients.** It hears access points (routers, mesh nodes). Speakers, TVs and consoles are
  Wi-Fi clients and don't broadcast in a way it can pick up as a source.
- **Stay cool and fast under load.** It has about 520 KB of RAM and no PSRAM, and Wi-Fi takes a big
  share. That's why the screen is drawn in strips (see [architecture](ARCHITECTURE.md)).

## Calibration

On first boot the screen asks for three presses: top-left, top-right and bottom-right. The result is
saved in the board's flash. To redo it, **hold a finger on the screen while you power the board
on**. While calibrating, the screen shows the raw touch readings, which is the first thing to
check if touch ever misbehaves ([troubleshooting](TROUBLESHOOTING.md#touch-doesnt-respond)).

## Confirmed so far

| Version | Result on a real CYD |
|---|---|
| 0.1.0 | Display, splash and calibration cross worked; touch did not. |
| 0.1.1 | Touch, calibration, microSD beside the display, scan-set listing and the hotspot setup page confirmed. |
| 0.1.2 | Flashed and used by hand end to end. |

Which exact variant each was tested on isn't recorded yet. If you run it on yours,
[tell us](https://github.com/waywardtech/CYD-wifi-mapper/issues/new?template=hardware_report.yml).
