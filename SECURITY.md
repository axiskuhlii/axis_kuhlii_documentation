# Axis Kuhlii Security Policy

**Status:** Policy Specification (Active — Development Stage; no official ROM binaries or OTA endpoints exist yet).  

---

## 1. Security Philosophy

Security and user privacy are baseline requirements in **Axis Kuhlii OS**, not optional add-ons:
- **SELinux Enforcing:** Official device targets must boot and run with SELinux in `enforcing` mode.
- **Zero Telemetry:** Axis Kuhlii includes no analytics SDKs, usage tracking, or silent device telemetry.
- **Verified Software Supply Chain:** Official releases will ship with cryptographic checksums and verifiable release signatures.

---

## 2. Android Security Bulletin (ASB) Strategy

On active source trees (`ak-17.0` / Android 17):
- Monthly AOSP Security Bulletins will be integrated into the active release branch on a predictable monthly cadence.
- Kernel CVEs for supported devices will be tracked against upstream LTS / OEM security tags by each device maintainer.
- Devices whose maintainers fail to ship critical security updates within policy windows will be marked **Frozen / Unmaintained**.

---

## 3. Build Signing & Key Hygiene

- **Never use public AOSP `test-keys` for end-user builds.**
- Release signing keys (`releasekey`, `platform`, `shared`, `media`, `networkstack`, `bluetooth`, `sdk_sandbox`) and AVB keys must be generated offline and stored outside Git repositories.
- `KuhliiUpdater` validates HTTPS OTA manifests, SHA-256 package digests, and rejects `test-keys` feeds prior to applying updates.

---

## 4. Reporting a Security Vulnerability

When public repositories and builds become available, please **do not** disclose high-severity or exploitable vulnerabilities in public GitHub issues.

- **Security Contact:** Use GitHub Private Vulnerability Reporting via the Security tab of the affected repository under https://github.com/axiskuhlii (e.g. https://github.com/axiskuhlii/axis_kuhlii_documentation/security/advisories/new).
- **Expected Report Contents:**
  - Affected component or repository
  - Steps to reproduce or proof-of-concept
  - Affected build tag / commit hash (once builds exist)
  - Proposed mitigation (optional)

---

## 5. Supported Versions

| Version / Branch | Security Support |
|---|---|
| Documentation & Branding (`master`) | Active |
| Source Bring-Up (`ak-17.0` / Android 17) | Active (source only — no public binaries yet) |
| ROM Releases | `[TBD — Not yet released]` |
