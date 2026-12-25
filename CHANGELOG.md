# Changelog

All notable changes to CYD Wi-Fi Mapper. The firmware version is `FW_VERSION` in
[`src/main.cpp`](src/main.cpp); a release tag `vX.Y.Z` must match it.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [1.0.0-alpha.1] - 2026-12-25

This alpha carries forward the survey and editing tools used on hardware in
0.1.2. The version display and release packaging have changed. The new
images still need a physical check on each board variant.


### Added
- Documentation set: [hardware](docs/HARDWARE.md), [survey guide](docs/SURVEY_GUIDE.md),
  [troubleshooting](docs/TROUBLESHOOTING.md), [architecture](docs/ARCHITECTURE.md),
  [roadmap](docs/ROADMAP.md), contributing, security and conduct policies, issue and pull
  request templates.
- Release workflow: pushing a `v*` tag builds both boards and attaches single-file firmware
  images (flash at offset `0x0`, no PlatformIO needed), the browser build and checksums.

### Changed
- README rewritten; pictures regenerated for the v0.1.2 screens.

## [0.1.2] - 2026-12-03

First version run end to end on a real CYD.

### Added
- **Drag to move the plan** in 2D and isometric views. *TURN* (isometric) makes a drag rotate
  the model instead.
- **Deeper zoom**: *+* and *-* zoom from 0.5× to 12× about the selected object (or your survey
  spot). In the browser build, pinch and the mouse wheel zoom where you point. The CYD's
  resistive screen senses one finger only, so pinch is browser-only.
- **Tap-to-add in PLACE**: tap an empty spot, pick what it is, then name it with an on-screen
  keyboard or tap *OK* to keep the suggested name. *NAME* renames the selection.
- **"Opening…" box** while a scan set loads from the card, drawn before the blocking read.

### Changed
- *ADD* button removed; adding happens by tapping. A tap away from a selection first lets go of it.
- SURVEY taps set your position in either view.

## [0.1.1] - 2026-11-29

### Fixed
- **Touch** on real hardware: the bit-banged XPT2046 clock was too fast. Half-periods are now
  2 µs, the pen interrupt (GPIO 36) is used alongside pressure, and raw readings are shown on
  the calibration screen.

### Added
- Floor plan tracing for real appraisal drawings: PDFs, wide doors, garage doors, thin
  appraisal-software walls, and floors named the American way ("First Floor" over a basement).

### Confirmed on hardware
- Display, calibration, touch, microSD alongside the display, scan-set listing and the setup
  hotspot at `192.168.4.1`.

## [0.1.0] - 2026-11-20

Initial release.

- ESP32 firmware for both CYD variants (ILI9341 and ST7789): place, bind, survey and view, in
  2D and isometric 3D, with heat maps, the mesh split and per-spot detail.
- Setup page with automatic floor plan tracing, served from the CYD's hotspot.
- Append-only `samples.jsonl` and `project.json` on the card ([format](docs/DATA_FORMAT.md)).
- Desktop simulator, WebAssembly build of the device UI, unit tests and CI.

[Unreleased]: https://github.com/waywardtech/CYD-wifi-mapper/compare/v1.0.0-alpha.1...HEAD
[1.0.0-alpha.1]: https://github.com/waywardtech/CYD-wifi-mapper/compare/v0.1.2...v1.0.0-alpha.1
[0.1.2]: https://github.com/waywardtech/CYD-wifi-mapper/commit/1e74f38
[0.1.1]: https://github.com/waywardtech/CYD-wifi-mapper/commit/d5f1498
[0.1.0]: https://github.com/waywardtech/CYD-wifi-mapper/commit/d406ec9
