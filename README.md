# Weather Now — Live City Weather

A lightweight browser weather app that retrieves current conditions for a searched city or a location shared with the browser. It uses Open-Meteo, so no API key is required.

## Features
- Search for a city using Open-Meteo Geocoding.
- Display current temperature, feels-like temperature, humidity, precipitation, wind speed and a weather description.
- Optionally request device location after the visitor selects **Use my current location**.
- Show loading, permission, lookup and network-error messages.

## Run locally
```bash
git clone https://github.com/sharau09/Weather-app.git
cd Weather-app
python -m http.server 8000
```
Open http://localhost:8000/weatherapp.html. City search works without location permission. Browser geolocation generally requires HTTPS or localhost and explicit user consent.

## How it works
The app resolves a city name to coordinates through the Open-Meteo geocoding API, requests current conditions from the forecast API, and renders the returned values in the page.

## Tech
HTML · CSS · JavaScript · Fetch API · Browser Geolocation · Open-Meteo

## Scope
This is a single-page current-weather experience, not a multi-day forecasting platform. It requires an internet connection and availability of the Open-Meteo services.

## Author
**Sharau Jagtap** · [GitHub](https://github.com/sharau09)
