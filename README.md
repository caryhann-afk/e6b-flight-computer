# E6B Flight Computer

Installable web app (PWA) version of the E6B flight computer. Works offline once loaded.

Tools: wind triangle (heading/groundspeed), find winds aloft, crosswind/headwind components,
time-speed-distance, fuel, true airspeed, pressure/density altitude, climb/descent planning,
cloud base estimate, and unit conversions.

Static site: no build step. Hosted on Cloudflare Pages from this repo.
When you change files, bump `VERSION` in `sw.js` so installed copies pick up the update.
