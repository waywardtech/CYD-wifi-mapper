# Architecture

The interesting constraint in this project is the board. An ESP32 has about 520 KB of RAM, no PSRAM,
and a Wi-Fi stack that takes a large bite out of that. A full-colour frame buffer for the 320×240
screen alone would be 150 KB. Most of the design follows from living with that.

## One brain, four bodies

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

All behaviour lives in **`lib/core`**, plain C++ with no Arduino headers:

- `wm_core` is the data model (floors, objects, samples), JSON load and save, the isometric and 2D
  projection, point-in-polygon, and the heat-field interpolation.
- `wm_app` is the whole UI: screens, buttons, touch handling, drawing. `App::touch`, `App::press`,
  `App::tick` and `App::draw` are its entire surface.
- `wm_host` provides in-memory fakes for storage, clock and scanning, including the signal model
  (`fakeRssi`) behind the simulated radio: distance, walls and floors weaken a transmitter.

It reaches hardware through two small interfaces:

| Interface | Job | Firmware | Simulator | Browser |
|---|---|---|---|---|
| `Platform` | storage, clock, Wi-Fi scan | SD card, `millis`, `WiFi.scanNetworks` | in-memory files, fake radio | `localStorage`, simulated radio |
| `Canvas` | lines, fills, text | TFT_eSPI sprite | records draw commands for a PNG renderer | HTML canvas |

Because the same code runs in all of them, a UI change is checked on a laptop, rendered into the
README's pictures, and then runs unchanged on the device. [`src/main.cpp`](../src/main.cpp) is only
glue.

## Fitting in 520 KB

- **The screen is drawn in four 320×60 bands** through a single 16-bit sprite (about 38 KB instead of
  150 KB). `App::draw` is called once per band and skips anything outside the band. If the heap is
  fragmented at boot, the band height shrinks.
- **Blocking work waits for the overlay.** A Wi-Fi scan or an SD read can freeze the UI for seconds,
  so it is *requested* (`pendingScan`, `pendingOpen`) and only *run* in `tick()` after the "Scanning…"
  or "Opening…" box has been drawn. The user sees why it's busy, even though nothing can animate
  while it is.
- **Plan tracing happens in the browser,** not on the board. It needs far more memory than the CYD
  has, and the setup page is the right place for it.

## The data on the card

Two plain files per scan set, in [`docs/DATA_FORMAT.md`](DATA_FORMAT.md):

- `project.json` holds floors and placed objects, rewritten when they change. The setup page owns
  `floors`; the CYD owns `objects`; each re-reads the file before saving its part.
- `samples.jsonl` holds readings, **append-only**, one JSON object per line. Undo appends a marker
  instead of editing the file. A power cut can lose the reading in flight and nothing else.

Every access point heard is stored, up to 24 per spot, not just the bound ones, so binding a node
afterwards still counts readings already taken.

## Touch

The touch controller (XPT2046) is read by a small bit-banged driver, because the display owns the
HSPI bus and the SD card owns VSPI. It uses the pen interrupt as well as pressure to decide whether
the screen is touched, and the clock is deliberately slow; both came from real-hardware findings.

The panel is single-touch. One finger *taps* (act) or *drags* (pan; rotate when *TURN* is on in
isometric). Zoom is on buttons. The browser build adds pinch and wheel zoom by turning a second pointer
into `wm_touch_cancel` plus `wm_zoom_at` and `wm_pan`, so a pinch never fires a stray tap.

## The setup page

[`web/index.html`](../web/index.html) is a single file with no external resources, because it's
served from the CYD's own hotspot with no internet. It is gzipped and embedded in the firmware at
build time by `tools/embed_web.py` (the generated `src/web_assets.h` is never committed). The same file
runs standalone for the browser build, so it avoids native dialogs and routes storage and file
output through small helpers.

Automatic tracing works on a greyscale copy scaled to about 1800 px: thick strokes are walls,
text-sized blobs are dropped, door and window gaps are bridged, the outside is flood-filled from the
sheet's edge, and what remains is the building. It makes several passes (solid walls, scaled-door
solid walls for appraisal sketches, double lines, single-line sketches) and keeps the first that
works. Details are in [`CLAUDE.md`](../CLAUDE.md#automatic-plan-tracing-detectplan-in-webindexhtml).

## How it's tested

| What | How | Where |
|---|---|---|
| Core logic | Unity unit tests on the host | `pio test -e native` |
| Every screen | Simulator renders PNGs you can look at | `sim/run.sh` |
| Setup page | Headless Chrome, end to end | `test/web/test_web.py` |
| Plan tracing | Generated plan sheets in several drawing styles | `test/web/test_autotrace.py` |
| Browser build | Drives the WebAssembly app with taps | `test/web/test_emulator.py` |
| Firmware | Compiles for both boards in CI | `pio run -e cyd -e cyd2usb` |

What no automated test can cover is the board itself: touch feel, scan time, real signal. That's
what [hardware reports](https://github.com/waywardtech/CYD-wifi-mapper/issues/new?template=hardware_report.yml)
are for.
