# Clementi Town Simulator on Vercel

A static site (no build step, no server): landing page, map (31 days), reports, resident lookup.

## Deploy
1. Install the CLI once: `npm i -g vercel`
2. In this folder run `vercel login`, then `vercel --prod`.
   Answer "No" to "Want to modify these settings?". vercel.json already sets the output folder to `site`.
Or push this folder to a GitHub repository and import it at vercel.com/new (no framework, no build command).

## Size
About 73 MB, 102 files. The Hobby plan allows this, but a CLI upload close to 100 MB can fail, so leave room
if you add data. The map downloads about 3 MB for each day you open, and the lookup about 100 KB per household group.

## Layout
- site/index.html           landing page
- site/map/                 map viewer, data/core.bin, routes.bin, d01..d31.bin (one day each, gzip inside)
- site/dashboard/           reports page, data/*.csv, d3.min.js
- site/people/              resident lookup, data/sNN.json.gz (households grouped by 1,000)

All residents are synthetic. Map data © OpenStreetMap contributors.
