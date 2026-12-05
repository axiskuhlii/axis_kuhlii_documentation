<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logos/axis_kuhlii_logo_light.svg" />
    <source media="(prefers-color-scheme: light)" srcset="logos/axis_kuhlii_logo_primary.svg" />
    <img src="logos/axis_kuhlii_logo_primary.svg" alt="Axis Kuhlii" width="480" />
  </picture>
</p>

<h3 align="center">Rare by Nature. Open by Design.</h3>

<p align="center">
  Official brand &amp; public documentation repository for <strong>Axis Kuhlii</strong> (<code>axis_kuhlii</code>) — an independent Android Custom ROM project inspired by the Bawean Deer (<em>Axis kuhlii</em>) of Bawean Island, Gresik, East Java, Indonesia.
</p>

---

## Overview

**Axis Kuhlii OS** is an independent Android Open Source Project (AOSP) initiative focused on performance, stability, minimalism, purposeful customization, and privacy.

This repository (`axis_kuhlii_documentation`) holds the project's public brand identity, visual vector assets, governance policies, contribution standards, and security/licensing commitments.

> **Important Distinction:** Axis Kuhlii is a technology and open-source software project. Its name and visual emblem honor the endangered Bawean Deer (*Axis kuhlii*), without implying affiliation with wildlife authorities or conservation organizations.

## Current Project Status

- **Current Stage:** **Phase 2–3 Active (Source Manifest, Core Vendor, & Reference Device Tree Published)**
- **Published across `axiskuhlii`:** Organization profile (`.github`), brand/governance docs (`axis_kuhlii_documentation`), Android 17 source manifest (`axis_kuhlii_manifest`), core vendor config (`axis_kuhlii_vendor`), and initial Xiaomi Redmi Note 8 (`ginkgo`) device tree (`device_xiaomi_ginkgo`).
- **Not yet released:** Compiled ROM builds, custom Android apps (`KuhliiSettings`, `KuhliiUpdater`), OTA infrastructure, and public binary downloads.

## Official Identity

| Property | Value |
|---|---|
| Official Name | Axis Kuhlii |
| Project Identifier | `axis_kuhlii` |
| GitHub Organization | `axiskuhlii` (https://github.com/axiskuhlii) |
| ROM Display Name | Axis Kuhlii OS |
| Short Name | AK |
| Official Tagline | Rare by Nature. Open by Design. |
| Geographic Inspiration | Bawean Island, Gresik, East Java, Indonesia |

## Repository Structure

```text
axis_kuhlii_documentation/
├── .gitignore
├── README.md                  # Repository entry point
├── BRAND_GUIDELINES.md        # Visual identity, logo rules, colors, typography
├── CONTRIBUTING.md            # Contribution standards & PR conventions
├── LICENSE_POLICY.md          # Multi-license compliance & attribution strategy
├── SECURITY.md                # Security patch policy & vulnerability disclosure
├── bootanimation/             # Boot animation concept, desc.txt, storyboard
├── guidelines/                # Color tokens (JSON) and typography specs
├── icons/                     # Adaptive app icon, favicon, system badge
├── logos/                     # Primary, secondary, light/dark, AK monogram, explorations
├── social/                    # GitHub org avatar and social preview banner
└── wallpapers/                # Dark, light, and desktop vector wallpapers
```

## Documentation Index

- **[Brand Guidelines](BRAND_GUIDELINES.md)** — Logo usage, emblem explorations, color palette, typography, and asset catalog.
- **[Contributing](CONTRIBUTING.md)** — Naming rules, code/doc review expectations, and attribution hygiene.
- **[License Policy](LICENSE_POLICY.md)** — Apache 2.0, GPL-2.0, upstream license verification, and `NOTICE` handling.
- **[Security Policy](SECURITY.md)** — Vulnerability reporting, ASB integration goals, and build signing model.

## License

- Public documentation and wallpapers (`*.md`, `guidelines/`, `wallpapers/`) are licensed under **CC BY-SA 4.0**.
- Official brand marks (`logos/`, `icons/`, `social/`, `bootanimation/`) are licensed under **CC BY-ND 4.0** subject to [BRAND_GUIDELINES.md](BRAND_GUIDELINES.md).
- Custom OS source code, scripts, kernel, and bundled fonts retain their respective licenses (`Apache-2.0`, `GPL-2.0`, `OFL-1.1`). See [LICENSE_POLICY.md](LICENSE_POLICY.md) for full compliance rules.
