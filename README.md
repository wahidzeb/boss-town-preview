# Boss Town Tycoon: Shop Street preview (hidden, noindex)

Hidden test build of Boss Town v32 with **Shop Street**: four short tap-to-serve Shop Shift rounds
(Kedim's Slipper Shop, Balloon Shop, Laundry, Kite Shop) on the Town tab.

- URL: https://zaibgames.com/boss-town-preview/ (noindex, not in the sitemap, canonical points to /boss-town/)
- Own save key `bossTown.zaib.shopsPreview`; reads the live save once as a read-only starting point and never writes it.
- Service worker cache `boss-town-preview-v32`, scope /boss-town-preview/ only.
- Live game https://zaibgames.com/boss-town/ is unchanged until Zaib approves.
- Source: wahidzeb/zaib-games-source, boss-town-src (build-shops-preview.sh).
