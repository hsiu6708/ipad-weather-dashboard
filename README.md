# Rochedale South Weather Dashboard

A lightweight weather board designed for the older Safari browser on the iPad 3 / iOS 9.3.5.

## What's included
- Local time and date (using the iPad's configured timezone).
- Current model-based conditions: temperature, apparent temperature, humidity, wind speed and direction, rainfall, UV and cloud cover.
- Next six forecast hours: temperature, condition, rain probability and UV.
- Seven-day forecast: daily condition, maximum/minimum temperature, rain probability and maximum UV.
- Direct link to official Queensland BOM warnings.
- Automatic weather refresh every 20 minutes.

## Weather data and limitations
- Forecasts are supplied by [Open-Meteo](https://open-meteo.com/), using the forecast model for approximate Rochedale South coordinates (-27.596, 153.123).
- The "current conditions" shown are model-based estimates, not a live measurement from a nearby BOM observation station.
- Severe weather warning text is not automatically imported. Use the prominent BOM link to check official warnings and advice.
- The page requests data directly from Open-Meteo in the visitor's browser. No API key or private credential is stored in this repository.
- Forecast availability and timing can change; missing values are shown as unavailable where supported by the API.

## Publish with GitHub Pages
1. Open this repository on GitHub.
2. Select **Settings**.
3. Select **Pages** in the left-hand menu.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch **main** and folder **/(root)**, then select **Save**.
6. Wait for GitHub Pages to finish deploying. The site address should be:

   https://hsiu6708.github.io/ipad-weather-dashboard/

## Add to the iPad Home Screen
1. Open the published site in Safari on the iPad.
2. Tap the Share icon.
3. Choose **Add to Home Screen** if that option is available in the installed iOS version.

## Compatibility
The page uses plain HTML, CSS and ES5 JavaScript with XMLHttpRequest. It avoids modern JavaScript syntax and does not require an app installation.

## Attribution
Forecast data by [Open-Meteo](https://open-meteo.com/). Review [Open-Meteo's terms](https://open-meteo.com/en/terms) for applicable attribution and usage conditions.
