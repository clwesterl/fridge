# fridge

Chad and Nadia's home inventory, hosted on GitHub Pages at https://clwesterl.github.io/fridge/. The same tabs
sit at the top of every page:

- **Wine**: what's in our 6 × 3 wine fridge, where each bottle sits, tasting notes and ratings, and a Finished
  list that counts how many times we've had each wine. Its **Sunshine Wine Club** subtab
  (https://clwesterl.github.io/fridge/club.html) has every wine from our monthly club pickups, with the club's
  notes and our ratings.
- **Whiskey**: scotch and other whisky, with each distillery pinned on a map.
- **Bourbon**: bourbon, rye and other American whiskey, grouped by brand.
- **Spices** (https://clwesterl.github.io/fridge/spices.html): every jar on the spice shelves, by shelf and brand,
  with the date each new one was added.

The data lives in a private repo and is read and written with a GitHub access token saved in each browser.
See [CLAUDE.md](CLAUDE.md) for how it all works.

Maps use [Leaflet](https://leafletjs.com) 1.9.4 (BSD-2, vendored in `vendor/leaflet/`) with OpenStreetMap tiles
(© OpenStreetMap contributors).
