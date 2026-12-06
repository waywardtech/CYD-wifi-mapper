# Survey guide

How to get a map you can trust. The tool does the arithmetic; the quality of the map is down to how
you walk.

## Before you start

1. **Trace every floor, once.** On the setup page, load the plan image, set the scale by tapping
   two points a known distance apart, check the outline, and save. Use the *same real-world corner*
   as the anchor on every floor so they stack.
2. **Place your kit.** In *PLACE*, tap each router and mesh node's spot, pick what it is and name it.
   Set the height in 3D by dragging the amber pole. Walls are a standard height per floor, so a node
   on a high shelf or a ceiling is worth the extra tap.
3. **Bind the radios.** Stand right next to a router or mesh node, press *BIND*, and pick it from the
   list. The strongest entry is almost always the device in front of you. A node can broadcast on
   several addresses; bind the one at the top.
4. **Optional: enter your home Wi-Fi** on the setup page. With it, each reading also records which
   mesh node the CYD *joined*, which is what powers the mesh-split view. Without it you still get
   signal strength from every access point.

## Taking readings

- **Tap where you stand, then *SCAN HERE*.** Zoom in first when accuracy matters; the position you
  tap is the position that's recorded.
- **Hold still for a few seconds.** The CYD takes three scans and averages them. Moving mid-scan
  smears the reading across two places.
- **Hold it the same way every time.** Out in front of you, screen toward you, at a steady height.
  Your body soaks up 2.4 GHz, so holding the board against your chest or with your back to the
  router costs you signal. Set the height in the survey bar if you're not at the default.
- **Every 2–3 metres is plenty** in an open area. Add spots where things change: doorways, the far
  side of a wall, stairs, corners, and the rooms you actually use.
- **Do the problem places.** The dead-looking corner, the home office, the room where video calls
  stutter. A dense cluster there tells you more than a perfect grid everywhere.
- **Both floors, same day.** Do the whole house in one pass if you can. Neighbours' networks, your
  own devices and the weather all change over a day.
- **Made a mistake?** *UNDO* takes back the last reading. Readings are saved the instant they're
  taken, so a dead battery loses at most the one in progress.

## Reading the map

Signal strength is in dBm, so numbers closer to zero are stronger (−50 is much better than −80).
These are common rules of thumb, not guarantees. Different radios report different numbers, and the
CYD's won't match your phone's.

| Reading | Roughly means |
|---|---|
| −50 or stronger | Excellent |
| −50 to −67 | Good for most uses, including video |
| −67 to −75 | Usable, and the first to wobble |
| −75 to −85 | Weak; expect drops and slow speeds |
| Weaker than −85 | Effectively no service |

How to use the views:

- **Best** colours each spot by the strongest bound device. This is "what could I get here".
- **One source** (cycle the source button) shows a single device's own reach. Use it to see whether
  a node is pulling its weight.
- **Link node** colours the floor by which mesh node the CYD *joined*. Where the colours change is
  where your devices hand over. A long ragged boundary, or a node that owns almost nothing, means
  it's probably in the wrong place.
- **Dots** hides the estimate and shows only what you measured, at the height you measured it. When
  a heat map surprises you, switch to dots and check there's actually a reading nearby.
- **Tap any spot** for its breakdown.

The darkened areas of a heat map are guesses. They're far from any measurement. Add readings there
before drawing conclusions.

## Trying a change

The mapper is good at *before and after*. Keep each experiment as its own scan set, for example
*Node in the hall* and *Node in the office*, and survey the same spots in each. Comparing two scan
sets side by side isn't built in yet ([roadmap](ROADMAP.md)), but the files are plain
[JSON](DATA_FORMAT.md), so the setup page's export and a spreadsheet will do it today.

## What it can't tell you

- It measures **2.4 GHz only**; a 5 GHz network that looks dead here may be fine.
- It hears **access points**, not how well your phone, speaker or TV transmits back.
- The field between readings is an **interpolation that doesn't know about walls**.

More in the README's [limits section](../README.md#-what-it-can-and-cant-measure).
