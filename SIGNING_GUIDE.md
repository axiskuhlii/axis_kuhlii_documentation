# Axis Kuhlii Release Signing Guide

Official and OTA-distributed **Axis Kuhlii OS** builds must never ship with default AOSP `test-keys`. Release signing keys remain strictly offline on the build operator's secured host and are never committed to Git.

---

## 1. Security Rules

1. Never add `.pk8`, `.pem`, `.jks`, or private keystore files to any repository.
2. Only `OFFICIAL`, `RELEASE`, or `NIGHTLY` builds signed with project-owned release keys may be published through OTA manifests.
3. Publish a matching lowercase `sha256sum` digest alongside every signed installation package.

---

## 2. Offline Key Generation (One-Time Setup)

Store keys outside the source tree in an encrypted offline directory (e.g., `~/axis-kuhlii-keys` with `chmod 700`):

```bash
subject='/C=ID/ST=East Java/L=Gresik/O=Axis Kuhlii/OU=Release Engineering/CN=Axis Kuhlii'
for key in releasekey platform shared media networkstack sdk_sandbox bluetooth; do
  ./development/tools/make_key ~/axis-kuhlii-keys/$key "$subject"
done
```

---

## 3. Signing Target Files & Generating Release ZIPs

After building `target_files-package`:

```bash
export AXIS_KUHLII_BUILD_TYPE=OFFICIAL

sign_target_files_apks \
  -o -d ~/axis-kuhlii-keys \
  "$OUT/obj/PACKAGING/target_files_intermediates/"*-target_files*.zip \
  signed-target_files.zip

ota_from_target_files \
  -k ~/axis-kuhlii-keys/releasekey \
  --block \
  signed-target_files.zip \
  "AxisKuhliiOS-17.0-$(date -u +%Y%m%d)-OFFICIAL-<codename>.zip"
```

---

## 4. Generating Checksums & OTA Manifest Entry

```bash
sha256sum "AxisKuhliiOS-17.0-$(date -u +%Y%m%d)-OFFICIAL-<codename>.zip"
```

Populate the matching `https://` release metadata entry matching `ota_device.schema.json` and run `validate_ota.py` before deploying OTA JSON updates.
