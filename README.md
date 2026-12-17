# DevArt Gantry Theme

Minimal Gantry 5 site theme for Joomla 6, with a DevArt administrator hub for layouts, custom SCSS, and placing DevArt modules via Gantry Module Instance.

![Joomla](https://img.shields.io/badge/Joomla-6.x-blue)
![PHP](https://img.shields.io/badge/PHP-8.3%2B-green)
![Gantry](https://img.shields.io/badge/Gantry-5.6.4%2B-informational)
![Release](https://img.shields.io/badge/Version-1.0.5-orange)
![License](https://img.shields.io/badge/License-GPLv3%2B-red)

---

## Overview

DevArt Gantry Theme is a production **package** for Joomla 6:

- `g5_devartgantrytheme` — Gantry 5 site theme (Nucleus engine, Hydrogen-based)
- `com_devartgantrytheme` — administrator hub (Dashboard, Templates, Tools, Custom SCSS)

The **Gantry 5 Framework** (`pkg_gantry5` **5.6.4+**) is an **external dependency** and is **not** bundled.

The theme stays minimal and Gantry-native. Rich menus and complex widgets belong in companion DevArt packages (Elements, Widgets, Slider, News, RSS, …) placed with Gantry **Module Instance** / module positions.

---

## Version 1.0.3

Empty optional news sections (Maintop, Mainbottom, Above, Feature, Below, Subfeature, Bottom) no longer reserve frontend space when unused. After install: Gantry → **Styles** → **Recompile CSS**.

## Version 1.0.2

Opt-in **Overlap Previous** section variations on Feature and Subfeature (Small / Medium / Large).
Each can sit visually over the section above it. Showcase keeps **Overlap Slider**. Default outlines stay unchanged until selected in Layout Manager.

After install: Gantry → **Styles** → **Recompile CSS**.

## Version 1.0.1

Opt-in **Overlap Slider** section variations on Showcase (Small / Medium / Large).
Showcase can sit visually over the Slider section above it. Default outlines stay unchanged until the variation is selected in Layout Manager.

After install: Gantry → **Styles** → **Recompile CSS**.

## Version 1.0.0

DevArt Gantry Theme **1.0.0** is the first **stable public** release.

### Highlights

**Theme**
- News-oriented outlines with many optional module positions (unused multi-column slots collapse)
- DevArt colour presets and section variations
- Advanced background image controls on **Slider**, **Showcase**, and **Feature**
- Background video (muted looping MP4/WebM) on **Slider** and **Showcase** only
- Accessibility baseline: skip-to-content, focus-visible, prefers-reduced-motion, decorative video `aria-hidden`
- Update-safe `custom/scss/custom.scss` (survives package updates)

**Administrator hub**
- Dashboard shortcuts to Site Template Styles, Tools, and Gantry Themes
- Section backgrounds guide (which sections support advanced image / video)
- Custom SCSS editor and links to Gantry Docs / GitHub
- Catalog of companion DevArt apps for Module Instance placement

**Hardening**
- Escaped module titles and allowlisted chrome tags
- Hardened section Twig attributes
- JED-friendly display name (**DevArt Gantry Theme**)
- Package updateserver for native Joomla updates

### Requirements

- Joomla **6.0+**
- PHP **8.3+**
- Gantry 5 Framework **5.6.4+** (install separately)

### Safe update

- From **1.0.2**: install the 1.0.3 package ZIP (upgrade method).
- From **1.0.1** / **1.0.0**: install the 1.0.3 package ZIP (upgrade method).
- From **0.9.7 / 0.9.8** (`…gantrytheme` IDs): install the 1.0.3 package ZIP (upgrade method).
- From pre-release **`…gantrytemplate`** IDs: **uninstall** the old package/template/component first, then install 1.0.3 (IDs changed; not an in-place rename).

After install or SCSS changes: Gantry → open the theme style → **Styles** → **Recompile CSS**.

Saving Custom SCSS requires component permission `core.edit`. Anyone with that permission can change the theme SCSS that Gantry compiles into site CSS; grant it only to trusted administrators (comparable to trusting Super Users with site templates).

---

## Package Contents

Package ID: `pkg_devartgantrytheme`

| Extension | Type | Purpose |
|-----------|------|---------|
| `g5_devartgantrytheme` | Site template | Gantry 5 theme, layouts, SCSS, particles config |
| `com_devartgantrytheme` | Administrator component | Dashboard hub, Custom SCSS, Gantry shortcuts |

---

## Installation

1. Install **Gantry 5 Framework** 5.6.4+ if it is not already installed.
2. Download the latest package:

[`pkg_devartgantrytheme_v1.0.5.zip`](https://github.com/devartgr/devart-gantrytheme/releases/download/v1.0.5/pkg_devartgantrytheme_v1.0.5.zip)

3. Install via **System → Install → Extensions**.
4. Set a **DevArt Gantry Theme** style as default (or assign it to menu items).
5. Open Gantry → **Styles** → **Recompile CSS**.

---

## Updates

Joomla native updates use the package updateserver:

`https://raw.githubusercontent.com/devartgr/devart-gantrytheme/main/update.xml`

Changelog feed:

`https://raw.githubusercontent.com/devartgr/devart-gantrytheme/main/changelog.xml`

Always install the full `pkg_devartgantrytheme` ZIP — do not install the inner template or component ZIPs alone.

---

## Perfect For

- News and magazine Joomla sites that already use Gantry 5
- Teams that place DevArt modules via Module Instance instead of custom particles
- High-traffic / Cloudflare / Full Page Cache setups (theme HTML stays cache-friendly)
- Sites that need a thin, update-safe theme layer over Gantry Nucleus

---

## Backgrounds quick reference

| Section | Advanced background image | Background video |
|---------|---------------------------|------------------|
| Slider | Yes | Yes |
| Showcase | Yes | Yes |
| Feature | Yes | No |
| Other sections | Colour + basic image only | No |

Configure under Gantry → **Styles** for each outline.

---

## Documentation

- [changelog.xml](changelog.xml) — Joomla changelog feed
- [CHANGELOG.md](CHANGELOG.md) — developer changelog
- [docs/architecture.md](docs/architecture.md) — architecture
- [docs/accessibility.md](docs/accessibility.md) — accessibility notes
- [qa/checklist.md](qa/checklist.md) — Joomla QA checklist

External:

- [Gantry 5 Docs](https://docs.gantry.org/)
- [Gantry 5 GitHub](https://github.com/gantry/gantry5)

---

## Development

`source/` is the only editable product source. Generated packages belong under `builds/`. Official release copies belong under `releases/`.

```shell
php scripts/validate.php
php scripts/build.php
```

Copy a verified build to `releases/` only after local Herd smoke QA and VPS confirmation.

---

## License

GNU General Public License version 3 or later.

---

## Links

- Product / support: [https://www.devart.gr](https://www.devart.gr)
- GitHub: [https://github.com/devartgr/devart-gantrytheme](https://github.com/devartgr/devart-gantrytheme)

> DevArt is not affiliated with or endorsed by the Joomla! Project or Open Source Matters, Inc.
> Joomla! is a registered trademark of Open Source Matters, Inc.
