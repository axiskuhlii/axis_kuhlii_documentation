# Axis Kuhlii Typography System

Axis Kuhlii uses an open, geometric-humanist sans-serif typography stack designed for technical clarity across GitHub, web documentation, marketing visuals, and future Android System UI / Kuhlii Settings interfaces.

## Font Roles

| Role | Primary Family | Fallback Stack | Weight Range | Usage |
|---|---|---|---|---|
| **Display & Wordmark** | **Josefin Sans** | `Inter`, `system-ui`, sans-serif | 500 (Medium), 600 (SemiBold), 700 (Bold) | Titles, hero headers, ROM branding, `AK` monogram, social banners |
| **UI & Body** | **Inter** | `Manrope`, `Roboto`, `system-ui`, sans-serif | 400 (Regular), 500 (Medium), 600 (SemiBold) | Documentation, website body, Kuhlii Settings UI |
| **Technical & Code** | **JetBrains Mono** | `Geist Mono`, `ui-monospace`, monospace | 400 (Regular), 500 (Medium) | Identifiers (`axis_kuhlii`), CLI commands, manifests, build logs |

## Alternative / Android System Pairing

When targeting AOSP / Android SystemUI font overlays:
- **System UI / Settings**: `Inter` (or `Manrope` as a softer geometric alternative) paired with Android's native `Roboto` metrics for fallback stability.
- **Lockscreen Clock / Axis Dashboard**: `Josefin Sans` (clean geometric display aligned with wordmark & monogram).

## Type Scale & Tracking Guidelines

| Element | Size (Web / Docs) | Weight | Line Height | Letter Spacing |
|---|---|---|---|---|
| Wordmark ("AXIS KUHLII") | Variable | 600 | 1.0 | `+0.14em` |
| H1 / Hero | 40–56 px | 700 | 1.1 | `-0.02em` |
| H2 / Section | 24–32 px | 600 | 1.25 | `-0.015em` |
| Body | 16 px | 400 | 1.6 | `0` |
| Caption / Metadata | 12–13 px | 500 | 1.4 | `+0.02em` |
| Monospace Inline | 14 px | 400 | 1.5 | `0` |

## Licensing Note

- **Josefin Sans**: SIL Open Font License 1.1 (OFL-1.1)
- **Inter**: SIL Open Font License 1.1 (OFL-1.1)
- **Manrope**: SIL Open Font License 1.1 (OFL-1.1)
- **JetBrains Mono**: SIL Open Font License 1.1 (OFL-1.1)

All selected typefaces are free, open-source, and safe for bundling in documentation, websites, and AOSP system font overlays with proper `NOTICE` / `OFL.txt` attribution.
