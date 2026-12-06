# Contributing

Thanks for looking. The most valuable contribution right now costs nothing to make: **run it on
your CYD and tell us what happened**, using the
[hardware report](https://github.com/waywardtech/CYD-wifi-mapper/issues/new?template=hardware_report.yml)
form. Working reports are as useful as broken ones.

## Before you write code

Open an issue for anything bigger than a bug fix, so we can agree on the shape first. The
[roadmap](docs/ROADMAP.md) lists what's planned and what's deliberately out of scope.

## Set up

You need [PlatformIO](https://platformio.org/). No hardware is required for most work:

```bash
pio test -e native                         # unit tests for lib/core
pio run -e cyd -e cyd2usb                  # firmware must build for both boards
sim/run.sh                                 # render every device screen to sim/out/*.png
python tools/mock_device.py                # setup page at http://localhost:8032, fake SD card
```

The browser tests need `pip install pillow playwright` and Chrome. On Windows, `sim/run.sh`,
`pio test -e native` and `tools/build_artifact.py` need g++ and bash (WSL works); CI runs
everything on every push either way. The full list is in the README's
[Develop](README.md#-develop) section.

## The rules that keep this codebase small

These come from the constraints of the board and are enforced by review (and, where possible,
by tests):

1. **`lib/core` has no Arduino headers.** Hardware goes through `wm::Platform` and `wm::Canvas`.
   `src/main.cpp` is glue only; behaviour belongs in core, where a laptop can test it. Anything
   you add to those interfaces also needs a matching import in `wasm/wasm_main.cpp` and
   `web/emulator.html`.
2. **RAM is the budget.** The ESP32 has about 520 KB, no PSRAM, and Wi-Fi uses a lot of it. The
   screen is drawn in four 320×60 bands through one 16-bit sprite; `App::draw` is called once per
   band and must cull by the band. Don't allocate a full-screen sprite.
3. **`samples.jsonl` is append-only.** Undo is a marker line. A power cut may lose the reading in
   flight, never the file.
4. **The setup page is one file with no external resources**, because it's served from a hotspot
   with no internet. No `alert`, `confirm` or `prompt` (use `notify`, `sure`, `askText`);
   storage only through `store`; files only through `saveFile`. `test_web.py` fails on a native
   dialog.
5. **`src/web_assets.h` is generated** by `tools/embed_web.py`. Never edit or commit it.
6. **Never commit a real floor plan.** It carries an address and the drafter's copyright. Put
   yours in `local/` (git-ignored). To add a failing case for tracing, redraw an equivalent in
   `test/web/make_plans.py` first, then change thresholds.
7. **Blocking work goes through a pending flag.** Scans and card reads are requested with
   `App::pendingScan` / `App::pendingOpen` and run in `tick()` only after the overlay has been
   drawn.

## Pull requests

- Keep each one to a single concern, with a message that says *why*.
- UI changed? Run `sim/run.sh`, **look at the PNGs**, and run `python tools/readme_images.py` so
  the README pictures stay true.
- Behaviour changed? Add or update a test in `test/test_core/test_main.cpp`.
- Bump `FW_VERSION` and add a [changelog](CHANGELOG.md) line if a user would notice.
- The pull request template has the checklist.

## Reporting bugs and ideas

Use the issue forms; they ask for what we need. For security problems, see
[SECURITY.md](SECURITY.md). By taking part you agree to the [code of conduct](CODE_OF_CONDUCT.md),
and contributions are licensed under the project's [MIT license](LICENSE).
