# 🏕️ Camping Steroid

**Pack, water and food planned before the trailhead.**

Twelve calculators with real formulas, live results, favourites, copyable summaries and JSON import/export — in one file that runs entirely in your browser. Built for campers, hikers and vanlifers who want the number now, not another account.

![Camping Steroid](assets/hero.svg)

## Try it

Open `index.html`, or use the live page: https://m1000coder.github.io/camping-steroid/

Pick a tool, type your numbers, read the result. Star your favourites; they are remembered on this device only.

## The 12 tools

- **Pack weight share** (% of body weight)
- **Water needed** (litres)
- **Food weight** (kg)
- **Tent footprint** (m²)
- **Sleeping warmth margin** (°C)
- **Gas canister days** (days)
- **Hiking time (Naismith)** (hours)
- **Calories hiking** (kcal)
- **Sunset camp deadline** (hours left)
- **Rain tarp area** (m²)
- **Group cost split** (€/person)
- **Carry water weight** (kg)

## Honest limits

- Estimates from standard formulas and the assumptions shown in each field — verify critical values (safety, health, money) before acting.
- Nothing is uploaded: no account, no tracking, works offline after first load.
- Data lives in your browser's localStorage; export JSON to keep a copy.

## Run the tests

```bash
node tests/test.js
```
