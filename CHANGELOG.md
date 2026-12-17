# Changelog

## 1.0.5 — 2026-12-17

- Replace deprecated `getQuery(true)` with `createQuery()` in administrator `StatusHelper` (GT-01)
- Document that Custom SCSS save requires `core.edit` and is equivalent to trusting site CSS

## 1.0.4 — 2026-12-14

- Relicensed first-party code to GNU GPL version 3 or later (`GPL-3.0-or-later`)
- Ship the full GPL-3.0 license text in the repository, package ZIP, and every inner extension ZIP
- Point update/info/changelog URLs at the renamed GitHub repository `devart-gantrytheme`
- Administrator dashboard: GitHub, JED and Demo hub cards with support note
- Nullable Gantry type in template `includes/gantry.php`; component `joomla.asset.json` version aligned to 1.0.4

## 1.0.3 — 2026-10-25

- Hide empty optional news sections (Maintop*, Mainbottom*, Above, Feature, Below,
  Subfeature, Bottom*) so unused Module Positions leave no frontend padding gap.
- Column collapse for partially filled multi-column rows is unchanged.

## 1.0.2 — 2026-09-15

- Opt-in Feature and Subfeature section variations: Overlap Previous Small / Medium / Large.
- Pulls Feature / Subfeature up over the section above them. Showcase keeps Overlap Slider.

## 1.0.1 — 2026-09-14

- Opt-in Showcase section variations: Overlap Slider Small / Medium / Large.
- Pulls Showcase up over the Slider section above it. Default outlines stay unchanged.

## Template 1.1.0 — 2026-08-04

- Restored generic documentation placeholders for new product bootstrap.
- Added Joomla production-series and workspace awareness to `scripts/validate.php`.
- Added PHP minimum, compatibility targets, and extension checks to validation.
- Added stronger package and extension naming validation.
- Made `scripts/build.php` validation-first with a source integrity guard.
- Preserved the original simple template architecture.

Product change history for bootstrapped repositories begins below this template
section.

## 1.0.0 — 2026-09-07

- First stable public release of DevArt Gantry Theme (`pkg_devartgantrytheme`).
- Site theme `g5_devartgantrytheme` + administrator hub `com_devartgantrytheme`.
- Requires Gantry 5 Framework 5.6.4+ (not bundled).
- Includes production hardening from the 0.9.x line (output escaping, JED naming,
  updateserver, dashboard backgrounds guide).

## 0.9.8 — 2026-09-07

- Dashboard: section backgrounds guide (advanced image on Slider/Showcase/Feature; video on Slider/Showcase only).
- Install script: catch `\Throwable` in preflight/postflight.

## 0.9.7 — 2026-09-07

- Breaking rename: `pkg_devartgantrytheme`, `g5_devartgantrytheme`,
  `com_devartgantrytheme` (was `…gantrytemplate`). Fresh install required.
- Display name: DevArt Gantry Theme (JED reserved-word compliant).
- Added package `<updateservers>` for `joomla-devart-gantrytheme`.
- Added `defined('_JEXEC')` to `includes/theme.php` for JED Checker.

## 0.9.6 — 2026-09-07

- Security: escape module titles and allowlist module/header tags in Gantry chromes.
- Harden section Twig attributes (`|e('html_attr')`, allowed `tag_type` list).
- Catch `\Throwable` in theme bootstrap; hide exception detail when debug is off.
- Remove dead legacy code from system message override.
- Replace Tiger12 branding on install/update screens with DevArt; escape Twig output.
- Warn on install if `custom/scss/custom.scss` cannot be written.

## 0.9.5 — 2026-09-07

- Fixed Custom SCSS open link: avoid admin Route/Itemid rewrite to Dashboard; use direct view=customscss URL.

## 0.9.4 — 2026-09-07

- Fixed Custom SCSS editor: dedicated `view=customscss` (layout=custom redirected to dashboard).
- Tools hubs: Gantry 5 Docs (https://docs.gantry.org/) and Gantry 5 GitHub (https://github.com/gantry/gantry5).

## 0.9.3 — 2026-09-07

- Tools intro: removed "more entries can be added later" wording.
- Admin headers: do not upscale images past intrinsic size (width:auto; max-width:100%).

## 0.9.2 — 2026-09-07

- Admin dashboard: hub cards (Site Template Styles / Tools / Open Gantry),
  secondary Templates button to the Gantry styles submenu; removed status cards
  and Place Modules block.
- Tools is now a hub; Custom SCSS opens via `layout=custom`.
- Templates/Tools headers (`devartgantry-templates.webp`, `devartgantry-tools.webp`).
- Footer on Dashboard/Templates/Tools: Kostas Stathopoulos - DevArt.
- Active submenu highlight: DevArt green `hsl(145.84 82.9% 36.32%)`.

## 0.9.1 — 2026-09-07

- Administrator dashboard: DevArt branded header image
  (`media/images/devart-dashboard.jpg`), matching other DevArt apps.

## 0.9.0 — 2026-09-07

- Accessibility baseline (theme-owned, update-safe):
  skip-to-content link, stronger focus-visible outlines, prefers-reduced-motion
  (hides decorative section videos), decorative video `aria-hidden`, offcanvas
  toggle accessible name.
- Docs: `docs/accessibility.md` — contrast/overlays remain a content-time check.
- Requires Gantry Recompile CSS after update.

## 0.8.2 — 2026-09-07

- Fixed Background Video filepicker button icon (use `fa-file-video`; Gantry
  already prefixes `far`).
- Default Branding particle text: Powered by Stathopoulos - DevArt
  (link to https://www.devart.gr/).

## 0.8.1 — 2026-09-07

- Background Video on Slider/Showcase uses Gantry filepicker (browse media /
  paste URL) instead of a plain text field. Filter: mp4, webm, ogg.

## 0.8.0 — 2026-09-07

- Advanced section background controls on Slider, Showcase, and Feature (Styles):
  image size (cover/contain/auto/stretch), repeat, position, attachment,
  overlay mode (color over media vs media only), overlay opacity, min-height
  (content vs viewport bands).
- Optional muted looping video background URL on Slider and Showcase only
  (theme `engine` section override). Background image used as poster when set.
- Other sections keep the previous simple image + fixed cover/overlay behaviour.
- Requires Gantry Recompile CSS after update.

## 0.7.3 — 2026-09-07

- Section Variations: Small/Medium/Large/XLarge padding (all + vertical),
  Small/Medium/Large margin (all + vertical).
- Section Layout helpers: Center Content, Narrow Content, Wide Content.
- Requires Gantry Recompile CSS after update.

## 0.7.2 — 2026-09-07

- Fixed section Effects visibility: stronger shadows, floating Large Drop Shadow /
  Rounded / Soft Border insets, simpler `.g-section-*` selectors (full-bleed bands
  previously looked unchanged). Requires Gantry Recompile CSS after update.

## 0.7.1 — 2026-09-07

- Section Variations → Effects: Drop Shadow, Large Drop Shadow, Rounded, Soft Border
  apply to the whole section (e.g. Showcase), not only inner blocks.

## 0.7.0 — 2026-09-07

- Dashboard showcase for companion DevArt apps (Elements first with every element type,
  then Widgets, Slider, News, RSS), install status, and deep-links.
- Clarified stack: basic Gantry particles + Module Instance for DevArt modules.

## 0.6.5 — 2026-09-07

- On update, remove obsolete theme Menu particle overrides left by 0.6.2–0.6.3
  (`particles/menu.yaml`, `particles/menu.html.twig`) so nucleus Menu is used again.

## 0.6.4 — 2026-09-07

- Removed Menu particle Overlay override (reverts to nucleus Menu).
- Complex menu display modes deferred to DevArt Elements (next session).

## 0.6.3 — 2026-09-07

- Fixed Menu Overlay: no longer `position: absolute` when the menu is alone in a section
  (was disappearing in Navigation). Overlay activates only with sibling content in the same section.

## 0.6.2 — 2026-09-07

- Removed section variation "Header Overlays This" (wrong place; could be misapplied).
- Menu particle: Overlay + Overlay Light Text options — place Menu in Slider (or any hero
  section) above a module and enable Overlay on the particle.
- Section variations remain for spacing / inverse / visibility only.

## 0.6.1 — 2026-09-07

- Slider section default layout is Fullwidth (Flushed Content) (`boxed: 2`), not boxed.
- Replaced "Overlay on Slider" (wrong place: Header/Nav) with **Header Overlays This** on the hero section (typically Slider).
- Strengthened `#g-slider` full-bleed CSS so flushed content can span the viewport.

## 0.6.0 — 2026-09-07

- Added section variations (opt-in): Overlay on Slider, spacing, light/dark text, visibility.
- Expanded block variations: button styles (Accent 1/2, Outline), visibility, inverse text, more spacing.
- Default outlines unchanged — no overlay until the user selects a named variation.
- Nucleus visibility classes (`hidden-phone`, etc.) selectable from Variations dropdowns.

## 0.5.4 — 2026-09-06

- Fixed Logo particle default: ship Gantry logo image path and visible img CSS (was text-only).

## 0.5.3 — 2026-09-06

- Added optional Background Image (imagepicker) to section Styles, JL/Brighton-style cover + color overlay.

## 0.5.2 — 2026-09-06

- Multi-column bands (Maintop1/3, Mainbottom1, Footer2) now use nested section columns like Main.

## 0.5.1 — 2026-09-06

- Added full-bleed `slider` section/position after Navigation (no default margins/paddings).

## 0.5.0 — 2026-09-06

- Expanded news-oriented layout positions while keeping existing ones.
- Added Over Navigation, Maintop 1–3, Mainbottom 1–2, Bottom 2, Footer 2.
- Default/home outlines use Main + Sidebar from the start.
- Moved Utility above Footer 2; Copyright section holds copyright + branding particles.
- Empty multi-column Module Position blocks collapse so used columns take full width.
- Declared all module positions in `templateDetails.xml` for Module Manager.

## 0.4.0 — 2026-09-06

- Documented the recommended placement flow: Joomla module → Gantry Module Instance.
- Added Dashboard and Tools deep-links to create/filter Widget, Slider, and Elements modules.
- No custom theme particles; keeps modules as the single render entry point.

## 0.3.0 — 2026-09-06

- Added administrator component `com_devartgantrytheme` with DevArt Gantry menu.
- Dashboard / Templates / Tools views with Gantry deep-links.
- Tools editor for update-safe `custom/scss/custom.scss` (CSRF + ACL).

## 0.2.0 — 2026-09-06

- Added DevArt color theme presets (teal, blue, green, red, orange, yellow, gray, dark).
- Added layout sections and module positions: top, showcase, above, feature, below, subfeature, bottom, utility.
- Added Page Settings → Assets blueprint for custom CSS/JS links.
- Create `custom/scss/custom.scss` on install/update when missing (update-safe).
- Expanded section style controls in Gantry admin.

## 0.1.0 — 2026-09-06

- Bootstrapped `pkg_devartgantrytheme` with site template `g5_devartgantrytheme`.
- Forked official Gantry 5 Hydrogen 5.6.4 into a minimal DevArt theme.
- Removed demo sample particle, legacy Beez/Protostar layouts, demo device images, and legacy font formats.
- Extended validate/build tooling to support Joomla `type="template"` packages.
- Declared Gantry 5.6+ as an external runtime dependency (not packaged).

Verification status belongs in `PROJECT_STATUS.md` and must record only
confirmed Joomla testing.
