# open.uas.wx

**Drone & UAS flight weather, at a glance.** A mobile-first, installable Progressive Web App for deciding whether it is a good time to fly—then checking the wind, gusts, temperature, cloud ceiling, visibility, space weather, and GPS satellite geometry at the exact altitude and hour you care about.

[**Launch the live app →**](https://peppie-git-za.github.io/open.uas.wx/) · [Report an issue](https://github.com/peppie-git-za/open.uas.wx/issues)

- **No account, no API keys, no backend.** Everything runs in your browser and pulls directly from public weather, space-weather, and mapping APIs.
- **Built for the field.** Responsive mobile dashboard with a desktop layout for bigger screens, installable as a PWA, with Dark, Ultra Dark (night ops), and Light themes.
- **Your limits, your call.** Configurable flight thresholds drive the Good To Fly banner and colour-coded forecast cells.

![open.uas.wx desktop dashboard showing conditions tiles, hourly forecast, altitude wind profile, map, and wind compass](docs/screenshots/desktop-dashboard.jpg)

---

## What It Does

### Layout, top bar & navigation
- **Mobile:** a bottom tab bar switches between **Conditions**, **Forecast**, **Altitudes**, **Compass**, **Map Pin**, and **Settings**.
- **Desktop:** the same views form a dashboard — a full-width Conditions row and Forecast table beside the Altitude wind profile and the Map / Compass column. **Thresholds** opens Settings from the top bar.
- **Top bar controls:** **Day / Whole Day** toggle (defaults to daytime 06:00–20:00), **°C / °F** units toggle, **weather model selector** (Auto, ECMWF, GFS, ICON), **Thresholds** (desktop), **GitHub repo link**, and **Refresh**.
- **Location row:** search by place name or `lat, lon`, use the **GPS** button for your current position, or tap the **star** to save/rename/remove a favourite. A source/live indicator and coordinates sit underneath.
- **Bottom bar:** a 24-hour **timeline scrubber** shaded by flyability, a **reset-to-now** button, and **seven day pills** with a weather icon (next to the day name) and a temperature-linked colour (blue → green → amber → red by daytime high).

### Conditions overview
The mobile landing tab (and full-width row on desktop) answers "can I fly this hour?" with a **Good To Fly / Not Good To Fly** banner and 12 tiles:

| Tile | What it tells you |
| :--- | :--- |
| **Weather** | Day/night-aware weather symbol from the WMO weather code |
| **Sun** | Local sunrise and sunset times for the selected day |
| **Temperature** | Surface temperature with a **Dew Point** sub-line |
| **Wind / Gusts** | Wind and gust speed at your selected forecast altitude |
| **Wind Dir.** | Arrow pointing the direction the wind is blowing **to** |
| **Precip Prob** | Probability of precipitation (%) |
| **Cloud Cover** | Total cloud cover (%) with an estimated **cloud ceiling** sub-line |
| **Visibility** | Surface visibility in km (or miles) |
| **Visible Sats** | GPS satellites above 5° elevation at the selected hour |
| **Kp** | Planetary K-index geomagnetic activity |
| **Sats Locked** | GPS satellites above 10° elevation (typical receiver lock mask) |

Threshold-driven tiles turn **green** when within your limits, **amber** when approaching one (for example wind/gust within 20% of the limit, temperature within 3°C, precipitation probability within 15 points, or visibility within 20%), and **red** when outside. The Weather and Sun tiles are informational, and the Wind Dir. tile is always green. The satellite tiles use fixed quality colours (Visible Sats: green ≥ 8, amber ≥ 5; Sats Locked: green ≥ 7, amber ≥ 4). Hovering the banner shows which threshold groups are failing. A red alert row appears above the banner when the US National Weather Service reports active alerts for the point (US locations only).

The **Cloud Cover** tile estimates the ceiling above ground level. Open-Meteo supplies cloud fraction per band (low, mid, high) rather than measured cloud bases, so `open.uas.wx` uses the base of the lowest broken/overcast band (≥ 50% cover):

- **Low cloud band** → lifting-condensation-level approximation, `125 m × (temperature − dew point)`, capped at 3,000 m.
- **Mid band** → 3,000 m floor; **high band** → 8,000 m floor.
- **No band at ≥ 50% cover** → `Ceiling: none`.

The value is prefixed with `~` and is an estimate, not a ceilometer reading. When a ceiling exists and falls below your **Min Cloud Ceiling** threshold, the tile turns red and the hour fails the Good To Fly check.

### Hourly forecast (7 days)
- Scrollable hourly table for the selected day with **time, wind–gust @ altitude, temperature, precipitation probability, precipitation, cloud cover, visibility, and Kp**.
- Cells turn green or red against your thresholds—including the **Cloud** cell when the estimated ceiling fails even though cloud cover itself is under the limit (hover for the reason).
- **Day / Whole Day toggle** in the top bar (defaults to daytime 06:00–20:00).
- **Timeline scrubber** with 24 hourly segments shaded green/red for flyability, a current-time marker, and a reset-to-now button.
- **Seven day pills** with a weather icon (clear, partly cloudy, cloudy, windy, fog, snow, sleet/hail, mostly sunny with brief showers/storms, rain, thunder) and a background colour tied to the daytime high temperature, so you can scan the week's weather and warmth at a glance. Mostly sunny days with a short shower or storm get the sun+cloud icon instead of being painted as an all-day rainy or stormy day.

### Altitude wind profile
Because weather models only publish winds at a few fixed heights, `open.uas.wx` interpolates and extrapolates a full profile for your selected hour:

- Standard levels: **ground, 15, 23, 30, 45, 60, 75, 90, 120, 150, 230, and 305 m** (~1,000 ft).
- Toggle **Show Higher** to extend to **455, 610, 760, and 915 m** (~3,000 ft).
- Each row shows wind, gusts, and temperature with direction arrows, shaded green/red against your wind, gust, and temperature limits.
- A summary bar flags **Within thresholds** or **Threshold exceeded** for the selected hour.

### Wind compass & stats
- Animated wind compass rose whose needle points the way the wind is blowing, with airflow animation speed scaled to wind strength.
- Readout for **wind–gust at your forecast altitude**, plus **wind shear from 10 m to 120 m**.
- Quick stats for **10 m, 120 m, and 305 m winds, temperature, cloud/visibility, and Kp**.

### Map pin drop
- Search for a place to jump the map, or click/tap and drag the pin to any point.
- Toggle between **Esri street** and **satellite** tiles (Leaflet).
- Pins are reverse-geocoded so the location gets a readable name (with coordinates as fallback).
- On mobile, confirm with **Use This Location**; on desktop the inline map updates the forecast as soon as you click or drag.

### Settings, favourites & customization
![Settings modal showing forecast altitude, units, flight thresholds, cloud ceiling, theme, accent colour, source link, and config export/import](docs/screenshots/settings.jpg)

- **Forecast Alt (m)** — the altitude used for wind/gust checks, table column, compass readout, and wind profile (default **50 m**, up to 915 m).
- **Units** — Metric or US Imperial (°F, mph, miles); wind unit (m/s, km/h, mph, knots); altitude profile labels (m/ft); rain display as descriptive levels or numeric mm/h (in/h in Imperial).
- **Flight thresholds** — all configurable and applied consistently across the banner, tiles, tables, and timeline:

  | Threshold | Default |
  | :--- | :--- |
  | Max Wind Speed | 9.5 m/s |
  | Max Gust Speed | 13.5 m/s |
  | Max Precip Prob | 25% |
  | Max Cloud Cover | 100% |
  | Min Cloud Ceiling (m AGL) | 300 m (`0` disables the check) |
  | Min Visibility | 5 km |
  | Max Kp Index | 5.0 |
  | Min / Max Temp | 0°C / 40°C |

  "Good To Fly" requires **all** checks to pass: wind/gust, temperature, precipitation probability, precipitation (dryness), cloud cover/ceiling, visibility, and Kp.
- **Themes & accent** — Dark, Ultra Dark (night ops), and Light, plus five accent presets or any custom colour, previewed live in the modal. PWA/browser chrome (`theme-color`) follows the active theme.
- **Favourites** — star locations with custom names, recall them from the search dropdown, and delete them there. Boksburg, Gauteng is the default location.
- **Backup / transfer** — export settings and favourites to `open_uas_wx_config.json` and import them on another device.
- **Source code** — the GitHub mark in the top bar and the **Source Code** row in Settings both link to [peppie-git-za/open.uas.wx](https://github.com/peppie-git-za/open.uas.wx) in a new tab.
- Everything is stored locally in your browser (`localStorage`); nothing is sent to a server of ours.

---

## Screenshots

### Mobile views

<p align="center">
  <a href="docs/screenshots/mobile-conditions.jpg"><img src="docs/screenshots/mobile-conditions.jpg" width="31%" alt="Conditions tab with Good To Fly banner and weather tiles"></a>
  <a href="docs/screenshots/mobile-forecast.jpg"><img src="docs/screenshots/mobile-forecast.jpg" width="31%" alt="Hourly forecast table with green and red threshold cells"></a>
  <a href="docs/screenshots/mobile-altitudes.jpg"><img src="docs/screenshots/mobile-altitudes.jpg" width="31%" alt="Altitude wind profile from ground to 305 metres"></a>
</p>
<p align="center"><sub><b>Conditions</b> · <b>Forecast</b> · <b>Altitudes</b></sub></p>

<p align="center">
  <a href="docs/screenshots/mobile-compass.jpg"><img src="docs/screenshots/mobile-compass.jpg" width="31%" alt="Animated wind compass and flight stats"></a>
  <a href="docs/screenshots/mobile-map-pin.jpg"><img src="docs/screenshots/mobile-map-pin.jpg" width="31%" alt="Map Pin tab with street map and draggable pin"></a>
</p>
<p align="center"><sub><b>Compass</b> · <b>Map Pin</b></sub></p>

### Themes

<p align="center">
  <a href="docs/screenshots/mobile-conditions.jpg"><img src="docs/screenshots/mobile-conditions.jpg" width="31%" alt="Dark theme"></a>
  <a href="docs/screenshots/theme-ultra.jpg"><img src="docs/screenshots/theme-ultra.jpg" width="31%" alt="Ultra Dark night ops theme"></a>
  <a href="docs/screenshots/theme-light.jpg"><img src="docs/screenshots/theme-light.jpg" width="31%" alt="Light theme"></a>
</p>
<p align="center"><sub><b>Dark</b> · <b>Ultra Dark (night ops)</b> · <b>Light</b> — the same forecast hour in all three themes</sub></p>

---

## How the Data Works

`open.uas.wx` has **no custom backend server, proxy, or proprietary weather database**. `index.html` is a single-file vanilla JavaScript app (Tailwind via CDN, Leaflet for maps) that calls public APIs directly from your browser.

| Purpose | Source |
| :--- | :--- |
| Forecast, wind profile, cloud, visibility, sunrise/sunset | [Open-Meteo Forecast API](https://open-meteo.com/en/docs) (`api.open-meteo.com/v1/forecast`) |
| Place / city search and "lat, lon" lookup | [Open-Meteo Geocoding API](https://geocoding-api.open-meteo.com/v1/search) |
| Reverse geocoding for GPS and map pins | [Komoot Photon](https://photon.komoot.io/reverse) |
| Map tiles | Esri ArcGIS Online (`World_Street_Map` and `World_Imagery`) via Leaflet |
| Planetary K-index forecast | [NOAA SWPC](https://services.swpc.noaa.gov/products/noaa-planetary-k-index-forecast.json) |
| Active weather alerts (US only) | [NWS API](https://api.weather.gov/alerts/active) |
| GPS satellite orbital elements (TLEs) | [CelesTrak `gps-ops`](https://celestrak.org/NORAD/elements/gp.php?GROUP=gps-ops&FORMAT=tle), with CORS-friendly mirrors/proxies as fallbacks |

### Forecast request & models
For the selected coordinate, the app requests **7 days of hourly data** (`wind_speed_unit=ms`, `timezone=auto`, `forecast_days=7`):

- **Wind:** `wind_speed_10m/80m/120m/180m`, matching `wind_direction_*`, `wind_gusts_10m`
- **Temperature:** `temperature_2m/80m/120m/180m`, `dew_point_2m`
- **Precipitation:** `precipitation_probability`, `precipitation`, `weather_code`
- **Sky & visibility:** `cloud_cover`, `cloud_cover_low`, `cloud_cover_mid`, `cloud_cover_high`, `visibility`
- **Daily:** `sunrise`, `sunset`

Switch feeds at any time from the top-bar model selector:

| Option | Open-Meteo model | Notes |
| :--- | :--- | :--- |
| **Auto** | `best_match` | Open-Meteo's automatic blend for the coordinate and lead time |
| **ECMWF** | `ecmwf_ifs025` | European Centre for Medium-Range Weather Forecasts IFS |
| **GFS** | `gfs_seamless` | NOAA Global Forecast System |
| **ICON** | `icon_seamless` | DWD (German Weather Service) ICON |
| **Google** | `google_weathernext3_ensemble_mean` | Google DeepMind WeatherNext 3 ensemble mean (hourly, global) |

Google WeatherNext 3 does not supply precipitation probability, visibility, 180 m winds, or gusts. When those fields are null, the app derives precipitation probability and visibility from the reported precipitation/WMO code and cloud cover, and falls back to the standard wind/gust extrapolation—so all tiles and thresholds still work.

### Altitude interpolation & gusts
1. **10 m to 180 m:** wind speed and temperature are linearly interpolated between model levels (10 ↔ 80 ↔ 120 ↔ 180 m). Wind direction uses shortest-arc angular interpolation, so it never jumps the wrong way across 360°/0°.
2. **Ground to 10 m:** wind tapers from `0.72 × wind_10m` at ground level to `1.0 × wind_10m` at 10 m.
3. **Above 180 m:** wind follows the Hellman power law, `wind_180m × (alt / 180)^0.14`; temperature uses a `−0.65°C per 100 m` lapse rate from the 180 m temperature.
4. **Gusts at altitude:** the surface gust ratio (`wind_gusts_10m / wind_speed_10m`, clamped to 1.15–2.10) decays with height:
   `gust = wind × (1 + (gustRatio − 1) × max(0.55, 1 − altM / 900))`.

### Wind direction convention
Weather APIs report the direction wind blows **from** (`0°` = North, `90°` = East). Table arrows and the compass needle point where the wind is blowing **to** (`(degFrom + 180°) % 360°`); tooltips show both `From` and `To` to avoid ambiguity.

### Space weather & GPS satellites
- **Kp index:** NOAA publishes Kp in 3-hour UTC blocks; each forecast hour is mapped to its block.
- **GPS satellites:** CelesTrak operational GPS TLEs are parsed and propagated with a simplified Keplerian model relative to the observer's position. **Visible Sats** counts satellites above 5° elevation; **Sats Locked** counts those above 10°. TLEs are cached for 7 days with a last-known-good fallback and multiple sources. Counts are an approximate geometric estimate—buildings, terrain, and receiver differences are not modelled—and the tiles show `—` if element sets are unavailable.

### Alerts, offline fallback & accuracy
- **Weather alerts:** active alerts are fetched from `api.weather.gov` for US points only (there is no equivalent free global feed built in). The alert count appears above the Conditions banner, with event names in the tooltip.
- **Offline fallback:** if the forecast API is unreachable, the status dot next to `open.uas.wx` turns **amber** and the status label shows `Source: <Model> (offline model)` (desktop: `(Offline model)`). The app shows a clearly labelled simulated forecast so it is never mistaken for live data. When live data loads, the dot is **green** and the desktop status reads `Source: <Model> (Live)`.
- **Verify anything yourself:**
  1. Open your browser's Developer Tools → **Network** and reload or drop a pin to inspect the raw JSON responses—there is no server-side modification.
  2. Cross-check a model against [Windy](https://www.windy.com/) or [Open-Meteo](https://open-meteo.com/en/docs) using the same model and coordinates.
  3. Compare Kp with the [NOAA SWPC planetary K-index](https://www.spaceweather.gov/products/planetary-k-index) page and alerts with [weather.gov](https://www.weather.gov/).
- **Not a substitute for an official pre-flight briefing.** Cloud ceiling is estimated from cloud-band cover and temperature/dew point, satellite counts are approximate, and the app does not include airspace, NOTAM, or authorization data. Always check official sources and local regulations before flying.

---

## Install as a PWA

1. Open the live app in a modern browser.
2. **Android / Chromium desktop:** when the browser offers installation, an in-app **Install open.uas.wx Web App** banner appears; tap **Install**.
3. **iOS Safari:** **Share → Add to Home Screen**.
4. **Desktop:** use the install icon in the browser's address bar (where available).

The app includes a web manifest, icons, and a network-first service worker (`sw.js`). The service worker cache name is bumped on app-shell changes.

---

## Hosting on GitHub Pages

All app files are static and live in the repository root:

```text
index.html            # the entire app (HTML, CSS, JS)
manifest.webmanifest  # PWA metadata and icons
sw.js                 # network-first service worker
icon-192.png
icon-512.png
docs/screenshots/     # images used in this README
README.md
```

1. Fork or clone this repository.
2. In **Settings → Pages**, set **Source** to **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. Push changes to `main`; GitHub Pages deploys automatically.
4. Open your Pages URL on Android/Chrome or desktop to install it, or use **Share → Add to Home Screen** on iOS Safari.
5. After changing app-shell files, bump `CACHE_NAME` in `sw.js` (for example `open-uas-wx-v13` → `v14`) so returning clients pick up the new version on their next load.
