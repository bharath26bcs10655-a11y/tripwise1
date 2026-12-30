# TripWise — Smart Travel Planner

A responsive single-page travel planner built with HTML, CSS and vanilla JavaScript.

## Run locally
Open `index.html` in a modern browser. Internet access is needed for Open-Meteo and Frankfurter API requests.

## APIs
- Open-Meteo Geocoding: destination search
- Open-Meteo Forecast: current conditions and 7-day forecast
- Frankfurter: currency conversion

## Features
- Debounced destination search and city selection
- Live weather, seven-day forecast, timezone/local time, sunrise and sunset
- Currency conversion with validation
- Saved trips, trip editing/renaming/deleting/duplicating
- Day-wise itinerary CRUD, category/date filters, cost totals
- Overlapping activity detection
- LocalStorage persistence, JSON export/import
- Destination comparison
- Light/dark theme and responsive layout

## Deploy with GitHub Pages
1. Create a public GitHub repository named `tripwise`.
2. Upload `index.html` and this README to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select `main` and `/ (root)`, then click **Save**.
6. After GitHub finishes publishing, your public URL will be `https://YOUR-USERNAME.github.io/tripwise/`.

## Data and limitations
Trips and activities are stored in browser LocalStorage and are not synced between devices. Weather and exchange rates are fetched from public APIs. No login, booking, backend database or payment features are included.
