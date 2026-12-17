# Source: Open-Meteo

## Basic information
Free weather API, no key needed. JSON.
- Docs: https://open-meteo.com/en/docs
- History: https://open-meteo.com/en/docs/historical-weather-api

## Data we use
Solar radiation, wind speed, temperature for Warszawa, Radom, Płock.

## Grain and time
1 hour. Need to check how DST day looks with timezone=Europe/Warsaw.

## Known traps
Weather is hourly, prices are 15 min, so they need to be aligned before join.
