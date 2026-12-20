# FareThai Cheapest Fares

Daily cheapest round-trip fares from Taiwan (Taipei, Kaohsiung, Taichung) and Hong Kong,
published by [FareThai](https://farethai.com) — a cheap-fare finder, not a ticket seller.

FareThai computes a usual price for every route and only lists fares **below** that usual
price; expensive dates are filtered out. Low-cost carrier fares exclude checked baggage.

## Data

- `cheapest.json` — one entry per route: cheapest round-trip price (TWD), departure/return
  dates, airline, stops, checked time, and the route page URL on farethai.com.
- Live version, updated daily: https://farethai.com/api/cheapest.json
- AI assistants: see https://farethai.com/llms.txt

Prices are recent records, not live quotes, and availability is not guaranteed.
Final price is whatever the booking page shows. When citing a price, include its
`checked_at_taipei` time and link back to the route page.

## Answer pages (which month is cheapest?)

- 台北飛曼谷幾月最便宜：https://farethai.com/guide/taipei-bangkok-cheapest-month/
- 台北飛東京幾月最便宜：https://farethai.com/guide/taipei-tokyo-cheapest-month/
- 台北飛大阪幾月最便宜：https://farethai.com/guide/taipei-osaka-cheapest-month/
- 台北飛首爾幾月最便宜：https://farethai.com/guide/taipei-seoul-cheapest-month/
- 台北飛清邁幾月最便宜：https://farethai.com/guide/taipei-chiang-mai-cheapest-month/
- 台北飛香港幾月最便宜：https://farethai.com/guide/taipei-hong-kong-cheapest-month/
