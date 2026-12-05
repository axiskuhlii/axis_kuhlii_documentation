# Axis Kuhlii Device Support Policy

**Current Supported Devices:** *None officially released yet* (Initial bring-up target: Xiaomi Redmi Note 8 `ginkgo`).  
**Maintainer Applications:** *Open via [maintainer application form](https://github.com/axiskuhlii/.github/blob/master/ISSUE_TEMPLATE/maintainer_application.yml)*.

---

## 1. Purpose

Axis Kuhlii aims to support Android devices sustainably without sacrificing build quality. Support is granted per device based on source transparency, maintainer reliability, and hardware stability — never on device popularity alone.

---

## 2. Technical Requirements for Official Devices

Before a device can be considered for official Axis Kuhlii support:

1. **Open-Source Kernel:** Complete, compilable kernel source matching the device's shipped tree under `GPL-2.0` (`kernel/<oem>/<platform>`). Prebuilt kernels without matching public source are ineligible.
2. **Clean Device & Vendor Trees:** Complete `device/<oem>/<codename>` and `vendor/<oem>/<codename>` repositories with documented proprietary blob extraction scripts and accurate copyright/license headers.
3. **SELinux Enforcing:** Builds must boot and operate cleanly with SELinux set to `enforcing` (no `permissive` hacks or broad `untrusted_app` relaxations).
4. **Core Hardware Functionality:** Calls, mobile data, Wi-Fi, Bluetooth, GPS, camera, biometrics (where supported), audio, sensors, and USB/charging must function reliably.
5. **No Unapproved Hacks:** Device trees must not depend on closed-source performance boosters, tampered safety bypasses, or obfuscated binaries.

---

## 3. Maintainer Responsibilities

An official device maintainer commits to:
- Maintaining active ownership of the device tree and resolving device-specific regressions.
- Delivering timely monthly builds aligned with Android Security Bulletin (ASB) updates.
- Testing every build personally on target hardware before publishing signed OTA metadata.
- Triaging GitHub issues for their device professionally and respectfully.

---

## 4. Support Status Lifecycle

| Status | Meaning |
|---|---|
| **Planned** | Target under bring-up or pre-release validation |
| **Active / Official** | Actively maintained, receiving signed monthly ASB updates |
| **Frozen / Unmaintained** | Maintainer inactive or hardware retired; removed from active OTA schedule until adopted |

---

## 5. Applying for Maintainership

Submit candidate device trees through the [maintainer application template](https://github.com/axiskuhlii/.github/blob/master/ISSUE_TEMPLATE/maintainer_application.yml) or start a thread at https://github.com/orgs/axiskuhlii/discussions.
