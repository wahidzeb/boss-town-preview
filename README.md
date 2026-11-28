# Boss Town Tycoon: road preview (hidden, noindex)

Hidden test build of Boss Town (the plain v36 tycoon) with a busier road. Visual changes only.

- URL: https://zaibgames.com/boss-town-preview/ (noindex, not in the sitemap, canonical points to /boss-town/)
- More kinds of vehicles (cars, taxis, vans, buses, trucks, ice-cream truck, motorbikes, scooters, bicycles), zebra crossings where cars stop for people, and varied people on both pavements.
- Own save key `bossTown.zaib.roadPreview`; reads the live save once as a starting point and never writes it.
- Service worker cache `boss-town-preview-v37`, scope /boss-town-preview/ only.
- Live game https://zaibgames.com/boss-town/ is unchanged until Zaib approves.
- Source: wahidzeb/zaib-games-source, boss-town-src (build-road-preview.sh).
