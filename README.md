<div align="center">

<img src="docs/images/hero.png" alt="Two Cheap Yellow Displays side by side, each showing the same wireframe model of a house's ground floor in isometric view. On the left, the floor is coloured from green near the router in the front corner through yellow to deep red in the far room, where Router 1's signal is weakest. On the right, the same floor is split into a blue region and an orange region, showing which mesh node the device joined at each spot." width="100%">

# CYD WI-FI MAPPER

### Your phone shows you the Wi-Fi where you're standing. This shows you the whole house.

[![CI](https://github.com/waywardtech/CYD-wifi-mapper/actions/workflows/ci.yml/badge.svg)](https://github.com/waywardtech/CYD-wifi-mapper/actions/workflows/ci.yml)
![Version](https://img.shields.io/badge/version-1.0.0--alpha.1-informational)
![Status](https://img.shields.io/badge/status-runs%20on%20real%20hardware-brightgreen)
![Hardware](https://img.shields.io/badge/hardware-ESP32--2432S028R-F2C230)
![Cost](https://img.shields.io/badge/board-~%2415-blue)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

**[The problem](#-the-problem)** · **[A survey, step by step](#-a-survey-step-by-step)** · **[Floor plans](#-floor-plans-traced-for-you)** · **[Try it in a browser](#-try-it-in-a-browser)** · **[Get started](#-get-started)** · **[Docs](#-documentation)** · **[How it works](#-how-it-works)**

</div>

<sub>Every picture on this page is drawn by the project's own code: device screens by the desktop simulator, the one above by the WebAssembly build of the firmware's UI. They are not photos of a device. The house is a made-up demo, and its signal comes from a simulated radio (see <a href="#-try-it-in-a-browser">Try it in a browser</a>).</sub>

---

Everyone has a room where the video call freezes. You've moved the router, bought a mesh kit, and stood on the landing holding your phone in the air, and the bars still don't tell you *why*. Is it the distance? The brick chimney? The floor above? Or is your phone clinging to the wrong node, three rooms from a better one?

**CYD WI-FI MAPPER** answers by turning an ESP32 **"Cheap Yellow Display"**, a $15 touchscreen board, into a handheld Wi-Fi survey tool. You trace your floor plans once and place your router and mesh nodes on a wireframe model of the house. Then you walk from room to room, tapping where you stand. At every spot the CYD listens to every access point it can hear, notes which mesh node it would join, and saves the lot to a microSD card. Back on the screen the readings become a **heat map painted onto the model**, floor by floor, in 2D or isometric 3D.

There's no app, no account, no cloud and no subscription. The board does the listening and the drawing; your files stay on the card. A phone or laptop is only needed once, to trace the plans.

## 📡 The problem

A phone app tells you how strong the signal is *where you are standing*. It can't tell you what the signal looks like across the house, which node your devices end up on, or whether that basement corner is weak because of distance, a wall, or the floor above it.

Professional survey tools answer those questions, but they're laptop software built for offices and priced for them. This is the home version: your own plans, your own walk, a device you can lose down the back of the sofa without a second thought.

## ✨ What it does

| | |
|---|---|
| 🏠 **Floor plans in, model out** | Load an estate agent or appraisal plan, as an image or a PDF. Walls are found and traced automatically, then stacked by level: Basement, Ground, First and so on, worked out from the floor's name. |
| 🧊 **A wireframe house you can move around** | Isometric by default, flat 2D with one tap. Drag to move the plan; *TURN* makes drag rotate the 3D view. *+* and *−* zoom from 0.5× to 12× on whatever is selected, for placing things precisely. Other floors show as faint outlines above and below. |
| 📍 **Place your kit with a tap** | Tap a spot, pick what it is (router, mesh node, switch, speaker, TV, console), and name it on the on-screen keyboard or just tap *OK*. Set the height in 3D by dragging a pole. |
| 🔗 **Bind radios** | Stand next to a router or mesh node and pick it from a list of what the CYD can hear. The strongest entry is almost always the device in front of you. |
| 📶 **Survey** | Tap where you're standing, optionally set how high you're holding it, then *SCAN HERE*. Three scans are averaged and up to 24 access points are saved per spot, so binding a node later still counts readings already taken. |
| 🎨 **Heat maps** | Red through yellow to green, clipped to the inside of the floor's outline. Readings far from any measurement are drawn darker, because they're guesses. |
| 🧩 **The mesh split** | *Link node* colours the floor by which mesh node the CYD joined at each spot. It works with any mesh, because it records the access point it associated with. No vendor API is needed. |
| 🗂️ **Scan sets** | Each survey is its own project. Map the whole house once, and keep a separate "office router test" for trying a node in three different places. |
| 💾 **Plain files on the card** | JSON for the plans, one line per measurement for the readings. Export to CSV from the setup page. Format in [`docs/DATA_FORMAT.md`](docs/DATA_FORMAT.md). |

## 🧭 A survey, step by step

<table>
<tr>
<td width="33%"><img src="docs/images/screen-pick-kind.png" alt="A list titled Add here: what is it? with large buttons for Router, Mesh node, Switch, Speaker, TV and Console, and CANCEL, PREV and NEXT at the bottom."></td>
<td width="33%"><img src="docs/images/screen-name.png" alt="The naming screen: a text box reading Console 1 above an on-screen keyboard with digits, letters, SHIFT, SPACE, CLEAR, and CANCEL and OK buttons at the bottom."></td>
<td width="33%"><img src="docs/images/screen-place-height.png" alt="PLACE mode in isometric view: the same floor as a 3D wireframe with walls. A newly added Console 1 is selected and an amber pole with tick marks rises from its spot to set its height."></td>
</tr>
<tr>
<td><sub><b>1. Tap, then pick.</b> In <i>PLACE</i>, tap an empty spot in 2D or 3D and say what's there.</sub></td>
<td><sub><b>2. Name it,</b> or tap <i>OK</i> to keep the suggestion. <i>NAME</i> renames it later.</sub></td>
<td><sub><b>3. Set the height.</b> In ISO, drag the amber pole. Walls are a standard height per floor.</sub></td>
</tr>
<tr>
<td><img src="docs/images/screen-bind.png" alt="The BIND list, titled Stand by Mesh node 1: strongest first. Rows show signal strength, channel, network name and the end of each radio's address, for example minus 66, channel 6, HomeNet."></td>
<td><img src="docs/images/screen-survey-2d.png" alt="SURVEY mode in 2D: dozens of small coloured dots across the floor mark where readings were taken, and a magenta crosshair marks the current position. The status line reads sample 26, best minus 57 via Mesh node."></td>
<td><img src="docs/images/screen-view-iso.png" alt="VIEW mode in isometric view: the floor filled with an interpolated colour field, mostly green, with the survey spots as white dots and a colour scale from minus 48 to minus 92 at the right."></td>
</tr>
<tr>
<td><sub><b>4. Bind.</b> Standing by a node, pick its radio. Strongest first.</sub></td>
<td><sub><b>5. Survey.</b> Tap where you stand, then <i>SCAN HERE</i> and hold still for a few seconds. Each spot is saved the moment it's taken; <i>UNDO</i> takes the last one back.</sub></td>
<td><sub><b>6. View.</b> The readings become a field across the floor.</sub></td>
</tr>
</table>

New to this? The [survey guide](docs/SURVEY_GUIDE.md) covers how to walk, where to take readings, and how to read the result.

### Reading the results

<table>
<tr>
<td width="50%"><img src="docs/images/screen-view-router.png" alt="VIEW mode in 2D showing Router 1 alone: green near the router in the lower left corner, fading through yellow to a deep red patch in the far right room."></td>
<td width="50%"><img src="docs/images/screen-mesh-2d.png" alt="VIEW mode in 2D showing Link node: the left part of the floor is blue for Router 1 and the right part orange for Mesh node 1, with a ragged boundary between them."></td>
</tr>
<tr>
<td><sub><b>One source at a time.</b> Cycle the source button through each bound device to see its own reach. Here, the router barely covers the far room.</sub></td>
<td><sub><b>The mesh split.</b> Which node the CYD joined at each spot. The boundary is where your devices hand over.</sub></td>
</tr>
<tr>
<td><img src="docs/images/screen-view-dots.png" alt="DOTS mode in isometric view: each reading drawn as a coloured ball on a stalk at the height it was taken, with no interpolated field."></td>
<td><img src="docs/images/screen-detail.png" alt="The detail screen for sample 10 at 6.6, 2.3 metres, height 1.2 metres. Bars show Router 1 at minus 58, Mesh node 1 at minus 57 highlighted in amber, and Mesh node 2 at minus 72. Footer: Joined via Mesh node 1 at minus 57 dBm."></td>
</tr>
<tr>
<td><sub><b>Just the measurements.</b> <i>DOTS</i> hides the estimate and shows each reading at the height it was taken.</sub></td>
<td><sub><b>Tap any spot</b> for its breakdown: every bound device, and which one it joined.</sub></td>
</tr>
</table>

## 📐 Floor plans, traced for you

The plans that come with a house sale are black-and-white line drawings, often a PDF from the appraisal, full of clutter: door swings, room names, dimensions, stairs, a compass, a scale bar. The setup page finds the walls among all that and traces them: the outside of the building as one closed shape, and the interior walls as lines. You check it, set the scale by tapping two points a known distance apart, and save.

<table>
<tr>
<td colspan="2"><img src="docs/images/plan-sheet-solid.png" alt="A floor plan sheet in black on white: an L-shaped ground floor and a rectangular first floor side by side, with solid black walls, door swing arcs, window lines, room names with dimensions, a staircase, a bath, a compass and a scale bar."></td>
</tr>
<tr>
<td colspan="2"><sub><b>In:</b> a two-floor sheet, the way agents usually supply them. Load the same image for each floor and tap the one you want; the scale carries over.</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/images/trace-solid-ground.png" alt="The ground floor from the sheet, dimmed, with its outline traced in cyan with a dot at each of six corners, and seven interior walls traced in amber. Door swings, labels and the staircase are ignored."></td>
<td width="50%"><img src="docs/images/trace-solid-first.png" alt="The first floor from the sheet, dimmed, with its rectangular outline traced in cyan and the walls dividing the bedrooms and bathroom traced in amber. The bath is ignored."></td>
</tr>
<tr>
<td><sub><b>Out:</b> ground floor, six corners and seven walls.</sub></td>
<td><sub>First floor from the same sheet.</sub></td>
</tr>
<tr>
<td><img src="docs/images/trace-double-ground.png" alt="The same ground floor drawn with walls as pairs of thin parallel lines, with the outline traced in cyan and the interior walls in amber."></td>
<td><img src="docs/images/trace-sketch-ground.png" alt="The ground floor drawn as a thin single-line sketch, with the outline traced in cyan and the interior wall pieces in amber, broken where the doorways are."></td>
</tr>
<tr>
<td><sub>Walls drawn as <b>double lines</b>.</sub></td>
<td><sub>A thin <b>single-line sketch</b>, as appraisers often draw them.</sub></td>
</tr>
</table>

PDFs work directly: the setup page renders the page you pick (this needs an internet connection the first time, so on the CYD's hotspot use a screenshot instead). Appraisal-software sketches, with thin walls, wide doors and garage doors, are recognised too, and floors named the American way ("First Floor" over a basement) land on the right level. Tracing finds straight horizontal and vertical walls. Angled or curved walls are added by hand with *Walls*, strays are removed with *Erase*, and a plain rectangle is one tap away for a single room. It can't read the printed dimensions, so the scale is always yours to set.

<details>
<summary><b>The setup page</b></summary>

<img src="docs/images/setup-editor.png" alt="The setup page in a browser, dark themed: fields for floor name, level and wall height; a file picker holding the plan image; a toolbar with Auto-trace, Outline, Scale, Walls, Erase, Align, Break, Square snap, Undo, zoom and Fit; a message saying Traced automatically: 6 corners, 7 interior walls; and the sheet with the ground floor traced." width="100%">

The CYD serves this page from its own hotspot, so nothing needs installing: on the CYD choose *HOTSPOT SETUP*, join the `CYD-WiFiMap` network and open `http://192.168.4.1`. The plan image never leaves your browser; only the traced lines are saved to the card. The same page also works on its own (opened from disk, or hosted anywhere) and exports each scan set as `project.json` to copy onto the card.
</details>

## 🌐 Try it in a browser

No board yet? Build the browser version and play with the whole thing on your computer:

```bash
pip install ziglang playwright        # ziglang compiles the WebAssembly build
pio test -e native                    # also fetches ArduinoJson
python tools/build_artifact.py        # -> dist/artifact.html
```

`dist/artifact.html` is the whole app in one page: the setup page, plus an emulated CYD you tap and drag with the mouse, and pinch or scroll to zoom. The emulator is not a lookalike. It is [`lib/core`](lib/core), the firmware's own UI and logic, compiled to WebAssembly and drawn on a canvas, so *PLACE*, *SURVEY* and *VIEW* behave exactly as they do on the device.

The one thing a browser can't do is scan Wi-Fi, so in the browser the radio is **simulated**: every router and mesh node you place transmits, and walls and floors weaken the signal. That makes it useful for learning the workflow and for rough "what if the node went here?" planning, but its heat maps are a model, not a measurement. Readings taken on a real CYD can be imported from the card and viewed in the same page.

## 📏 What it can and can't measure

- **2.4 GHz only.** The ESP32's radio can't hear 5 GHz or 6 GHz, so faster bands aren't covered.
- **Only access points can be measured.** Routers and mesh nodes broadcast, so the CYD can hear them. Smart speakers, TVs and consoles are Wi-Fi *clients*: place them as landmarks to see what signal reaches them, but the CYD can't measure how well *they* transmit.
- **The mesh split is the CYD's view.** It joins your Wi-Fi from each spot and records the node it got. An ESP32 picks the strongest 2.4 GHz node; a phone may be steered somewhere else.
- **The field between readings is an estimate.** It is interpolated from nearby measurements and doesn't know about walls. More spots, better map.
- **Walls are a standard height per floor.** Not every room is, but it's close enough for this.
- **One finger.** The CYD's resistive screen reads two fingers as one point, so pinch-to-zoom works only in the browser. On the board, zoom with *+* and *−*.

## 🚀 Get started

You need:

- A **Cheap Yellow Display**, *ESP32-2432S028R* (about $15). Both the original single micro-USB board (ILI9341 panel) and the two-USB variant (ST7789) have a build. Not sure which you have? See [hardware](docs/HARDWARE.md).
- A **microSD card**, FAT32. Scan sets and readings live on it.
- A phone or laptop with a browser, once, to trace the floor plans.

### Option A: flash a release (no tools)

Download the `.bin` for your board from the [Releases page](https://github.com/waywardtech/CYD-wifi-mapper/releases), then write it at offset `0x0` with [esptool](https://github.com/espressif/esptool) (`pip install esptool`):

```bash
esptool.py --chip esp32 --port COM3 write_flash 0x0 cyd-wifi-mapper-v1.0.0-alpha.1-cyd.bin
```

Use the `-cyd2usb.bin` file for the board with two USB ports, and your own port name (`/dev/ttyUSB0` on Linux, for example). If the upload won't start, hold **BOOT** while it connects.

### Option B: build it yourself

With [PlatformIO](https://platformio.org/) (CLI or the VS Code extension):

```bash
git clone https://github.com/waywardtech/CYD-wifi-mapper.git
cd CYD-wifi-mapper
pio run -e cyd -t upload          # original single micro-USB CYD (ILI9341)
pio run -e cyd2usb -t upload      # two-USB variant (ST7789)
pio device monitor
```

### First boot

1. The splash appears. If the colours are inverted, or red and blue swapped, flash the other build.
2. The CYD asks for **three calibration taps**: top-left, top-right, bottom-right. To redo it later, hold a finger on the screen while powering on.
3. Choose *HOTSPOT SETUP*, join the `CYD-WiFiMap` network and open `http://192.168.4.1` to trace your plans.
4. Put the SD card in, open the scan set, and start placing.

The setup hotspot uses the password `mapmywifi`. Anyone who joins it can read and change the scan sets on the card, so change `AP_PASS` in [`src/main.cpp`](src/main.cpp) if that matters to you. It's only on while the *HOTSPOT SETUP* screen is open. See [SECURITY.md](SECURITY.md).

Giving the CYD your home Wi-Fi name and password (on the setup page) is optional. It's what lets each reading record which mesh node it joined. Without it you still get signal strength from every access point.

Something not working? [Troubleshooting](docs/TROUBLESHOOTING.md) covers touch, colours, the SD card and uploading.

## 📚 Documentation

| | |
|---|---|
| [**Survey guide**](docs/SURVEY_GUIDE.md) | How to walk, where to take readings, how to read the map |
| [**Hardware**](docs/HARDWARE.md) | Board variants, pins, what's confirmed, what the board can't do |
| [**Troubleshooting**](docs/TROUBLESHOOTING.md) | Flashing, touch, SD card, hotspot, floor plan tracing |
| [**Data format**](docs/DATA_FORMAT.md) | What's on the SD card, field by field |
| [**Architecture**](docs/ARCHITECTURE.md) | How a 520 KB board runs this, and how it's tested |
| [**Roadmap**](docs/ROADMAP.md) | What's done, next, and deliberately not planned |
| [**Changelog**](CHANGELOG.md) | What changed in each version |
| [**Contributing**](CONTRIBUTING.md) · [**Security**](SECURITY.md) · [**Conduct**](CODE_OF_CONDUCT.md) | How to help, how to report, how we behave |

## 🧩 How it works

```mermaid
flowchart LR
    core["<b>lib/core</b><br/>data model · projection<br/>heat field · touch UI"]
    core --> fw["<b>ESP32 firmware</b><br/>src/main.cpp<br/>display · touch · SD · Wi-Fi · hotspot"]
    core --> sim["<b>Desktop simulator</b><br/>sim/<br/>renders every screen to PNG"]
    core --> wasm["<b>Browser build</b><br/>wasm/ + web/emulator.html<br/>WebAssembly · simulated radio"]
    core --> tests["<b>Unit tests</b><br/>test/test_core"]
    web["<b>Setup page</b><br/>web/index.html<br/>auto-trace · scan sets · export"] -. "served from the CYD's hotspot" .-> fw
    web --> wasm
```

All the behaviour lives in **`lib/core`**, plain C++ with no Arduino headers. It talks to hardware through two small interfaces, a *Platform* (storage, clock, scanning) and a *Canvas* (lines, fills, text). The firmware, the simulator and the browser build each supply their own, so the same code is tested on a laptop, rendered to the screenshots above, and run on the device.

A few details that matter on a board with 520 KB of RAM and no PSRAM:

- **The screen is drawn in four 320×60 bands** through one 16-bit sprite, which keeps the frame buffer under 40 KB instead of 150 KB.
- **Readings are append-only.** Each one is a single line added to `samples.jsonl` the moment it's taken, and *UNDO* appends a marker rather than rewriting the file. A power cut can at worst lose the reading being written.
- **Scans and card reads are blocking, so the UI waits for the "Scanning…" or "Opening…" box** to reach the screen before starting.
- **Plan tracing runs in the browser**, not on the CYD: thick strokes are walls, small blobs are text, door gaps are bridged, and whatever the outside can't flood into is the building.

The full story is in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## 🧑‍💻 Develop

No hardware is needed for any of this:

```bash
pio test -e native                         # unit tests for lib/core
pio run -e cyd -e cyd2usb                  # firmware builds for both CYD variants
sim/run.sh                                 # render every device screen to sim/out/*.png
python tools/mock_device.py                # setup page at http://localhost:8032 with a fake SD card
python test/web/test_web.py                # setup page end to end in headless Chrome
python test/web/test_autotrace.py          # plan tracing on generated sheets
python tools/build_artifact.py && python test/web/test_emulator.py   # browser build, end to end
python tools/readme_images.py              # regenerate the pictures on this page
```

CI runs all of it on every push and uploads the firmware, the browser build and the screenshots. Pushing a version tag (`v1.0.0-alpha.1`) builds a release with single-file firmware images for both boards. The browser tests need `pip install pillow playwright` and Chrome.

```
lib/core/            portable C++: model + JSON + projection + heat field (wm_core), UI (wm_app), host fakes
src/main.cpp         CYD glue: TFT_eSPI display, bit-banged touch, SD, Wi-Fi scan, hotspot + web API
web/index.html       setup page: auto-trace, scan sets, export (gzipped into the firmware at build time)
web/emulator.html    emulated CYD screen for the browser build
wasm/                WebAssembly entry point for lib/core
sim/                 desktop simulator and screenshot renderer
test/test_core/      host unit tests
test/web/            browser tests and the generated plan sheets they trace
tools/               web embedding, browser build, mock device, README pictures
docs/                guides, hardware notes, data format, architecture, roadmap, pictures
```

## 🔭 What's next

- Run it on more boards and fix what that turns up. [Hardware reports](https://github.com/waywardtech/CYD-wifi-mapper/issues/new?template=hardware_report.yml) welcome
- Move a placed object by dragging
- Compare two scan sets: before and after moving a node
- Signal strength of client devices (speakers, TVs, consoles) by listening for their traffic
- Interpolation that knows about walls
- Angled walls in auto-trace

The whole list is in the [roadmap](docs/ROADMAP.md).

## 🤝 Contributing

The most useful thing you can do is run it on your CYD and say what happened. Bug fixes and ideas are welcome too: see [CONTRIBUTING.md](CONTRIBUTING.md), and please don't attach real floor plans to issues, since they carry addresses.

## 📜 License & credits

[MIT](LICENSE) © 2026 Daniel Teixeira-Gomes. All code, plans and pictures in this repository are original; the demo house and its floor plans are invented. The firmware *uses*, but does not include, [TFT_eSPI](https://github.com/Bodmer/TFT_eSPI) (FreeBSD-style), [ArduinoJson](https://arduinojson.org) (MIT) and the [ESP32 Arduino core](https://github.com/espressif/arduino-esp32) (LGPL-2.1), all compatible with distributing this project under MIT. Tests use [Unity](https://github.com/ThrowTheSwitch/Unity) (MIT) and [Playwright](https://playwright.dev) (Apache-2.0).

Thanks to Brian Lough and the [Cheap Yellow Display community](https://github.com/witnessmenow/ESP32-Cheap-Yellow-Display) for making a $15 board feel like a platform.
