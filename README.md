# 🌤️ WeatherCheck — Live Weather Dashboard

> **Check current conditions, explore the next 24 hours, and see a 7-day forecast for your location or any city.**

WeatherCheck is a responsive weather dashboard built with **React and Vite**. It combines current weather details, interactive hourly charts, and a selectable daily forecast in one simple interface.

---

## 🌐 Live Website

🚀 **[Open WeatherCheck](https://weathercheck.developwithnikhil.com/)**

---

## ✨ Features

* **Current conditions:** View temperature, feels-like temperature, humidity, wind, chance of rain, and pressure.
* **Location and city search:** Use browser location or search for a city with autocomplete suggestions.
* **Hourly forecast:** Explore the next 24 hours with charts for temperature, wind, and rain probability.
* **7-day forecast:** Compare daily conditions, high and low temperatures, and rain probability; select a day for more details.
* **Weather details:** Check visibility, dew point, UV index, cloud cover, wind gusts, and precipitation.
* **Sunrise and sunset:** See local sunrise and sunset times, daylight duration, and wind direction.
* **Temperature units:** Switch between Celsius and Fahrenheit.
* **Automatic updates:** Weather data refreshes every five minutes.
* **Responsive interface:** Use the dashboard on desktop, tablet, and mobile.

## Weather data and location

WeatherCheck uses **Google Weather** when a Google Weather API key is configured and the service is available. If the key is not configured or a Google Weather request fails, weather data is loaded from **Open-Meteo**.

City search uses Open-Meteo geocoding. Browser location requires your permission, and reverse location lookup uses BigDataCloud. Weather requests are made for the selected location's coordinates.

---

## 🛠️ Built With

### Frontend

* **React**
* **JavaScript**
* **Vite**
* **CSS**

### Weather and UI

* **Google Weather API**
* **Open-Meteo** — weather fallback and geocoding
* **BigDataCloud** — reverse geocoding
* **Recharts** — forecast charts
* **Lucide React** — interface icons

---

## 📂 Project Structure

```text
weather-dashboard/
├── public/
│   ├── about.html
│   ├── contact.html
│   ├── index.md
│   ├── llms.txt
│   ├── pages.css
│   ├── privacy.html
│   ├── robots.txt
│   ├── sitemap.xml
│   ├── terms.html
│   └── weathercheck.svg
├── src/
│   ├── App.jsx
│   ├── main.jsx
│   └── styles.css
├── index.html
├── LICENSE
├── package.json
├── README.md
└── vite.config.js
```

---

## 🚀 Getting Started

Follow these steps to run WeatherCheck locally.

### Prerequisites

Make sure you have installed:

* [Node.js](https://nodejs.org/)
* npm

You can check your installed versions with:

```bash
node -v
npm -v
```

### Installation

Clone the repository:

```bash
git clone https://github.com/nikhil3311/weather-dashboard.git
```

Navigate into the project:

```bash
cd weather-dashboard
```

Install dependencies:

```bash
npm install
```

### Configure Google Weather (optional)

WeatherCheck can use Open-Meteo without an API key. To use Google Weather as the primary weather provider, create a `.env.local` file in the project root:

```env
VITE_GOOGLE_API_KEY=your_google_weather_api_key
```

Restrict the key to the required API and your website's HTTP referrers. Vite exposes `VITE_` variables in the browser bundle, so this key is not a server-side secret. Do not commit `.env.local`.

### Start the development server

```bash
npm run dev
```

Open the local development URL shown in your terminal. Allow location access to load local weather automatically, or search for a city.

---

## 📜 Available Scripts

### Start Development Server

```bash
npm run dev
```

Runs the application locally using Vite.

### Build for Production

```bash
npm run build
```

Creates an optimized production build in `dist/`.

### Preview Production Build

```bash
npm run preview
```

Serves the production build locally for testing.

---

## 🧩 How It Works

WeatherCheck follows a straightforward workflow:

```text
Allow Location or Search for a City
                 ↓
       Load Current Conditions
                 ↓
      Explore Hourly and Daily
             Forecasts
                 ↓
       Check Detailed Weather
```

### 1. Choose a location

Allow browser location access to load local weather, or enter a city name and select a search suggestion.

### 2. Explore current conditions

See the current weather, feels-like temperature, daily high and low, and key atmospheric measurements.

### 3. Review the forecasts

Use the hourly charts to compare temperature, wind, and rain probability. Select a day in the 7-day forecast to view additional details.

### 4. Customize the display

Switch between Celsius and Fahrenheit. WeatherCheck refreshes the weather data automatically every five minutes.

---

## 💬 Feedback

For questions, bug reports, or suggestions, get in touch through the [WeatherCheck contact page](https://weathercheck.developwithnikhil.com/contact.html).

---

## 📄 License

Copyright © 2026 Nikhil Patil. All rights reserved.

You may use this code for personal, educational, and other non-commercial purposes only, subject to the terms in [LICENSE](LICENSE). Commercial use and redistribution require prior written permission from the copyright holder.

---

## 👨‍💻 Developer

**WeatherCheck was designed and developed by Nikhil Patil.**

* 🌐 Website: [developwithnikhil.com](https://developwithnikhil.com/)
* 💻 GitHub: [@nikhil3311](https://github.com/nikhil3311)
* ✉️ Email: [nikhil3311n@gmail.com](mailto:nikhil3311n@gmail.com)

---

## ⭐ Support

If you find WeatherCheck useful, consider giving the repository a ⭐ on GitHub.

It helps support the project and encourages further development!

---

### Built with ❤️ by Nikhil Patil
