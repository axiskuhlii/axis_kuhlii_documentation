# Axis Kuhlii Brand Guidelines

**Version:** 1.0 (Foundation)  
**Tagline:** *Rare by Nature. Open by Design.*  
**Project Identifier:** `axis_kuhlii`

---

## 1. Brand Essence

Axis Kuhlii draws its identity from the **Bawean Deer (*Axis kuhlii*)** — an elusive, agile species endemic to Bawean Island in Gresik, East Java, Indonesia.

The brand translates those traits into software design:
- **Minimalist & Architectural:** Clean geometric precision, generous negative space, zero visual noise.
- **Grounded & International:** Proud of its Indonesian geographic inspiration while remaining legible and timeless for a global engineering community.
- **Restrained Luxury:** Deep natural tones paired with quiet metallic gold accents rather than neon gradients or gaming tropes.

### Important Boundaries
- Axis Kuhlii is an **Android Custom ROM software project**, not a wildlife conservation NGO.
- Do **not** imply official endorsement from Indonesian wildlife or forestry authorities.
- Avoid generic Android mascots, over-detailed wildlife illustrations, glow effects, or decorative display fonts.

---

## 2. Logo System & Explorations

All official artwork is authored as clean, scalable SVG vectors organized by asset category at the repository root.

### Five Design Explorations (`logos/explorations/`)

| Concept | File | Visual Direction | Assessment |
|---|---|---|---|
| **01. Bawean Deer Silhouette** | `concept_01_bawean_silhouette.svg` | Minimalist standing deer side profile with swept antler | Strong editorial mark; less compact in 24px square icons |
| **02. Geometric Deer Head** | `concept_02_geometric_deer_head.svg` | Symmetrical faceted head shield, alert ears, and 3-tine lyre antlers | **Selected Primary Emblem** — scales cleanly from 16px favicon to 4K wallpaper |
| **03. Abstract Antler Symbol** | `concept_03_abstract_antler.svg` | Pure bifurcated antler crown over central axis stem | Strong secondary motif for UI dividers and boot animations |
| **04. AK Monogram** | `concept_04_ak_monogram.svg` | Geometric `A` + `K` where the `K` upper arm forms a 2-tine antler | **Selected Monogram** — ideal for badges, watermarks, and terminal headers |
| **05. Minimalist Wordmark** | `concept_05_minimalist_wordmark.svg` | Custom geometric uppercase `AXIS KUHLII` with accented `K` terminal | **Selected Logotype** — crisp vector paths immune to font substitution |

### Official Logo Assets

| Asset | File | Intended Use |
|---|---|---|
| Primary Logo | `logos/axis_kuhlii_logo_primary.svg` | Documentation headers, light web surfaces, presentations |
| Secondary Logo | `logos/axis_kuhlii_logo_secondary.svg` | Vertical/square cards, About screens, posters |
| Horizontal Wordmark | `logos/axis_kuhlii_wordmark_horizontal.svg` | Compact navigation bars and wide headers |
| Icon-Only Mark | `logos/axis_kuhlii_icon_only.svg` | Small UI slots, avatars, OS badges |
| AK Monogram | `logos/axis_kuhlii_monogram_ak.svg` | Compact square stamps, developer watermarks |
| Light Logo Variant | `logos/axis_kuhlii_logo_light.svg` | Dark surfaces (`#0E110F` / `#121614`) |
| Dark Logo Variant | `logos/axis_kuhlii_logo_dark.svg` | Monochrome light surfaces and print |

### Clear Space & Minimum Size Rules
- **Clear Space:** Maintain at least `0.25x` of the emblem width around all sides of the mark.
- **Minimum Size:** Icon-only mark minimum `16×16 px` (use simplified `icons/axis_kuhlii_favicon.svg` below `32 px`). Full horizontal lockup minimum width `180 px`.
- **Do Not:** Stretch, skew, rotate, add drop shadows, apply rainbow/neon gradients, or recolor the emblem outside approved palette tokens.

---

## 3. Color Palette

Machine-readable tokens are stored in `guidelines/COLOR_PALETTE.json`.

### Core Brand Colors

| Name | HEX | RGB | Usage |
|---|---|---|---|
| **Forest Green** | `#1E4D3B` | `30, 77, 59` | Primary brand mark, active controls, primary buttons (light) |
| **Deep Charcoal** | `#121614` | `18, 22, 20` | Dark surfaces, primary light-mode text, monochrome dark logo |
| **Warm Ivory** | `#F4F1EA` | `244, 241, 234` | Light canvas background, dark-mode primary text |
| **Muted Gold** | `#C8A45D` | `200, 164, 93` | Antler accent, focus highlights, subtle structural lines |

### Theme & UI Surfaces

| Token | Dark Theme | Light Theme | Role |
|---|---|---|---|
| Background | `#0E110F` | `#F4F1EA` | Root page / OLED canvas |
| Surface | `#161B18` | `#FFFFFF` | Cards, panels, Settings groups |
| Surface Elevated | `#1E2521` | `#EAE5DA` | Modals, active list tiles |
| Primary Interactive | `#2E7459` | `#1E4D3B` | Primary actions (AA contrast verified) |
| Accent | `#C8A45D` | `#9E7B36` | Badges, highlights (darkened on light bg for contrast) |
| Text Primary | `#F4F1EA` | `#121614` | Headings and primary copy |
| Text Secondary | `#A7B2AC` | `#46524C` | Subtitles and metadata |
| Border / Divider | `#2A332E` | `#D8D2C5` | 1dp/1px structural dividers |

### Semantic Colors

| State | Light Theme | Dark Theme |
|---|---|---|
| Success | `#1E6F4E` | `#4CAF84` |
| Warning | `#A8741A` | `#DDA84F` |
| Error | `#B33A3A` | `#E06C6C` |
| Info | `#2C5E7A` | `#5FA1C4` |

---

## 4. Typography

Full specifications reside in `guidelines/TYPOGRAPHY.md`.

- **Display / Headlines:** **Space Grotesk** (500–700)
- **UI & Documentation Body:** **Inter** (400–600), with **Manrope** as geometric alternative
- **Code / Identifiers:** **JetBrains Mono** or **Geist Mono** (400–500)

All chosen typefaces are licensed under **SIL Open Font License 1.1 (OFL-1.1)**.

---

## 5. Additional Brand Assets

| Category | Files | Purpose |
|---|---|---|
| **Icons** | `icons/axis_kuhlii_app_icon.svg`, `axis_kuhlii_favicon.svg`, `axis_kuhlii_system_badge.svg` | Adaptive launcher icon (`108dp`), browser favicon, Settings "About Phone" card |
| **Social** | `social/github_org_avatar.svg`, `github_social_preview.svg` | `512×512` org avatar and `1280×640` GitHub OpenGraph banner |
| **Wallpapers** | `wallpapers/axis_kuhlii_wallpaper_dark.svg`, `axis_kuhlii_wallpaper_light.svg`, `axis_kuhlii_wallpaper_desktop.svg` | Bawean topographic contour wallpapers (9:19.5 mobile & 4K desktop) |
| **Boot Animation** | `bootanimation/README.md`, `desc.txt`, `storyboard.svg` | AOSP `bootanimation.zip` 60 FPS OLED concept and `part0`–`part2` sequence |
