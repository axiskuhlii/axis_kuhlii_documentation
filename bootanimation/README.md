# Axis Kuhlii Boot Animation Concept

This directory defines the visual concept and AOSP `bootanimation.zip` specification for **Axis Kuhlii OS**.

## Design Goals

1. **OLED Power Efficiency**: True dark background (`#0E110F` / `#000000` trim) avoids full-panel illumination during cold boot.
2. **Low Memory Footprint**: Minimalist geometric vector-derived frames compressed as indexed PNGs (or lossless WebP where supported) keep the archive under ~3 MB.
3. **Fast Time-to-Loop**: Short `part0` intro (`~1.0s` at 60 FPS) immediately enters an unobtrusive breathing loop (`part1`) while Android completes boot services, followed by a clean `part2` exit fade (`c 1 0 part2`).

## Sequence Breakdown (`storyboard.svg`)

- **`part0` — Antler Trace & Emblem Form (Frames `0000`–`0059`, plays once)**:
  - Starts on a pure `#0E110F` canvas.
  - Symmetrical Muted Gold (`#C8A45D`) strokes trace the three-tined Bawean Deer antlers from the crown outward.
  - The Deep Forest Green (`#1E4D3B`) geometric head facets and alert ears fade in cleanly beneath the antlers.
- **`part1` — Breathing Loop (Frames `0060`–`0149`, loops while booting)**:
  - The assembled emblem holds steady in the upper-center optical focal zone.
  - Below it, the `AXIS KUHLII` geometric wordmark sits in Warm Ivory (`#F4F1EA`).
  - A subtle gold horizon pulse (`#C8A45D`, 30% -> 80% -> 30% opacity over 1.5 seconds) indicates active boot progress without spinning clutter.
- **`part2` — Clean Exit (Frames `0150`–`0173`, plays once upon `service.bootanim.exit=1`)**:
  - Wordmark and emblem settle downward in opacity into `#0E110F` for a seamless handoff to the lock screen / setup wizard.

## Packaging Reference (Future Build Integration)

When generating raster frames from vector sources in Phase 5 (`axis_kuhlii_vendor`):
- Store uncompressed (`zip -0r bootanimation.zip desc.txt part0 part1 part2`) as required by AOSP `frameworks/base/cmds/bootanimation`.
- Provide resolution variants (`1080x2400`, `1440x3120`, `720x1600`) or `trim.txt` crops per screen density bucket.
