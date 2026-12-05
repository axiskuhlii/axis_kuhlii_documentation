# Contributing to Axis Kuhlii

Thank you for your interest in contributing to **Axis Kuhlii** (`axis_kuhlii`). Because the project is currently in **Phase 1 (Foundation)**, contributions focus on documentation, branding refinement, architectural feedback, and tooling preparation.

---

## 1. Contribution Principles

- **Quality over volume:** Small, well-tested, and well-documented changes are preferred over large monolithic patches.
- **Upstream-first mindset:** Keep upstream AOSP and device-tree changes minimal and cleanly scoped.
- **Honest status reporting:** Never mark planned features or unverified device configurations as tested or complete.
- **Respect attribution:** Preserve existing copyright headers, commit authorship, and upstream license files (`NOTICE`, `LICENSE`, `COPYING`).

---

## 2. Naming Conventions (Mandatory)

Follow the official naming matrix across all repositories and code:

| Context | Convention | Example |
|---|---|---|
| Official Project Name | Title Case | `Axis Kuhlii` |
| Machine Identifier | `snake_case` | `axis_kuhlii` |
| GitHub Organization | lowercase | `axiskuhlii` |
| Project-Owned Repo | `axis_kuhlii_<name>` (`snake_case`) | `axis_kuhlii_vendor` |
| Documentation File | `UPPER_SNAKE_CASE.md` | `BRAND_GUIDELINES.md` |
| Custom Android App Dir | `PascalCase` | `KuhliiSettings` |
| Java / Kotlin Package | lowercase reverse-domain | `dev.axiskuhlii.settings` |
| Upstream AOSP Paths | Preserve upstream | `packages/apps/Settings` |

---

## 3. Commit Message Format

Use clear, atomic Conventional Commits on `master` in lowercase English without trailing periods or `Co-authored-by` trailers:

```text
type(scope): description
```

Examples:
- `style(logo): refine ak monogram antler stroke weight`
- `docs(license): clarify gpl-2.0 kernel attribution policy`
- `feat(settings): add battery cycle preference controller` *(future Phase 5)*

Preserve upstream author and `Signed-off-by` attribution when cherry-picking external open-source commits.

---

## 4. Pull Request Checklist

Before submitting any contribution:
1. Verify all changes adhere to `LICENSE_POLICY.md` and include no proprietary or unlicensed code/artwork from other ROM projects.
2. Check that SVG assets remain valid XML with explicit `viewBox` dimensions and palette tokens from `guidelines/COLOR_PALETTE.json`.
3. Ensure documentation uses neutral, accurate language distinguishing **Implemented**, **In Development**, and **Planned** states.
4. Keep unrelated files untouched.

---

## 5. Community & Communication

- **GitHub Organization:** https://github.com/axiskuhlii
- **Issue Tracker:** GitHub Issues on repositories under https://github.com/axiskuhlii
- **Maintainer Contact / Chat Channels:** `[TBD]`
