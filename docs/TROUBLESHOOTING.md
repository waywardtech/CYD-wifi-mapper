# Troubleshooting

Start with the serial log. Connect the CYD and run `pio device monitor`; at boot it prints whether the
SD card was found, the screen strip height, and the free heap.

## Flashing

### Upload won't start, or hangs on "Connecting…"
Hold the **BOOT** button while the upload connects, and release when it starts writing. Also try a
different USB cable: charge-only cables power the board but carry no data.

### The port doesn't appear
The CYD uses a CH340-style USB-to-serial chip. Install its driver if your OS doesn't ship one. On
Linux, a service called `brltty` can grab the port; removing it frees the device.

### Wrong colours on the splash screen
Inverted colours, or red and blue swapped, mean the other board variant. Flash the other build:

```bash
pio run -e cyd -t upload        # one micro-USB port
pio run -e cyd2usb -t upload    # micro-USB + USB-C
```

## On the device

### Touch doesn't respond
1. Redo calibration: **hold a finger on the screen while powering on**.
2. During calibration the screen prints raw `z/x/y/irq` readings. If they never change when you
   press, the touch controller isn't being read. Check you've flashed a current version; the very
   first release had a clock that was too fast for the controller.
3. If the buttons trigger in the wrong places, calibrate again and press each cross firmly and
   precisely. Resistive screens like a fingernail or a stylus better than a fingertip.

### "SD MISSING" or no scan sets listed
- The card must be **FAT32**. exFAT cards (common above 32 GB) won't mount.
- Scan sets live under `/wifimap/<name>/` at the card's root.
- Reseat the card with the board powered off.

### The hotspot doesn't show up
It's only on while the *HOTSPOT SETUP* screen is open. Join `CYD-WiFiMap` (default password
`mapmywifi`, see [SECURITY.md](../SECURITY.md)), then open `http://192.168.4.1`. Some phones decide a
network with no internet is broken and switch away; turn off "auto-switch" or "smart network
switch" for the session.

### A scan takes a while
That's expected. *SCAN HERE* runs three full scans, a few seconds in total, and the screen can't
animate while it works. It shows a "Scanning…" box first so you know it's alive. If you've entered
home Wi-Fi details, it also joins your network, which adds time.

### Readings never show a "Link node"
The CYD only records the node it joined if it knows your home Wi-Fi name and password. Enter them on
the setup page. Without them you still get signal strength from every access point, just not the
mesh split. The CYD also needs to be in range of your network from that spot.

### My router/mesh node isn't in the BIND list
Stand closer. The list is sorted strongest first and shows what the CYD can hear on 2.4 GHz. A
router that only broadcasts on 5 GHz can't be heard at all.

## The setup page

### Opening a PDF shows a message about a screenshot
PDFs are rendered with pdf.js, which loads from the internet the first time. On the CYD's hotspot
there's no internet, so take a screenshot of the plan and load that instead, or open the setup page
at home with internet and trace there.

### Auto-trace got the outline wrong
It finds straight horizontal and vertical walls. Angled or curved walls, a plan with broken outer
walls, or a photo taken at an angle can confuse it. Use *Outline* or *Walls* to fix it by hand,
*Erase* to remove strays, or the one-tap rectangle for a single room. If you can share a redrawn
(not real) example that fails, [open an issue](https://github.com/waywardtech/CYD-wifi-mapper/issues/new?template=bug_report.yml).

### The scale is off
The setup page can't read the printed dimensions, so the scale is always yours to set: tap two points
a known distance apart.

## Still stuck?

Open a [hardware report](https://github.com/waywardtech/CYD-wifi-mapper/issues/new?template=hardware_report.yml)
or a [bug report](https://github.com/waywardtech/CYD-wifi-mapper/issues/new?template=bug_report.yml)
with your board, firmware version and the serial output.
