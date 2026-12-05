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

- **Current Stage:** **Active Source & Companion Infrastructure (`ak-17.0` — Remote Build Compilation Pending)**
- **Published / Authored across `axiskuhlii`:** Organization profile (`.github`), brand/governance & release guides (`axis_kuhlii_documentation`), Android 17 source manifest (`axis_kuhlii_manifest`), vendor assets/RRO/sepolicy (`axis_kuhlii_vendor`), initial `ginkgo` device tree (`device_xiaomi_ginkgo`), modular companion apps (`axis_kuhlii_settings`, `axis_kuhlii_updater`), and static web/OTA feed portal (`axis_kuhlii_website`).
- **Not yet released:** Compiled ROM binary ZIPs and live signed OTA builds.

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
├── BUILD_GUIDE.md             # Host specs, repo sync, and AOSP build commands
├── CONTRIBUTING.md            # Contribution standards & PR conventions
├── DEVICE_SUPPORT.md          # Official device criteria and maintainer rules
├── LICENSE_POLICY.md          # Multi-license compliance & attribution strategy
├── ROADMAP.md                 # Public project milestones and release policy
├── SECURITY.md                # Security patch policy & vulnerability disclosure
├── SIGNING_GUIDE.md           # Offline release key signing & verification runbook
├── bootanimation/             # Boot animation concept, desc.txt, storyboard
├── guidelines/                # Color tokens (JSON) and typography specs
├── icons/                     # Adaptive app icon, favicon, system badge
├── logos/                     # Primary, secondary, light/dark, AK monogram, explorations
├── social/                    # GitHub org avatar and social preview banner
└── wallpapers/                # Dark, light, and desktop vector wallpapers
```

## Documentation Index

- **[Brand Guidelines](BRAND_GUIDELINES.md)** — Logo usage, emblem explorations, color palette, typography, and asset catalog.
- **[Build Guide](BUILD_GUIDE.md)** — Source synchronization, host requirements, and compilation steps.
- **[Device Support](DEVICE_SUPPORT.md)** — Official hardware requirements, SELinux policy, and maintainer duties.
- **[Roadmap](ROADMAP.md)** — Public development status from brand foundation through release readiness.
- **[Contributing](CONTRIBUTING.md)** — Naming rules, code/doc review expectations, and attribution hygiene.
- **[License Policy](LICENSE_POLICY.md)** — Apache 2.0, GPL-2.0, upstream license verification, and `NOTICE` handling.
- **[Security Policy](SECURITY.md)** — Vulnerability reporting, ASB integration goals, and build signing model.
- **[Signing Guide](SIGNING_GUIDE.md)** — Offline release key generation, APK/OTA signing, and SHA-256 verification.

## License

- Public documentation and wallpapers (`*.md`, `guidelines/`, `wallpapers/`) are licensed under **CC BY-SA 4.0**.
- Official brand marks (`logos/`, `icons/`, `social/`, `bootanimation/`) are licensed under **CC BY-ND 4.0** subject to [BRAND_GUIDELINES.md](BRAND_GUIDELINES.md).
- Custom OS source code, scripts, kernel, and bundled fonts retain their respective licenses (`Apache-2.0`, `GPL-2.0`, `OFL-1.1`). See [LICENSE_POLICY.md](LICENSE_POLICY.md) for full compliance rules.
