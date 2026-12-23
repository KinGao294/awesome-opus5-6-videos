# Opus 5.6 video by @mrawais_

[Original post](https://x.com/mrawais_/status/2135286729120927997)

- **Author:** [@mrawais_](https://x.com/mrawais_)
- **Followers:** 84
- **Posted:** 2026-12-22 16:10 (北京时间)
- **Metrics:** 25 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The screens, copy, route and dawn change come from the frames; the Melbourne data, roughly 25,000 real buildings, accurate December sunrise and in-house chauffeur brand come from the post. The rendering stack is a guess, though the OpenStreetMap credit is visible.

## 反推 prompt

~~~text
Design and build a working prototype of a driver app for our chauffeur and limo brand, Chauffeurly. Mobile web, phone-sized, shown inside a thin black device frame. The map must be a real 3D Melbourne that I can drive through from pickup to the airport.

Map: use OpenStreetMap data for actual streets and extrude about 25,000 real building footprints with their heights. Render with WebGL. Roads carry moving streams of tiny headlights and tail lights. Show the OpenStreetMap attribution. The active route is a thick pale-yellow ribbon lying on the road. Our car is a dark executive sedan with glowing tail lights.

Light: compute the sun position for Melbourne in December from the in-app clock. The job starts at 5:11 am in deep navy night with amber streetlights and lit windows. By 5:33 the city is blue-violet, and by 5:45 it is pale daylight. The interface switches from dark to light theme when the sun is up.

Flow:
1. Job offer over a tilted city view: a card with a yellow outline, a Chauffeurly tag, a countdown ring, "A$180.00", "Today, 5:20 am", pickup "3 mins (1.7 km) away, Riverside Quay, Southbank", trip "25 mins (27 km), Melbourne Airport, Terminal 4", chips "Booked ahead" and "Collect A$180.00", and a full-width yellow "Accept job" button.
2. Pickup, then navigation: a top banner with turn arrow, distance and road (West Gate Fwy, Tullamarine Fwy). Bottom sheet with minutes and km left, "Driving Sarah to the airport", the destination, cash to collect, message and call buttons, and a slide-to-confirm "Finish trip" control. Round safety and recenter buttons float above the sheet.
3. Arrival: "20 m, Terminal 4", the sheet reads "You are here", and the car pulls into a marked bay beside the terminal road.

Camera: close chase view on the freeway, higher overview on long stretches, low three-quarter view at arrival, always moving between them with smooth easing.

Style: charcoal surfaces, one soft yellow accent (#F1E58A), rounded geometric sans, large numerals, generous touch targets. Include an autoplay demo with time compression as well as manual driving, and keep ETA, distance, clock and car position in sync.
~~~
