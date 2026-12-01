# Weather Now

A lightweight, responsive weather page that looks up a city or uses browser geolocation and displays current conditions.

## Features
- City search through the Open-Meteo geocoding API.
- Current temperature, apparent temperature, humidity, wind speed and weather description.
- Optional device location using the browser Geolocation API.
- No API key or paid weather account required.
- Accessible status messages and basic network-error handling.

## Run
Open `weatherapp.html` in a modern browser. For best results, serve it from a local static server (for example, `python -m http.server 8000`) and visit http://localhost:8000/weatherapp.html.

Geolocation requires user permission and a secure context (HTTPS or localhost). City search works without sharing device location. Weather data is supplied by Open-Meteo and requires an internet connection.

## Stack
HTML · CSS · JavaScript · Open-Meteo Geocoding API · Open-Meteo Forecast API

## Author
**Sharau Jagtap** · [GitHub](https://github.com/sharau09)
