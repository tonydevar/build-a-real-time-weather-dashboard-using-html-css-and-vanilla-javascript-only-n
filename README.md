# Weather Dashboard

A real-time weather dashboard built with HTML, CSS, and vanilla JavaScript. Single self-contained `index.html` — no dependencies, no build step.

## Setup

### 1. Get a free OpenWeatherMap API key

1. Sign up at [openweathermap.org](https://openweathermap.org/api)
2. Navigate to **My API Keys** after logging in
3. Copy your API key (the free tier is sufficient)

> ⏳ New keys can take a few minutes to activate after registration.

### 2. Add your API key to the file

Open `index.html` in a text editor and find this line near the top of the `<script>` block:

```js
const API_KEY = 'YOUR_API_KEY_HERE';
```

Replace `YOUR_API_KEY_HERE` with your actual key:

```js
const API_KEY = 'abc123yourkeyhere';
```

### 3. Open in a browser

```bash
# macOS
open index.html

# Linux
xdg-open index.html

# Or double-click the file in your file manager
```

> **Note:** Your API key will be visible in the HTML source. This is intentional — the file is self-contained by design. If you share the file publicly, anyone viewing the source can see your key. Be aware of your OWM plan's rate limits.

## Usage

1. Type a city name in the search box
2. Press **Enter** or click **Search**
3. View current temperature, humidity, wind speed, and a 5-day forecast
4. Toggle between 🌙 **Dark** and ☀️ **Light** mode — preference is saved in `localStorage`

## Features

- **Current weather:** city + country, condition description, temperature (°C), feels-like, humidity %, wind speed (m/s)
- **5-day forecast:** daily cards with day name, date, condition icon, high/low temperatures
- **Dark/light theme toggle** — persists across page reloads via `localStorage`
- **Error handling:** informative messages for invalid API key (401), city not found (404), and network errors
- **Loading spinner** shown while API fetch is in progress
- **Responsive design** — works at 320px and up
- **`prefers-reduced-motion`** respected — animations disabled for users who prefer it
- Zero external CSS/JS dependencies (only OpenWeatherMap API calls)

## API Used

- **Current weather:** `https://api.openweathermap.org/data/2.5/weather`
- **5-day forecast:** `https://api.openweathermap.org/data/2.5/forecast`
- **Condition icons:** `https://openweathermap.org/img/wn/{icon}@2x.png`

## Deploy

Drop `index.html` onto any static host (GitHub Pages, Netlify, Vercel, etc.).
