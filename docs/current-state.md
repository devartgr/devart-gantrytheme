# DevArt Gantry Theme — Current State

## Development Source

Current manifest version:

`1.0.5`

Package:

`pkg_devartgantrytheme`

Extensions:

- `g5_devartgantrytheme`
- `com_devartgantrytheme`

## Implemented Features

- Minimal Gantry 5 site template forked from Hydrogen 5.6.4
- DevArt color presets (teal, blue, green, red, orange, yellow, gray, dark)
- News-oriented layout stack with many optional module positions
- Positions kept from earlier milestones plus: over-navigation, slider (flush),
  maintop*, mainbottom*, bottom2, footer2-*, sidebar/aside
- Default/home Main container includes Sidebar column (collapses when empty)
- Utility above Footer 2; Copyright section with copyright + branding particles
  (branding defaults to Powered by Stathopoulos - DevArt)
- Empty multi-column position blocks collapse to full width for used columns
- Empty optional news sections (Maintop*, Mainbottom*, Above, Feature, Below,
  Subfeature, Bottom*) are hidden entirely so unused Module Positions leave no gap
- Page Settings Assets panel for custom CSS/JS links
- Auto-created `custom/scss/custom.scss` on install/update when missing
- Administrator hub: Dashboard / Templates / Tools + companion-app showcase
  (Elements catalog first, then Widgets, Slider, News, RSS); branded dashboard
  header image like other DevArt apps
- Tools editor for `custom/scss/custom.scss` with CSRF and ACL
- Package tooling support for `type="template"`
- English and Greek template/component language strings
- Package languages: en-GB, el-GR, fr-FR, de-DE, es-ES, it-IT, pt-PT
- Section variations (opt-in): remove/add spacing (incl. Small–XLarge padding/margin),
  section effects, center/narrow/wide layout, light/dark text, visibility
- Showcase-only overlap variations (opt-in): Overlap Slider Small / Medium / Large
  pulls Showcase up over the Slider section above it; default outlines stay unchanged
- Feature / Subfeature overlap variations (opt-in): Overlap Previous Small / Medium / Large
  pulls each section up over the previous section; default outlines stay unchanged
- Block variations include button styles and Nucleus visibility classes as named picks
- Slider section defaults to Fullwidth (Flushed Content)
- Advanced background controls (size/repeat/position/overlay/min-height) on
  Slider, Showcase, Feature; optional video background (filepicker) on Slider
  and Showcase
- Accessibility baseline (skip link, focus-visible, reduced-motion, video a11y)
- Complex menu overlay / display modes: planned in DevArt Elements (not in this theme)

## Known Limitations

- Gantry Framework is not bundled; sites must install `pkg_gantry5` 5.6.4+ first
- No custom DevArt Widget/Slider/Elements particles in the theme
- Existing site outlines are not auto-migrated; re-apply or copy from default/home after update
  (Gantry keeps each style layout under `custom/config/{styleId}` and does not overwrite it)
- Accessibility baseline: skip link, focus-visible, reduced-motion, decorative
  video a11y (see `docs/accessibility.md`); contrast/overlays checked at content time
- Admin hub does not reimplement Gantry Layout Manager
- Joomla runtime QA must complete before `PROJECT_STATUS.md` verification fields are updated

## Repository Tooling

- Validation and build tooling follows the package manifest rather than a
  product-specific configuration file.
- Build output belongs under `builds/` and must never overwrite an existing
  build.
- The manifests require PHP `8.3.0` as the DevArt minimum.
- Joomla 6 is the current DevArt production series.
