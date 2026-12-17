# Weather Prime

A clean, feature-rich weather extension for GNOME Shell 50 and 51.

## Features

- **Current conditions** — temperature, feels-like, humidity, wind speed/direction, gusts, dew point, visibility, cloud cover, and barometric pressure with trend indicator (↑ → ↓); last-24h precipitation total with an hour-by-hour sparkline, plus a separate snowfall depth line when it's snowing
- **Hourly forecast** — 12-hour outlook with weather icon, temperature, precipitation chance, humidity, and wind
- **7-day forecast** — daily high/low temperatures, weather icon, precipitation chance, humidity, and wind, plus a per-day plain-language narrative for US locations (NWS, keyless; falls back to the provider's short condition label elsewhere)
- **Air quality** — three sources with automatic fallback:
  - **AirNow** — US EPA AQI (0–500) per pollutant, when a monitoring station is within ~25 mi
  - **OpenWeatherMap** — global 1–5 AQI plus concentrations for all 8 pollutants
  - **Open-Meteo** — PM 2.5 / PM 10, no key required
- **Astronomy tab** — sunrise/sunset, moonrise/moonset, moon phase and illumination, solar noon, and the dates of the next new and full moon — all keyless via USNO and your chosen weather provider; an optional free WeatherAI.io key adds richer moon data; optional tide line (NOAA, US only, keyless) shows today's high/low tide times
- **Weather Map** — animated RainViewer radar (past frames + nowcast) over Esri World Imagery with play/pause control; click to open a fully interactive map on Windy, Zoom Earth, Ventusky, RainViewer, Weather.com, Wunderground, or NWS Radar
- **Weather alerts** — active NWS alerts with full alert text (US only, no key required)
- **Dark and light mode** — auto-follows system theme or can be set manually
- **Flexible units** — Fahrenheit/Celsius, mph/km/h/m/s, hPa/inHg/mmHg
- **Panel position and size** — place the pill on the left, center, or right of the top bar; choose original, medium (1.25×), or large (1.5×) drop-down panel; optionally pin the drop-down to any corner, edge, or center of the screen instead of letting it hang from the pill
- **Two weather providers** — Open-Meteo (free, no key) or WeatherAPI.com (free key required)
- **Auto or manual location** — uses GeoClue2 for automatic detection (Preferences updates live when the location changes), or set any city manually

## Requirements

- GNOME Shell 50 or 51
- Fedora 44 or 45 (or any distro running GNOME 50 or 51)

## Installation

Weather Prime is distributed from GitHub only. It is not available on extensions.gnome.org, which does not accept AI-generated extensions.

### From a GitHub release (recommended)

1. Download the zip for the [latest release](https://github.com/catalyx-prime/weather-prime/releases/latest). Set `VERSION` to that release's tag (for example `v1.5.3`):
   ```bash
   VERSION=vX.Y.Z
   curl -LO "https://github.com/catalyx-prime/weather-prime/releases/download/${VERSION}/weather-prime-${VERSION}.zip"
   ```
2. Install it and compile its settings schema, in the same terminal:
   ```bash
   gnome-extensions install --force "weather-prime-${VERSION}.zip"
   glib-compile-schemas ~/.local/share/gnome-shell/extensions/weather-prime@weather-prime/schemas/
   ```
3. Log out and back in. On Wayland this is the only way to load a new or updated extension.
4. Enable it:
   ```bash
   gnome-extensions enable weather-prime@weather-prime
   ```

To update, repeat steps 1–3 with the newer release. Updates are not automatic, since GNOME's built-in updater only checks extensions.gnome.org.

### From source
```bash
git clone https://github.com/catalyx-prime/weather-prime.git
cd weather-prime
mkdir -p ~/.local/share/gnome-shell/extensions/weather-prime@weather-prime
cp extension.js stylesheet.css metadata.json prefs.js \
   ~/.local/share/gnome-shell/extensions/weather-prime@weather-prime/
cp -r schemas icons ~/.local/share/gnome-shell/extensions/weather-prime@weather-prime/
glib-compile-schemas ~/.local/share/gnome-shell/extensions/weather-prime@weather-prime/schemas/
gnome-extensions enable weather-prime@weather-prime
```

## Configuration

Open **Preferences** via the ⚙ button in the weather panel or through GNOME Extensions.

### Location

* **Auto** — detects your location via GeoClue2 (requires location services enabled)
* **Manual** — search by city name or enter latitude/longitude directly

### Weather API

| Provider | Cost | Key Required |
| :---- | :---- | :---- |
| Open-Meteo | Free | No |
| WeatherAPI.com | Free tier available | Yes — register at weatherapi.com |

### Astronomy

The Astronomy tab works out of the box — no key required. Sun times come from your active weather provider, and solar noon + next new/full moon dates come from the keyless USNO API (refreshed once per calendar day).

* **WeatherAI.io** — optional free key adds richer moon data (moonrise/moonset, phase, illumination) when using Open-Meteo as the weather provider
* **Tides** — optional NOAA tide line (US coastal locations only, keyless); set `tide-source` to `noaa` in Preferences to enable it

### Air Quality

| Source | Coverage | Key Required | Notes |
| :---- | :---- | :---- | :---- |
| Open-Meteo | Global | No | Basic PM 2.5 and PM 10; default fallback |
| AirNow | US | Yes — airnowapi.org | Full EPA AQI 0–500 with per-pollutant breakdown; needs a monitoring station within ~25 mi |
| OpenWeatherMap | Global | Yes — openweathermap.org | Coarser 1–5 AQI but always returns all 8 pollutant concentrations |

The **Air quality source** dropdown chooses which provider runs when its key is configured. **Automatic** prefers AirNow, then OpenWeatherMap, then Open-Meteo.

### Appearance

* **Color scheme** — Auto (follows system), Dark, or Light
* **Panel position** — Left, Center, or Right
* **Panel size** — Original, Medium (1.25×), or Large (1.5×)
* **Detail panel position** — Default (drops down from the pill) or pinned to a fixed screen location (top/middle/bottom × left/center/right)
* **Map tab destination** — pick which external site (Windy, Zoom Earth, Ventusky, RainViewer, Weather.com, Wunderground, or NWS Radar) opens when you click the Map tab

### API Call Frequency

Each data source has its own refresh interval:

* **Weather** — current conditions, hourly, 7-day, alerts
* **Air quality** — whichever air-quality source is active
* **Radar overlay** — RainViewer tiles for the Map tab (10-minute minimum — that's RainViewer's own publish cadence)

### Units

* **Temperature** — Fahrenheit or Celsius
* **Wind speed** — mph, km/h, or m/s
* **Pressure** — hPa, inHg, or mmHg

## Data Sources

* Open-Meteo — weather forecasts, PM 2.5 / PM 10, and last-24h precipitation
* WeatherAPI.com — alternative weather provider
* WeatherAI.io — optional moon detail overlay for the Astronomy tab
* AirNow / US EPA — US air quality index
* OpenWeatherMap — global air pollution (1–5 AQI + 8 pollutants)
* USNO — keyless solar noon and next new/full moon dates (once per calendar day)
* NOAA CO-OPS — keyless US tide predictions (opt-in; coastal locations only)
* RainViewer — animated precipitation radar tiles for the Map tab
* Esri World Imagery — satellite base layer under the radar
* NWS / weather.gov — US weather alerts and the plain-language daily forecast narrative
* Open-Meteo Geocoding — city search
* Nominatim / OpenStreetMap — reverse geocoding
