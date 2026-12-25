# Honeymoon road trip planner

A single-page, day-by-day road trip planner: stops, stays, drive times, costs and a live map.

- `index.html` is the whole app, with its libraries and fonts included.
- Map: OpenFreeMap and Esri. Routes: OSRM. Search: Photon, Open-Meteo and Nominatim.
- Trips stay in the browser. Optional sync stores `trip.json` in a separate **private** repository, using a fine-grained GitHub token limited to that repository. Never commit a token here.
