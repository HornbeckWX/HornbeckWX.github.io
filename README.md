[README.md](https://github.com/user-attachments/files/28233839/README.md)
# Hornbeck WX

A single-file local weather app for Yukon, OK — built on live National Weather Service data, supplemented by WeatherAPI.com.

---

## File

```
hornbeck-wx-enhanced.html   (Downloads folder)
```

No build tools, no package manager, no dependencies to install. Open via the dev server and it works.

---

## Pages

The app has three pages, switchable via the nav tabs at the top:

### Weather
The main page. Shows all current conditions for the active location.

### Maps & Radar
- **Enhanced Radar** — Full-size NWS RIDGE loop (KTLX Local / S. Plains / CONUS)
- **GOES-16 Satellite** — Animated GeoColor, IR, and Visible loops from NOAA/NESDIS
- **NWS Weather Maps** — Surface Analysis, Active Warnings, Day 1 & Day 2 Forecasts from WPC

### History
Pulls historical weather events for today's month/day from the Wikipedia "On This Day" API. Filters for tornadoes, hurricanes, floods, blizzards, and other significant weather events. Oklahoma/local events are highlighted. Updates automatically each day.

---

## Features

- **Live clock** — Current date and time in the header, updating every second
- **Active alerts** — NWS severe weather alerts above the nav, sorted by severity (Extreme → Severe → Moderate → Minor), only shown when your location is inside the warning area
- **Current conditions** — Temperature, feels-like, humidity, wind, visibility, pressure, dew point
- **UV index** — Sourced from WeatherAPI.com
- **Air Quality Index** — US EPA scale (1–6) via WeatherAPI.com
- **Moon phase** — Phase name + illumination percentage via WeatherAPI.com
- **Sunrise / sunset bar** — Visual progress bar in the hero showing current position between sunrise and sunset (NOAA algorithm)
- **12-hour temperature trend** — Sparkline bar chart
- **Hourly forecast** — 12-hour strip from NWS
- **7-day forecast** — Interactive: click any day card to expand full NWS detailed forecast, wind, precip chance, and overnight summary
- **Live radar** — NWS GIF loops on the Maps & Radar page
- **GOES-16 satellite** — Animated loops on the Maps & Radar page
- **Dark mode** — Persisted in localStorage
- **Location search** — City name or ZIP code via Nominatim / OpenStreetMap
- **Device location** — Browser geolocation with NWS point lookup
- **Auto-refresh** — Every 10 minutes with countdown timer

---

## Data Sources

| Source | Used for |
|---|---|
| `api.weather.gov` (NWS) | Current observations, hourly/daily forecasts, active alerts |
| `radar.weather.gov` | KTLX, Regional, and CONUS radar GIF loops |
| `api.weatherapi.com` | UV index, air quality (AQI), moon phase, feels-like temp, humidity fallback, dew point fallback |
| Nominatim (OpenStreetMap) | City / ZIP geocoding for location search |
| `cdn.star.nesdis.noaa.gov` | GOES-16 satellite animated loops |
| `www.wpc.ncep.noaa.gov` | Surface analysis and day 1/2 national forecast maps |
| `forecast.weather.gov` | Active warnings map |
| Wikipedia REST API | Historical weather events for the History page |

---

## Default Location

**Yukon, OK** — `35.5067, -97.7625` — callsign `BHWX`

---

## Running Locally

The app must be served over HTTP (not opened directly as a file) because browser CORS rules block `fetch()` calls to NWS and WeatherAPI on `file://` origins.

### Start the dev server

```bash
ruby -run -e httpd /Users/braydonmacbookair/Downloads -- -p 8080
```

### Open in browser

```
http://localhost:8080/hornbeck-wx-enhanced.html
```

The dev server configuration is saved in `.claude/launch.json` for use with Claude Code's preview tools.

> **Why Ruby?** macOS system Python (`/usr/bin/python3`) is an Xcode stub — the Claude Code preview sandbox blocks its module import system. Ruby 2.6 (also built into macOS) works without restrictions.

---

## Sharing / Hosting

To get a public shareable link, drag and drop `hornbeck-wx-enhanced.html` onto **netlify.com/drop**. No account required. The app is fully client-side so it works as a static file with no backend.

---

## API Keys

The WeatherAPI.com key is embedded directly in the HTML file. If you need to rotate it, search for `WX_API_KEY` in `hornbeck-wx-enhanced.html` and replace the value.

---

## Code Structure

The entire app is a single file of vanilla HTML/CSS/JS — no frameworks, no bundler.

| Section | Content |
|---|---|
| CSS | Design tokens, component styles, dark mode, responsive, alert severities, sun bar, history cards |
| HTML | Header (with live clock), alert container, nav tabs, Weather / Maps & Radar / History pages, footer |
| JavaScript | All app logic in a single IIFE |

Key JS functions:

| Function | Purpose |
|---|---|
| `loadNwsWeather(point)` | Orchestrates all NWS API calls for a given lat/lon |
| `loadWeatherApi(lat, lon)` | Fetches WeatherAPI supplement (UV, AQI, moon, feels-like, humidity/dew fallbacks) |
| `applyWxApiOverrides(c)` | Applies WeatherAPI values after NWS renders, fixing race condition |
| `updateCurrent(hourly, obs)` | Populates current conditions from NWS hourly + observation |
| `updateHourly(hourly)` | Renders 12-hour forecast strip |
| `updateDaily(forecast)` | Renders interactive 7-day forecast cards |
| `showForecastDetail(idx)` | Expands detailed forecast panel for a selected day |
| `updateAlerts(alerts)` | Renders severity-sorted NWS alert banners |
| `updateSunTimes(lat, lon)` | Computes sunrise/sunset via NOAA algorithm and drives progress bar |
| `loadHistoricalData()` | Fetches and renders Wikipedia "On This Day" weather events |
| `switchPage(page)` | Switches between Weather, Maps & Radar, and History pages |
| `updateHeaderClock()` | Updates the live clock in the header every second |
| `requestDeviceWeather()` | Handles browser geolocation flow |
| `startRefreshTimer()` | 10-minute auto-refresh countdown |
| `initMapTabs(...)` | Wires up tab buttons on the Maps page |
