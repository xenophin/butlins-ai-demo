# Holiday Finder — concept demo

Static concept prototype of a natural-language holiday finder with an AI concierge.

- `index.html` — self-contained demo (sample data, no network calls)
- `live.html` — same UI, driven by URL parameters:
  - `?data=<JSON feed URL>` — live breaks inventory
  - `&api=<endpoint URL>` — optional AI endpoint for intent parsing + concierge (falls back to on-device parsing when absent)
- `data/breaks.json` — example inventory feed

All prices, availability and figures are illustrative. Not affiliated with or endorsed by Butlin's Skyline Ltd.
