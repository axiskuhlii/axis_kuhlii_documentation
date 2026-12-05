# Axis Kuhlii Build Guide

> **Status:** Source Manifest, Vendor Assets, & Companion Apps Published (`master` / `ak-17.0` — remote hardware compilation pending).

---

## 1. Host System Requirements (AOSP / Android 17)

Building Android Open Source Project releases requires a dedicated 64-bit Linux host:

| Resource | Minimum | Recommended |
|---|---|---|
| **OS** | Ubuntu 22.04 LTS / 24.04 LTS (`x86_64`) | Ubuntu 24.04 LTS |
| **CPU** | 8 cores / 16 threads | 16+ cores / 32+ threads |
| **RAM + Swap** | 32 GB RAM (+ 16 GB swap) | 64 GB+ RAM |
| **Storage** | 400 GB free NVMe SSD | 600+ GB free NVMe SSD (source + `out/` + `ccache`) |
| **Network** | Stable broadband (100+ GB initial sync) | Unmetered high-speed connection |

Required host packages typically include `git-lfs`, `repo`, `python3`, `openjdk`, `bc`, `bison`, `flex`, `zip`, `unzip`, `curl`, `libssl-dev`, and standard AOSP build-essential libraries.

---

## 2. Source Synchronization Workflow

```bash
# 1. Create workspace directory
mkdir -p axis_kuhlii && cd axis_kuhlii

# 2. Initialize repository (Android 17 / ak-17.0)
repo init -u https://github.com/axiskuhlii/axis_kuhlii_manifest.git -b ak-17.0 --git-lfs

# 3. Optional reference device local manifest (example: ginkgo)
mkdir -p .repo/local_manifests
curl -fsSL https://raw.githubusercontent.com/axiskuhlii/device_xiaomi_ginkgo/ak-17.0/local_manifests/ginkgo.xml -o .repo/local_manifests/ginkgo.xml

# 4. Synchronize sources
repo sync -c --no-clone-bundle --no-tags -j$(nproc --all)
```

---

## 3. Compilation Workflow

```bash
# 1. Load build environment
source build/envsetup.sh

# 2. Configure ccache (recommended: 50-100 GB)
export USE_CCACHE=1
export CCACHE_EXEC=/usr/bin/ccache
ccache -M 75G

# 3. Select target device (trunk-stable Android 17 cp2a)
lunch axis_kuhlii_<codename>-cp2a-userdebug

# 4. Build installation package
mka bacon
```

---

## 4. Signing Notes

- Local development test builds may use default `userdebug` keys strictly for personal device testing.
- Any public or OTA-distributed build **must** be signed with private release keys following [SECURITY.md](SECURITY.md) and [LICENSE_POLICY.md](LICENSE_POLICY.md).
