# Weather App

A small city-weather lookup card. Type a city name, click search, and it
fetches current conditions from the OpenWeatherMap API and displays them.

## What it does

- Search row: text input (`#city-query`) plus a round search button.
- On click, `index.js` calls the OpenWeatherMap current-weather endpoint
  `https://api.openweathermap.org/data/2.5/weather?units=metric&q=<city>`
  with an `appid` parameter, using `fetch` in an `async` function.
- On success it shows: city name, rounded temperature in °C, humidity %,
  wind speed (labelled `km/hr` in the UI), and an icon chosen from the
  API's condition string — Clouds, Rain, Clear, Drizzle, Mist, or Snow
  map to the matching PNG in `images/`.
- On a `404` response it shows "invalid city name" for two seconds and
  keeps the weather panel hidden.
- The weather panel starts hidden (`display: none`); the values in the
  HTML (22°c, Lagos State) are placeholders replaced after a search.
- Search is triggered by the button only — pressing Enter is not wired up.

## Request flow

```mermaid
flowchart TD
    A[User enters city] --> B[Click search button]
    B --> C[fetch OpenWeatherMap weather endpoint]
    C --> D{Response status}
    D -->|404| E[Show invalid city name briefly]
    D -->|OK| F[Fill city, temp, humidity, wind]
    F --> G[Pick icon from condition string]
    G --> H[Show weather panel, clear input]
```

## API key handling — please read

As committed, `index.js` contains a hard-coded OpenWeatherMap API key in a
plain `apiKey` constant. That means:

- The app works out of the box with no configuration, but the key is public
  to anyone who views the source, so it should be treated as exposed:
  rotate/revoke it in the OpenWeatherMap dashboard and do not reuse it
  for anything that matters.
- There is no environment-variable or config-file support — a static page
  cannot keep a key secret. To use your own key, replace the `apiKey`
  value in `index.js` with one from your own OpenWeatherMap account,
  understanding it will still be visible in the browser. For a real
  deployment, proxy the request through a small backend that holds the key.

The key itself is deliberately not reproduced in this README.

## Tech stack

- HTML5, CSS3, vanilla JavaScript (`fetch`, `async/await`, DOM updates)
- OpenWeatherMap Current Weather API (metric units)
- Gradient card (`linear-gradient`), flexbox search/details rows,
  Poppins named as the font family (not loaded, so it falls back to sans-serif)

## Responsive behaviour

- Card is `90%` wide up to `470px`, centred in the viewport.
- Adjustments at `max-width: 430px` and `max-width: 370px` shrink the
  search controls and tighten the humidity/wind details row.

## Project structure

```text
.
├── index.html   # search row, error line, weather panel
├── style.css    # card, gradient, breakpoints
├── index.js     # API call + rendering (contains the hard-coded key)
├── images/      # condition icons + search/humidity/wind icons
└── README.md
```

## How to run

No build step or dependencies — but an internet connection is required for the API call.

```bash
# Option 1: open the file directly
open index.html        # macOS; use xdg-open on Linux / start on Windows

# Option 2: serve it locally (recommended)
python3 -m http.server 8000
# then visit http://localhost:8000
```

## What I practised

- Calling a real third-party REST API with `fetch` and parsing JSON.
- Handling an error status (404) separately from a successful response.
- Mapping API condition strings to local icon assets.
- Updating several DOM nodes from one response object.
