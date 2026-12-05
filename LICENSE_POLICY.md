# Axis Kuhlii License & Open-Source Compliance Policy

Axis Kuhlii is committed to strict legal and ethical compliance across the Android Open Source Project ecosystem. **No single license applies blindly to the entire ROM.** Every repository and component retains the license of its upstream origin or its specific Axis Kuhlii contribution license.

---

## 1. Licensing Matrix by Component Type

| Component Category | Primary License | Compliance Rules |
|---|---|---|
| **AOSP Core & Frameworks** | Apache License 2.0 (with BSD/MIT/ISC subcomponents) | Preserve `NOTICE` files, Apache headers, and modification notices |
| **Axis Kuhlii Custom Apps & Tools** (`KuhliiSettings`, `KuhliiUpdater`, scripts) | Apache License 2.0 | Include standard Apache-2.0 `LICENSE` and copyright header |
| **Linux Kernel & Kernel Modules** | GNU General Public License v2.0 (`GPL-2.0`) | Must publish complete corresponding source code and defconfig/patches for every shipped binary kernel |
| **Third-Party Libraries & Fonts** (`Space Grotesk`, `Inter`, `Manrope`, `JetBrains Mono`) | SIL OFL-1.1 / MIT / BSD / etc. | Preserve `OFL.txt` / upstream license text and attribution |
| **Device Vendor Blobs** | OEM Proprietary / Redistributable Firmware | Never claim ownership; document origin firmware version and extraction path |
| **Original Brand Artwork** (`logos/`, `icons/`, `wallpapers/`, `bootanimation/`, `social/`) | Project-owned (license TBD upon public repo release — e.g. CC BY-SA 4.0 or project trademark notice) | Brand marks (`Axis Kuhlii` name and emblem) identify official builds and must not be misused to pass unofficial tampered builds as official |

---

## 2. Upstream Verification Rules

Before importing or cherry-picking **any** commit, driver, or component from an external ROM or open-source repository:

1. **Inspect the Source License:** Confirm whether the upstream repository carries an explicit `LICENSE` / `NOTICE` file and verify compatibility with the target Axis Kuhlii component.
2. **Preserve Git Authorship:** Never squash away upstream `Author`, `Signed-off-by`, or `Co-authored-by` metadata.
3. **Avoid Unmaintained / Unlicensed Dumps:** Do not copy unattributed code snippets, obfuscated binaries, or branding assets from other ROM projects (including study references such as `xdroid-oss`, `NusantaraProject-ROM`, or `ProjectInfinity-X`).
4. **Separate Proprietary Extraction:** Proprietary vendor files remain scoped strictly to device vendor trees (`vendor/<oem>/<codename>`) and must never be committed into core Apache-2.0 ROM repositories.

---

## 3. Contributor License Expectations

By submitting a pull request to an Axis Kuhlii repository, contributors confirm that:
- Their contribution is original work or properly licensed under the target repository's license.
- They have the right to submit the code under that license.
- Any third-party code included is explicitly attributed with its original license header.

---

## 4. Attribution & Takedown Contact

License questions, attribution corrections, or compliance inquiries: **`[TBD — Official compliance contact to be published before Phase 2 public source mirrors]`**.
