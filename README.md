# 🌤️ Jobber Weather Forecast

A Chrome extension that overlays live weather forecasts directly onto the [Jobber](https://getjobber.com) schedule calendar — so your dispatchers and schedulers can see what conditions crews will be working in without ever leaving the app. Built for Jobber Powerusers.

![Month view with weather emojis on each day](<img width="524" height="380" alt="Screenshot 2026-05-14 at 5 04 05 PM" src="https://github.com/user-attachments/assets/41a7c694-9859-4c05-a18f-9573095d1eff" />
)

---

## Features

- **Weather emojis on every day** — month, week, and day views all supported
- **Hover tooltip** with high, low, chance of rain, and wind speed for each day
- **Rain chance color coding** — green under 30%, amber 30–60%, red 60%+ (great for roofing, tree care, and any weather-sensitive trade)
- **City-based location** — set your market area from the extension popup, not your device's IP address. Works correctly for remote workers and multi-location businesses
- **Powered by NOAA** — free, no API key required, US locations
- **7-day forecast window** — forecasts shown for any date within NOAA's 7-day range, future dates silently skipped

---

## Installation

This extension is not yet published to the Chrome Web Store. To install manually:

1. Clone or download this repository
2. Open Chrome and navigate to `chrome://extensions`
3. Enable **Developer Mode** (toggle in the top right)
4. Click **Load unpacked**
5. Select the folder containing this repository

The extension icon will appear in your Chrome toolbar.

---

## Setup

1. Click the extension icon in the toolbar
2. Type your city in the **Set location** field (e.g. `Kansas City, MO`)
3. Hit **Save** or press Enter
4. The popup will confirm the resolved location
5. Reload your Jobber tab — weather emojis will appear on the calendar

You can update or clear your location at any time from the popup.

---

## How It Works

**Location** is resolved via the [Open-Meteo Geocoding API](https://open-meteo.com/en/docs/geocoding-api) — free, no key required. Your chosen city name is converted to lat/lon coordinates and stored locally in the extension.

**Forecast data** is pulled from the [NOAA Weather API](https://www.weather.gov/documentation/services-web-api) — also free, no key required. Two calls are made per session:

1. `GET https://api.weather.gov/points/{lat},{lon}` — resolves your grid point
2. `GET {forecastUrl}` — fetches the 7-day period forecast

Results are cached for 1 hour so the API is never hammered during normal use.

**DOM injection** uses a `MutationObserver` to detect calendar navigation and re-inject emojis after React re-renders. The page `<title>` is also observed to detect view switches between month, week, and day.

---

## File Structure

```
├── manifest.json    # MV3 extension manifest
├── background.js    # Service worker — handles location storage and geocoding
├── content.js       # Injected into Jobber — weather fetch, DOM injection, tooltip
├── popup.html       # Extension popup UI
├── popup.js         # Popup logic (external file, required by MV3 CSP)
└── README.md
```

---

## Emoji Reference

| Condition | Emoji |
|---|---|
| Sunny / Clear | ☀️ |
| Partly Cloudy | ⛅ |
| Mostly Cloudy | 🌥️ |
| Cloudy / Overcast | ☁️ |
| Rain / Showers | 🌧️ |
| Thunderstorms | ⛈️ |
| Snow / Flurries | 🌨️ |
| Freezing / Ice | 🧊 |
| Blizzard | ❄️ |
| Fog / Haze | 🌫️ |
| Windy / Breezy | 💨 |
| Tornado | 🌪️ |

---

## Limitations

- **US only** — NOAA covers US locations exclusively. Non-US coordinates will fail silently.
- **7-day window** — dates beyond NOAA's forecast range show no emoji.
- **Jobber DOM changes** — some selectors target Jobber's internal hashed CSS class names (e.g. `_container_1il6b_1`). If emojis stop appearing after a Jobber update, these are the first place to check in `content.js`.

---

## Contributing

Pull requests welcome. If Jobber updates their DOM structure and breaks a view, opening an issue with the relevant HTML snippet is the fastest way to get it fixed.

---

## License

MIT
