# Axis Kuhlii Public Roadmap

> **License Note:** This document describes project direction and is shared under **CC BY-SA 4.0**. Planned work is never presented as released firmware.

---

## Brand & Governance Foundation — **Complete**

- Official project identity (`axis_kuhlii`, *Rare by Nature. Open by Design.*) and original Bawean Deer SVG brand system (`Josefin Sans`, OFL-1.1).
- Governance, contribution rules, security policy, and dual-layer artwork licensing (`CC BY-ND 4.0` / `CC BY-SA 4.0`).

---

## Source & Reference Device Infrastructure — **Active (`ak-17.0`)**

- Android 17 minimal-fork manifest (`axis_kuhlii_manifest`) and modular vendor configuration (`axis_kuhlii_vendor`).
- Xiaomi Redmi Note 8 (`ginkgo`) initial device tree (`device_xiaomi_ginkgo`).
- Remote baseline compilation and on-device hardware validation pending.

---

## System Identity & Companion Apps — **Active**

- OLED `bootanimation.zip`, dark/light default wallpapers, `OFL-1.1` font bundles, `AxisKuhliiThemeOverlay` RRO, and `axis_kuhlii_prop` SELinux rules packaged in `axis_kuhlii_vendor`.
- Modular companion apps authored: `KuhliiSettings` (`axis_kuhlii_settings`) and `KuhliiUpdater` (`axis_kuhlii_updater`).

---

## Public Release & Ecosystem — **In Progress**

- Offline release signing policy and public SHA-256 verification workflow.
- Project website (https://axiskuhlii.github.io/axis_kuhlii_website/), OTA metadata feed structure (`ota_device.schema.json`), and maintainer application template published.
- First signed public build (`[TBD]` — no public binaries released yet).
