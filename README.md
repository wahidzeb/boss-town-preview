# Boss Town Tycoon: Shop Street preview (hidden, noindex)

Hidden test build of Boss Town v32 with **Shop Street**: four short tap-to-serve Shop Shift rounds
(Kedim's Slipper Shop, Balloon Shop, Laundry, Kite Shop) on the Town tab.

- URL: https://zaibgames.com/boss-town-preview/ (noindex, not in the sitemap, canonical points to /boss-town/)
- Own save key `bossTown.zaib.shopsPreview`; reads the live save once as a read-only starting point and never writes it.
- Service worker cache `boss-town-preview-v32`, scope /boss-town-preview/ only.
- v33 (2026-11-26, Zaib OK 23:16-23:17): Moon Base first unit 5e15 -> 5e14 only; Shop Street order Kite, Balloon, Slipper, Laundry; one-time Town update note (save flag un); Star Manager training x2 per business (price = manager x1e8, save field mx); soft chime when a power-up appears.
- Live game https://zaibgames.com/boss-town/ is unchanged until Zaib approves.
- Source: wahidzeb/zaib-games-source, boss-town-src (build-shops-preview.sh).
