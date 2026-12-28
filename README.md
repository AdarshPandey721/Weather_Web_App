# 🌤️ Weather Web App — Real-Time City Forecast

[![React](https://img.shields.io/badge/React-18.2.0-61DAFB?logo=react&logoColor=white)](#tech-stack)
[![HTTP](https://img.shields.io/badge/Client-Axios-5A29E4)](#tech-stack)
[![API](https://img.shields.io/badge/Data-OpenWeatherMap%20API-EB6E4B)](#configuration)
[![UI](https://img.shields.io/badge/UI-Dynamic%20Weather%20Themes-success)](#supported-weather-states)

> A sleek, responsive **React.js Weather Web App** powered by the **OpenWeatherMap API** — search any city worldwide to view real-time temperature, humidity, wind speed, and "feels like" temperature with dynamic weather icons and backgrounds.

---

## Visual Previews

| Clear Sky Theme | Cloudy / Storm Theme |
| :---: | :---: |
| ![Clear Sky Background](src/Components/Assets/clearbg.jpg) | ![Cloudy Weather Background](src/Components/Assets/cloudbg.jpg) |
| *Bright daylight sky when weather condition is `Clear`* | *Moody overcast scene for `Clouds` (default view: Allahabad)* |

> The app automatically switches both the **weather icon** and **full-bleed background image** based on the live condition returned by OpenWeatherMap.

---

## How It Works

```mermaid
flowchart LR
    A["User Enters City Name"] --> B["Search Icon or Enter Key"]
    B --> C["Axios GET -> OpenWeatherMap API"]
    C -->|"200 OK"| D["Parse Temp, Humidity, Wind & Feels Like"]
    C -->|"404 Not Found"| E["Show 'Invalid City Name' Error"]
    D --> F["Match Condition -> Dynamic Icon & Background"]
    F --> G["Update Live Weather Card"]
```

---

## Features

- **Instant City Search:** Type any city name and hit **Enter** or click the search icon to fetch live metric weather data (`°C`, `km/hr`, `%`).
- **Key Weather Metrics:** Displays current **Temperature**, **City & Condition**, **Humidity (%)**, **Wind Speed**, and **Feels Like (`°C`)**.
- **Dynamic Icons & Backgrounds:** Maps live weather conditions (`Clear`, `Clouds`, `Rain`, `Drizzle`, `Mist`, `Haze`) to matching custom icons and backgrounds.
- **Error Handling:** Gracefully shows `Invalid City Name` when a city lookup returns `404`.
- **Clean Default State:** Opens with a ready-to-view default weather card (`Allahabad — Cloudy, 22°C`).

---

## Supported Weather States

| Condition | Icon | Background Asset |
|---|---|---|
| **Clear** | `clear.png` | `clearbg.jpg` |
| **Clouds** | `cloud.png` | `cloudbg.jpg` |
| **Rain** | `rain.png` | `rainbg.png` |
| **Drizzle** | `drizzle.png` | `drizzlebg.jpg` |
| **Mist** | `snow.png` | `snowbg.jpg` |
| **Haze** | `cloud.png` | `hazebg.jpg` |

---

## Tech Stack

- **Frontend:** React 18.2 (`create-react-app` / `react-scripts 5.0.1`)
- **Networking:** Axios
- **Weather Data:** OpenWeatherMap Current Weather API (`/data/2.5/weather`)
- **Styling:** Custom CSS with dynamic inline background imagery

---

## Quickstart (Run Locally)

**Prerequisites:** Node.js & a free [OpenWeatherMap API key](https://openweathermap.org/api)

```bash
# 1. Clone the repository
git clone https://github.com/AdarshPandey721/Weather_Web_App.git
cd Weather_Web_App

# 2. Install dependencies
npm install

# 3. Start the development server (http://localhost:3000)
npm start
```

### 🔑 Where to Add Your API Key

No API keys are stored in this repository. To run the app, you only need to add your free [OpenWeatherMap API key](https://openweathermap.org/api) in **one place** (`.env.local`):

1. **Recommended (`.env.local` — Safe & Ignored by Git):**
   - Copy `.env.example` → rename the copy to **`.env.local`** in the project root.
   - Replace the placeholder with your key:
     ```env
     REACT_APP_OPENWEATHER_API_KEY=your_actual_api_key_here
     ```
   - `src/Components/WeatherApp/WeatherApp.jsx` automatically reads `process.env.REACT_APP_OPENWEATHER_API_KEY` from here (restart `npm start` after saving).

2. **Alternative (Direct file check):**
   - If you ever deploy on **Vercel / Netlify**, add the same variable name `REACT_APP_OPENWEATHER_API_KEY` inside the platform's **Environment Variables** settings instead of editing code.
   - *(Note: Earlier there was an unused scratch file `src/Components/New Text Document.txt` — it has been permanently removed. `WeatherApp.jsx` is now the only place the API URL lives.)*

> **Security Tip:** Never commit `.env.local` or paste real API keys directly into public GitHub repositories.

---

## Build for Production

```bash
npm run build
```

Generates an optimized production bundle inside the `build/` folder, ready to deploy on **Vercel**, **Netlify**, or **GitHub Pages**.

---

## Repository Structure

```text
Weather_Web_App/
├── public/
│   ├── index.html                    # App HTML shell
│   ├── manifest.json                 # Web app manifest
│   └── favicon.ico                   # App icon
└── src/
    ├── App.js                        # Root component rendering WeatherApp
    ├── index.js                      # React DOM entry point
    └── Components/
        ├── Assets/                   # Weather icons & dynamic backgrounds
        │   ├── clear.png / clearbg.jpg
        │   ├── cloud.png / cloudbg.jpg
        │   ├── rain.png / rainbg.png
        │   ├── drizzle.png / drizzlebg.jpg
        │   ├── snow.png / snowbg.jpg
        │   ├── hazebg.jpg
        │   ├── humidity.png
        │   ├── wind.png
        │   └── search.png
        └── WeatherApp/
            ├── WeatherApp.jsx        # Core weather search, API & UI logic
            └── WeatherApp.css        # Card & responsive layout styles
```

---

## Disclaimer

Weather data is fetched live from the OpenWeatherMap API. Please configure your own API key locally via environment variables before running or deploying.
