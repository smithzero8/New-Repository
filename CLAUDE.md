# CLAUDE.md — AI Assistant Guide for New-Repository

## Project Overview

This repository is a **standalone weather dashboard** for Overland Park, Kansas (ZIP 66207). It is a single-file, vanilla HTML/CSS/JavaScript application with no build tools, no package manager, and no external JavaScript dependencies.

**Live data source:** [Open-Meteo API](https://open-meteo.com/) (free, no API key required)

---

## Repository Structure

```
New-Repository/
├── index.html      # The entire application (HTML + embedded CSS + embedded JS)
└── README.md       # Project readme (currently minimal)
```

There is intentionally no `src/`, `dist/`, `node_modules/`, or build output. The file is deployed as-is.

---

## Tech Stack

| Layer       | Technology                          |
|-------------|-------------------------------------|
| Markup      | HTML5 (semantic elements)           |
| Styling     | CSS3 (custom properties, flexbox, grid) |
| Logic       | Vanilla JavaScript (ES6+, async/await) |
| Data API    | Open-Meteo `/v1/forecast` endpoint  |
| Browser API | Fetch API, DOM manipulation         |

No frameworks (React, Vue, Angular, etc.) are used. Do not introduce them without explicit instruction.

---

## Application Architecture

The entire app lives in `index.html` in three sections:

### 1. CSS (lines ~7–220)
- Uses CSS custom properties (variables) defined in `:root` for theming.
- Dark theme by default.
- Key variables:
  - `--bg`, `--surface`, `--surface2` — background layers
  - `--border` — borders
  - `--accent`, `--accent2` — highlight colors (sky blue, indigo)
  - `--text`, `--muted` — text colors
  - `--warn`, `--danger`, `--good` — status colors
- Responsive via flexbox/grid with `flex-wrap` and `min-width` constraints.
- Skeleton loading animation applied via `.skeleton` class.

### 2. HTML (lines ~224–263)
- `<header>`: Location name, subtitle, last-updated timestamp, refresh button.
- `<div id="current">`: Current conditions grid (temperature, wind, UV, etc.).
- `<div id="hourly">`: 24-hour scrollable horizontal forecast.
- `<div id="daily">`: 7-day forecast table.
- `<footer>`: Attribution.

All dynamic content is injected via `innerHTML` / `textContent` in JavaScript.

### 3. JavaScript (lines ~265–460)
Key objects and functions:

| Name         | Purpose |
|--------------|---------|
| `WMO_CODES`  | Maps WMO weather codes (0–99) to `{ label, icon }` |
| `wmo(code)`  | Looks up a WMO code, returns `{ label, icon }` |
| `windDir(deg)` | Converts wind bearing to cardinal direction string |
| `uvLabel(uvi)` | Maps UV index number to risk label string |
| `formatHour(iso)` | Formats ISO timestamp to `"12 AM"` / `"3 PM"` style |
| `dayName(iso)` | Returns short weekday name from ISO date string |
| `stat(id, val)` | Sets `textContent` of element with given ID |
| `loadWeather()` | Async: fetches Open-Meteo API, renders all sections |

**Auto-refresh:** `setInterval(loadWeather, 600_000)` — refreshes every 10 minutes.

---

## Hardcoded Configuration

The following values are hardcoded in `loadWeather()` and should be updated if the target location changes:

```javascript
const LAT  = 38.9719;   // Latitude  — Overland Park, KS
const LON  = -94.6746;  // Longitude
const TZ   = "America/Chicago";
```

Units are also hardcoded in the API query string:
- Temperature: Fahrenheit (`temperature_unit=fahrenheit`)
- Wind speed: mph (`wind_speed_unit=mph`)
- Precipitation: inches (`precipitation_unit=inch`)

---

## Development Workflow

### Running locally
No build step is required. Open `index.html` directly in a browser:
```bash
# Option A — direct file open
open index.html

# Option B — local HTTP server (avoids CORS edge cases)
python3 -m http.server 8080
# then visit http://localhost:8080
```

### Making changes
1. Edit `index.html` directly.
2. Reload the browser.
3. No compilation, transpilation, or bundling needed.

### Testing
There is currently **no automated test suite**. Manual browser testing is the only verification method. If tests are added in the future, document the framework and commands here.

---

## Git Conventions

- **Main branch:** `master`
- **Feature branches:** Use descriptive names, e.g. `feature/add-location-picker` or `fix/wind-direction-bug`.
- **Commit messages:** Imperative mood, concise. Example: `Add hourly precipitation bar chart`.

---

## Key Conventions to Follow

1. **No external JS libraries.** Keep the app dependency-free unless explicitly requested.
2. **Single-file architecture.** Do not split into separate `.css` or `.js` files unless explicitly requested.
3. **CSS variables for all colors.** Never hardcode color hex values in new rules — always reference a `:root` variable or add a new one.
4. **Vanilla DOM manipulation.** Use `document.getElementById()` and `innerHTML`/`textContent`. Do not use jQuery or similar.
5. **WMO code coverage.** When adding weather icons or labels, always update or reference `WMO_CODES` rather than ad-hoc conditionals.
6. **Accessibility.** The current codebase has minimal ARIA. Do not regress accessibility — add `aria-label` attributes to interactive elements when modifying them.
7. **Responsive design.** Any new UI sections should use flexbox or grid with `flex-wrap` to handle narrow screens.

---

## API Reference

**Endpoint:** `https://api.open-meteo.com/v1/forecast`

Key query parameters used:
- `latitude`, `longitude`, `timezone`
- `current` — comma-separated list of current condition variables
- `hourly` — comma-separated list of hourly variables (fetched for 24 h)
- `daily` — comma-separated list of daily variables (fetched for 7 days)
- `forecast_days=7`

No authentication required. Rate limits are generous for personal/dev use. See [open-meteo.com/en/docs](https://open-meteo.com/en/docs) for full variable reference.

---

## Known Limitations / Future Work

- Location is hardcoded — no user-configurable location picker.
- No offline/PWA support.
- No unit toggle (°F / °C).
- No error retry logic beyond a single catch block.
- README.md is currently empty.
