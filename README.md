# Endfield AIC Grid

[简体中文](README.zh-CN.md) · [Download v4.2.1](https://github.com/congyoubanmian/endfield-aic-grid/releases/tag/v4.2.1) · [SCADA Plugin](https://github.com/congyoubanmian/endfield-aic-scada) · [Avatar Pack](https://github.com/congyoubanmian/endfield-aic-avatars) · [Telemetry Card](https://github.com/congyoubanmian/endfield-aic-telemetry)

An unofficial Kettu theme inspired by the power network and landscapes of *Arknights: Endfield*. A task in progress sends a carrier along the composer rail. A pending permission stops the flow and lights the gate.

![Wuling in light mode](assets/preview.png)

## Get started

Download the desktop ZIP from Releases and import it in Kettu's theme picker. On a paired Android device, let the desktop host share the theme. For a direct Android import, use the mobile ZIP. It omits the desktop components.

Open **Sector & Presets** and choose **Set · Wuling** to try the look above. Choosing a regular scene restores the separate accent, geometry and indicator choices. **Thread Blueprint → Plain** hides the thread pattern and composer trim while keeping the landscape.

| Preset | Accent | Geometry | Desktop signal |
| --- | --- | --- | --- |
| Valley IV | Engineering yellow | Cut corners | Power relay |
| Wuling | Xiranite cyan | Soft corners | Water and resonance rings |
| Wuling Industrial III | Purification teal | Soft corners | Multi-port conduits |
| Dijiang | Orbital blue | Precision corners | Orbital scan |

## Endfield AIC Ecosystem for Kettu

Pair this theme with the companion plugin and Bot avatar pack for the complete Talos-II command center experience:

| Extension | Kind | Highlights |
| --- | --- | --- |
| **[Endfield AIC Grid](https://github.com/congyoubanmian/endfield-aic-grid)** | Theme (`v4.2.1`) | 73/73 Kettu 0.2.0 native component slots, 8 20fps animated Talos-II panoramas + immersive thread horizon, fast 5.1 MB bundle *(this repo)* |
| **[Endfield AIC Grid SCADA](https://github.com/congyoubanmian/endfield-aic-scada)** | Plugin (`v1.1.0`) | Live `kW` power-grid SCADA console, configurable limits, 24h token tide, stale-turn & budget alerts |
| **[Endfield AIC Operators & Facilities](https://github.com/congyoubanmian/endfield-aic-avatars)** | Avatar Pack (`v2.0.0`) | 20 Talos-II Bot avatars with 60fps native Rigs × 5 live states |
| **[Endfield AIC Grid Telemetry](https://github.com/congyoubanmian/endfield-aic-telemetry)** | Reply Card (`v1.1.0`) | Interactive Talos-II segmented power-grid telemetry reply card with capacity guardrail, sorting & drill-down |

## Fast-Install & Asset Optimization v4.2.1

- **2.8× smaller package (`14.4 MB → 5.1 MB`) with zero quality loss**: Converts all 8 mobile sector backgrounds (`1080×880` RGBA) to crisp WebP (`q=88`) and optimizes both theme covers, making Kettu Marketplace downloads and updates dramatically faster.
- **37 files of future headroom (`499 → 463 / 500`) while keeping 73/73 full coverage**: Removes duplicate `layout-{left,right}` UI icons, migrates 16 toolbar action icons (`arrow-*`, `copy`, `plus`, `more-*`, `refresh`, `pin*`, `play`, `pause`, `attachment`, `help`, `info`) into the dynamic `currentColor` ink-mask system (auto-tinting on hover/active/light/dark), and consolidates redundant folder/file aliases while keeping 100% of all extension mappings intact.

## Kettu 0.2.0 Full 73/73 Coverage Edition v4.2.0

- **73 / 73 Kettu 0.2.0 native component slots — 100% full coverage (`499 / 500` files)**: Adds Endfield industrial designs for all 3 new Kettu 0.2.0 sidebar slots:
  - `sidebar.bot`: Operator roster row preserving unclipped 60fps Rig Bot Avatar Pack outer rings & badges, left active signal rail, monospace host/chat fold pills, and attention-framed needs-you alert trigger.
  - `sidebar.session`: Dispatch session row with signal active rail, cyan split-pane indicator, tabular timestamps, and monospace folder/draft/host tags.
  - `sidebar.task`: Workflow task row with progress ring, tabular `at/total` step fraction pills, and industrial action controls.
- **Kettu 0.2.0 component enhancements**: Adds quick Settings trigger button (`k-action="settings"`) to `bots.profile` and per-button icon slot (`<k-part name="{button.id}" />`) to `window.toast`.

## Immersive Panorama Fix v4.1.1

- **Fixes desktop full-window panorama clipping**: Moves the 1600×900 20fps animated Talos-II panorama from `.ui-as-app::before` (which collided with Kettu's fixed `width: var(--side-col); height: var(--title-row)` window drag strip) to Kettu's native full-window background container `.kettu-theme-bg[data-theme-bg-region="window"]::before`, restoring full-bleed animated scenery on New Chat / Home without interfering with window dragging.
- **Immersive active-thread horizon**: Gently reveals an 18% light / 22% dark masked glimpse of the active sector's animated panorama at the lower edge of active chat threads while keeping the reading area crisp and automatically disabling in **Plain** blueprint mode or `prefers-reduced-transparency`.

## Fluid Panorama & Component Polish v4.1.0

- **2× smoother live Talos-II panoramas (20fps × 60-frame seamless loops)**: Doubles the frame rate of all 8 desktop panoramas (Valley IV, Wuling, Industrial Phase III, Dijiang × day/night) with smoother dual-ripple Xiranite waves, sweeping orbital beams, and drifting canyon mist while keeping 0 extra files (`493 / 500`) and full GPU hardware decoding.
- **Full audit & polish across v4.0.0's 14 new native components**:
  - Fixes `ui.button` where `[aria-expanded="true"]` / `[aria-pressed="true"]` could wash out `primary`/`danger` button contrast, and adds dedicated pressed highlights.
  - Fixes `menu.account` primary action hover/focus contrast and chamfer-safe inset focus ring.
  - Tightens `composer.tools` popup-open selectors and preserves full-access danger badge contrast on hover.
  - Refines `ui.avatar` Bot frame to preserve full outer status rings and badges from the companion **Endfield AIC Operators & Facilities** 5-state Bot Avatar Pack without corner clipping.
  - Adds invalid-state focus rings and `prefers-reduced-motion` guards to `ui.input` and `settings.item`.

## Live Talos-II & 70/70 Full Coverage Edition v4.0.0

- **70 / 70 Kettu native component slots — 100% coverage**: Completes the final 14 native components (`composer.tools`, `tasks.card`, `browser.bar`, `settings.frame`, `settings.row`, `settings.item`, `menu.account`, `sidebar.account`, `sidebar.pages`, `ui.button`, `ui.input`, `ui.avatar`, `window.actions`, `panel.launcher`), leaving zero unstyled system widgets across the entire Kettu desktop app while staying inside the 500-file Marketplace ceiling (`493 / 500`).
- **8 seamless looping live atmospheric panoramas (1600×900 @ 10fps delta-compressed animated WebP)**: Upgrades all 4 regions × day/night into living Talos-II vistas — pulsing pylon aviation beacons & drifting canyon mist (Valley IV), expanding cyan Xiranite water resonance rings (Wuling), glowing purification vats & mist (Industrial III), and sweeping orbital-blue docking beacons & telemetry arcs (Dijiang) — in just 1.49 MB total with hardware decoding.
- **AAA sidebar vertical artworks & 4 isometric holographic empty-state emblems**: Replaces the legacy 1 KB wireframe sidebar SVGs and empty-state SVGs with full-detail feathered concept-art verticals and custom Swiss-industrial isometric hardware illustrations (`Protocol Anchor Core`, `80m Orbital Relay`, `AIC Telemetry Module`, `Dijiang Field Terminal`) for both light and dark modes.

## Protocol Core Cinematic Edition v3.0.0 (56 Native Components + 8 AAA Concept-Art Vistas + Studio Audio + Zero-Jank GPU)

- **8 AAA panoramic *Arknights: Endfield* concept-art landscapes (Desktop 1080p feathered WebP + Mobile HD PNG)**: Bespoke daylight and nocturnal illustrations for **Valley IV**, **Wuling City**, **Wuling Industrial Phase III**, and **Dijiang Orbital Carrier**, smoothly feathered into each theme sky so foreground conversation text stays razor-sharp while the lower horizon & New Session view feel like an official AAA game client.
- **Studio-mastered 48 kHz stereo audio & 30fps holographic WebP badges**: Replaces simple beeps with acoustic-modeled stereo WAV soundscapes (`done`, `approval`, `bot`, `subtask`, `error`) and supersampled 64×64 @ 30fps holographic WebP running badges (`pylon`, `conduit`, `xiranite`, `core`, `alert`) — zero extra file slots, hardware-decoded on GPU.
- **32 new native desktop components (56 / 70 Kettu slots themed)**:
  - **Global industrial instruments**: `ui.ring` (12-notch calibrated Originium power dial), `ui.bar` (micro-segmented AIC energy cell bar with GPU scan pulse), `ui.spinner` (dual counter-rotating Originium diamond core), `ui.switch` (recessed I/O mechanical rocker breaker), `ui.checkbox` (chamfered protocol latch), `ui.badge` (tabular tactical tag), and `ui.segmented` (recessed mechanical selector).
  - **Complete composer & thread loop**: `composer.queue` (numbered Depot Bus freight pods), `composer.model` (instrument console readout), `composer.notice` (hazard-trimmed telemetry banners), `thread.footer` (monospaced receipt bar), and `thread.latest` (chamfered Talos-II return beacon).
  - **Dijiang Command Deck, Settings, Menus, Artifacts, Routines, Market & System Tray**: `bots.profile`, `bots.task`, `board.card`, `tray.widget`, `sidebar.host`, `sidebar.project`, `menu.frame`, `menu.item`, `popover.frame`, `tooltip.frame`, `artifacts.card`, `artifacts.bar`, `market.card`, `routines.card`, `plugins.item`, `settings.header`, `settings.group`, `settings.nav`, `panel.tab`, and `search.result`.
- **Zero-jank GPU-composited performance overhaul**:
  - Eliminated 60fps CPU layout & paint thrashing across the entire theme: conveyor belt carriers (`ef-belt-run` / `ef-calm-belt`) run strictly on the GPU compositor via `transform: translate3d` using Kettu's native `ui-as-main` / `kettu-queue` containers; converted all infinite/event animations (`ef-bus-flow`, `ef-feed`, `ef-current`, `ef-cable-march`, `ef-done`, `ef-press`, `ef-lock`, `ef-protocol-online`) to pure GPU `transform` + `opacity`.
  - Isolated panoramic backdrops & tower beacons with `contain: strict`, added `contain: layout style` on static cards, removed the universal `:root:root *` scrollbar selector, and added Japanese (`ja`) & Traditional Chinese (`zh-TW`) localization.

## New session hero alignment fix in v2.8.3

- Fixes `thread.empty` (`AIC / GRID` wordmark and greeting) collapsing to `0px` centered width under `container-type: inline-size` inside `.ui-as-start` by giving `:scope` explicit `align-self: stretch; width: 100%; max-width: 672px; margin: 0 auto;`, aligning flush with the composer and keeping greetings on a normal horizontal line.
- Scales the `AIC / GRID` wordmark with container inline width (`clamp(42px, 14cqi, 104px)`) so narrow split panes stay cleanly proportioned, and extends the `theme.css` selector to match `[data-kc='thread.empty']`.

## Layout, dialog & component contract fixes in v2.8.2

- Fixes `dialog.frame` root positioning (`position: relative; overflow: hidden;`) that broke Kettu's fixed centered dialogs such as the expanded Connection Topology sheet.
- Removes `container-type: inline-size` from `.ui-ccc` (switching carrier belt animations to percentage `left` offsets) so `position: fixed` popups are never trapped inside the composer while an agent is running.
- Cleans up `.topo-node` styling to use `--topo-ring` instead of destructive `!important` borders, clip-paths, and inset shadows, restoring native pill geometry, hover, focus, and selected rings.
- Completes missing native component slots (`error`/`help`/`buttons` in `usage.limits`, `plugins` in `composer.foot`), adds inset `:focus-visible` rings for chamfered buttons and crisp inset breaker styling, removes unnecessary `overflow: hidden` on approval cards, and adds `min-width: 0` to `usage.totals`.

## Light-mode polish & full contrast sweep in v2.8.1

- Fixes a CSS specificity conflict where permission card primary actions (`.ui-prc__btn--primary`) picked up the secondary control background, leaving light text on a light button.
- Removes the center double-tick artifact on permission card hazard headers, aligns bot/question card primary buttons and primary hover feedback across tactical and Paper modes, brings `Set · Wuling Industrial III` light primary gradients and `tray-warn-ink` above WCAG AA, and makes `composer.send` queue/continue glyphs adapt cleanly via `--on-fill`.

## Complete Edition v2.8.0

- **100% Kettu 0.1.111 color coverage (270 tokens)**: Adds Endfield AIC blueprint palettes for Mermaid/SVG diagrams (`diagram-*`), diff views, terminal search matches, bot avatars, 8-color project icons, artifact kinds, live panes, and Ultra prompts.
- **4 new native desktop components (24 pairs total)**: Adds `composer.send` (industrial thrust / emergency breaker key), `thread.code` (Originium 3-LED firmware header with wrap/copy tags), `thread.user` (commander dispatch bubble), and `ui.steps` (AIC segmented cell rail).
- **Complete dark chamfered icons (40 overrides)**: Finishes dark-mode plate overrides for the remaining 17 technical icons (`cpu`, `chip`, `brain`, `robot`, `database`, `package`, `plug`, etc.).
- **Leaner & faster across desktop and mobile**: Deduplicates 92 shadowed UI icons into direct `ink/` mappings and removes 6 dead assets (~100 files saved, well under the 500-file Marketplace ceiling), losslessly shrinks the 6 phone scenery PNGs by 66% (-827 KB), adds standalone **Wuling Industrial III** scenery so it pairs freely with **Paper & Ink Flat**, activates animated `alert.webp` in active motion mode, fixes Android WCAG AA contrast on dark **Blight Crimson**, and completes `:focus-visible` and `prefers-reduced-motion` guards across components.

## Release consistency in v2.7.1

The Marketplace and install archives now share the same light and dark covers with the v2.7.1 version label. Narrow layouts, visible focus and touch targets have been reviewed, with the same eight top-level options. Common desktop mappings now cover search, send, add, attachment, copy, direction and playback controls; Android continues to use the client's native icons.

## Low-frequency inspection in v2.7

Low Frequency now uses still indicators, a static bus and a dim 12-second carrier while stopping continuous bus motion. Still mode continues to disable all theme animations. No additional top-level option is added.

## Paper & Ink variant in v2.6

Version 2.6.1 fixes the New session title's shrinking width so the greeting stays on a normal horizontal line and the wordmark remains left-aligned at narrow sizes. Version 2.6.2 aligns `composer-radius` with every sector preset, making the composer body, writing area and queue cards square in Paper mode.

- **Paper & Ink Flat**: choose it under Chassis Geometry to remove chamfers, material gradients and metallic highlights.
- **Paper Contours**: choose the contour pattern under Thread Blueprint for original survey curves. Desktop upgrades to SVG; Android uses tiled PNG artwork.
- **AIC / GRID wordmark**: the New session heading combines solid AIC with outlined GRID while keeping Kettu's original greeting.
- **Yellow discipline**: in light mode, yellow primarily fills buttons and selections, while focus and the current position use ink.

Design research references [mcode-endfield-skin](https://github.com/RoderickEzreal/mcode-endfield-skin) and [dsh-skin-endfield](https://github.com/Alooshy0827/dsh-skin-endfield). The contours, wordmark and component implementation in this package are original to this theme.

## Command center and Wuling Industrial III in v2.5

- **Wuling Industrial III**: original vector scenery with multi-port pipes, purification equipment, an environmental terminal and a reaction pool, plus phone artwork and composer trim.
- **Command center**: request cards become work tickets, activity counts show real pending items and inbox cards share the industrial material layer.
- **Plans and working phases**: plan chips use actual progress and state colors; the working line distinguishes thinking, tools, writing, waiting and silence.
- **Environmental telemetry**: the composer footer can show real token speed, cache countdown, cache hit rate, context use, plan limits and account states.

Kettu versions without the new components use their native interface as a fallback. Android can import the new preset colors, bitmap scenery and trim.

## Materials and typography in v2.4

- **Swiss grid typography**: section labels, technical tags and usage figures share a measured grid with tabular numerals.
- **Industrial materials**: lightweight enamel cards and metallic control highlights add depth without new bitmap assets.
- **Mechanical controls**: primary actions, switches, sliders, notifications and focus rings share consistent tactile feedback.
- **Cross-client fallback**: desktop renders the full material layer; Android keeps native colors, radii, landscapes and composer trim.

## Production dispatch in v2.3

- **Production blueprint**: plan steps, protocol reasoning, tool stations and change manifests share one route language driven by actual states.
- **Cache return flow**: input, cache reads, cache writes and output connect around the protocol core. Route strength follows real token shares; context compaction becomes blueprint archiving.
- **Parallel agent grid**: each subagent connects to a continuous bus through its own branch, with running, waiting, done, failed and stopped states.
- **Sector operations**: Valley IV uses power rails, Wuling uses circular water-network nodes and Dijiang uses intermittent telemetry tracks.

State decorations do not report synthetic progress, actual power or token throughput. **Grid Motion** offers full power, low frequency and still modes; still mode retains complete static routes.

## Desktop and Android

The desktop theme includes 20 component templates for reasoning effort, conversation steps, subagents, change summaries, usage, the overview, dialogs and notifications. The file tree has custom file and folder icons. Code syntax, density and motion are separate choices.

Android uses the native Kettu controls with matching colors, landscapes and composer trim. Subagent and session states use the theme's semantic colors. Desktop CSS effects and custom HTML components are desktop only. The cover illustrations show a sample layout. Effort labels and power figures are decorative and do not measure energy consumption.

![Wuling in dark mode](assets/preview-dark.png)

## Credits and license

Created by **Endfield AIC Community**. The theme code, custom illustrations, icons, indicator animations and synthesized notification sounds are distributed under the MIT license reproduced below. The bundled Chakra Petch fonts are copyright 2018 The Chakra Petch Project Authors and licensed under the SIL Open Font License 1.1. The full font license is included in `theme.css`.

This is an independent fan project. It is not affiliated with or endorsed by Kettu or the [game's publisher](https://endfield.hypergryph.com/). Game names and trademarks belong to their respective owners.

MIT License

Copyright (c) 2026 Endfield AIC Community

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
