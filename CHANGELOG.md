# Changelog

## v1.5.4 — 2026-12-17 (GitHub only; metadata version 2)

- Add an update check: once a day, Weather Prime asks GitHub for the latest release. When it's newer than the running version, the drop-down shows an "Update available" banner that opens the release page, and a small dot appears on the top-bar pill. Turn it off with **Check for updates** in Preferences → Appearance → Updates
- Add `version-name` to `metadata.json` to carry the release number, since `version` stays pinned at 2

## v1.5.3 — 2026-12-17 (GitHub only; metadata version 2)

- Pin `metadata.json` `version` to 2 for every release from now on, so the GNOME Shell extension updater doesn't replace this build with the older extensions.gnome.org release. Weather Prime is now distributed only from GitHub, because extensions.gnome.org does not accept AI-generated extensions

## v1.5.2 — 2026-11-27 (EGO v9)

- Add GNOME Shell 51 support
- Replace the removed `St.BoxLayout` `vertical` property with `orientation: Clutter.Orientation.VERTICAL` (the extension failed to load on 51 with "No property vertical on StBoxLayout")
- Fix the Map tab on GNOME 51 (its radar grid still used the removed `vertical` property)
- Show cached weather as soon as the menu opens instead of "Fetching weather…" until a tab was clicked
- Fix the drop-down's refresh and settings buttons rendering at mismatched sizes and sitting below the location name (now symbolic theme icons, vertically centred)

## v1.5.1 — 2026-06-20 (EGO v8)

- Add a homepage URL to metadata so extensions.gnome.org links back to the GitHub repo

## v1.5.0 — 2026-06-20 (EGO v7)

- Harden startup and detail-panel reposition against shell-startup races
- Migrate AirNow air quality to the ziplatlong endpoint

## v7 — 2026-06-05

- Add a detail-panel-position setting to pin the drop-down to any screen cell (top/middle/bottom × left/center/right) instead of dropping from the pill
- Align the drop-down's edge with the pill so center/right pills no longer overhang the top bar
- Add a per-day plain-language narrative to the 7-day forecast (NWS, US only, keyless)
- Let pill icons and text scale with the user's theme
- Fix pill icon clipping by switching to px sizes and trimming SVG viewBox padding
- Floor precip sparkline width to avoid 0-width Cogl texture allocation
- Make tides a NOAA-only (US) feature; drop WeatherAPI.com source
- Render tides as detail-grid cells and grow the Astronomy tab to fit
- Refresh the tide line immediately when the tide source changes
- Add opt-in tide line to the Astronomy tab (WeatherAPI.com or NOAA)
- Treat leaving the Map tab as a user pause for the radar loop
- Guard async continuations against teardown; harden sparkline repaint
- Replace emoji weather glyphs with bundled Meteocons SVG icons
- Add hourly precip sparkline + snowfall breakout to Current tab
- Add last-24h precip total to Current tab (multi-model max)
- Add Alerts tab with full NWS alert text
- Performance: reparent indicator on move, trim per-fetch waste
- Move USNO astronomy to its own once-per-calendar-day cadence
- Add keyless USNO solar noon and next new/full moon dates
- Load radar lazily on Map tab view; restyle visual prefs in place
- Cache GeoClue client and skip rendering while menu is closed
- Backfill 7-day wind direction from Open-Meteo for WeatherAPI
- Pause the radar Map loop by default until play is pressed
- Add play/pause control to the radar Map tab
- Animate Map tab radar loop over past + nowcast frames
- Move sun/moon data out of Now tab into a provider-driven Astronomy tab
- Add gusts, dew point, visibility, cloud cover, and sun times to Now tab

## v6 — 2026-05-23

- Show night icon variants after dark
- Default Map-tab external links to radar layers
- Add Medium (1.25×) panel size option

## v5 — 2026-05-20

- Add Weather Map tab with RainViewer radar over Esri imagery
- Add configurable radar overlay refresh interval
- Sync Location prefs entries when GeoClue updates coordinates
- Gate fetch/parse error logs behind a DEBUG flag
- Add OpenWeatherMap as a global air quality source
- Scope WeatherAI.io to astronomy data only
- Backfill 7-day wind direction from Open-Meteo when WeatherAI overlay lacks it
- Add panel size setting with original and large (1.5×) options
- Add wind column to hourly and 7-day forecasts

## v4 — 2026-05-19

- Add WeatherAI.io overlay for 7-day forecast and Astronomy tab
- Add humidity column to hourly and 7-day forecasts
- Wrap long current-conditions descriptions instead of clipping

## v3 — 2026-05-12

- Add hourly precip chance; fix 7-day forecast alignment

## v2 — 2026-05-11

- Replace Ambee with AirNow; add wind/pressure unit settings
- Add light/dark mode toggle and pressure trend indicator
- Add separate weather/pollen fetch intervals
- Add API call frequency setting
- Add tooltips; fix pollen display and weather alerts
