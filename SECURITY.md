# Axis Kuhlii Security Policy

**Status:** Policy Specification (Phase 1 — Foundation).  
No official ROM binaries or OTA endpoints exist at this stage.

---

## 1. Security Philosophy

Security and user privacy are baseline requirements in **Axis Kuhlii OS**, not optional add-ons:
- **SELinux Enforcing:** Official device targets must boot and run with SELinux in `enforcing` mode.
- **Zero Telemetry:** Axis Kuhlii includes no analytics SDKs, usage tracking, or silent device telemetry.
- **Verified Software Supply Chain:** Official releases will ship with cryptographic checksums and verifiable release signatures.

---

## 2. Android Security Bulletin (ASB) Strategy

Once Phase 2 source trees are established:
- Monthly AOSP Security Bulletins will be integrated into the active release branch on a predictable monthly cadence.
- Kernel CVEs for supported devices will be tracked against upstream LTS / OEM security tags by each device maintainer.
- Devices whose maintainers fail to ship critical security updates within policy windows will be marked **Frozen / Unmaintained**.

---

## 3. Build Signing & Key Hygiene

- **Never use public AOSP `test-keys` for end-user builds.**
- Release signing keys (`releasekey`, `platform`, `shared`, `media`, `networkstack`, `bluetooth`, `sdk_sandbox`) and AVB keys must be generated offline and stored outside Git repositories.
- `KuhliiUpdater` (Phase 5–6) will validate OTA package signatures and SHA-256 hashes prior to applying updates.

---

## 4. Reporting a Security Vulnerability

When public repositories and builds become available, please **do not** disclose high-severity or exploitable vulnerabilities in public GitHub issues.

- **Security Contact:** `[TBD — Private security reporting email / GitHub Private Vulnerability Reporting to be enabled on public repositories]`
- **Expected Report Contents:**
  - Affected component or repository
  - Steps to reproduce or proof-of-concept
  - Affected build tag / commit hash (once builds exist)
  - Proposed mitigation (optional)

---

## 5. Supported Versions

| Version / Branch | Security Support |
|---|---|
| Foundation (`Phase 1` docs & branding) | Active (documentation only) |
| ROM Releases | `[TBD — Not yet released]` |
