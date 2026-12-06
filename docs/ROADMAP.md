# Roadmap

What's done, what's next, and what's deliberately not planned. Ideas are welcome through a
[feature request](https://github.com/waywardtech/CYD-wifi-mapper/issues/new?template=feature_request.yml).
Nothing here is a promise or a date.

## Done

- [x] Floor plan tracing in the setup page, including PDFs and appraisal sketches
- [x] Wireframe model in 2D and isometric 3D, stacked by level
- [x] Place, bind, survey and view; heat maps, mesh split, dots, per-spot detail
- [x] Drag to move, zoom to 12×, tap to add, on-screen keyboard for names
- [x] Runs on real hardware ([confirmed](HARDWARE.md#confirmed-so-far))
- [x] Desktop simulator, browser build, CI for both boards
- [x] Single-file firmware images attached to releases

## Next

- [ ] **More hardware confirmation:** both board variants, other clones, other SD cards
- [ ] **Move a placed object by dragging** (today: delete and re-add)
- [ ] **Compare two scan sets**, for before and after moving a node
- [ ] **A results viewer in the setup page**, so a survey can be explored on a big screen
- [ ] **Angled walls in auto-trace**, and reading printed dimensions to set the scale

## Maybe

- [ ] **Interpolation that knows about walls**, so a heat map doesn't bleed through them
- [ ] **Signal strength of client devices** (speakers, TVs, consoles) by listening to their traffic
      in promiscuous mode and matching by address
- [ ] **A guided walk mode** that suggests where to take the next reading

## Not planned

- **5 GHz or 6 GHz measurement.** The ESP32's radio can't do it. A different chip would be a
  different project.
- **Cloud accounts, telemetry or a companion app.** The point is a $15 board and your own files.
- **Vendor-specific mesh APIs.** The mesh split works with any mesh because it records the access
  point the CYD associated with.

## Out of scope on purpose

- **Pinch-to-zoom on the device.** The resistive screen is single-touch; see
  [hardware](HARDWARE.md#things-the-hardware-cant-do).
