# Source: PSE

## Basic information
Public API from PSE, no key needed. JSON, filter by day with business_date.
- API: https://api.raporty.pse.pl/api/
- Old data (before 2024-06-14): https://www.pse.pl/raporty-historyczne

## Reports we use
| Report | What | Why |
|---|---|---|
| rce-pln | energy price (PLN/MWh) | settlement, price analysis |
| his-wlk-cal | PV, wind, demand | OZE share |

## Grain and time
15 min, 96 rows per day. 

## Availability and freshness
Prices for tomorrow come out the day before afternoon. Data can be republished later (corrections).

## Known traps
- API changed to v2 in June 2025
- PV and wind are in MW (power), not MWh
