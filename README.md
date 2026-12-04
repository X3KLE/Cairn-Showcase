# Cairn

Know the ground before you go. Cairn is an outdoor map for hikers and explorers, built entirely on open data.

**Made by [X3KLE](https://github.com/X3KLE)** · [Open the live site](https://cairn-gold-seven.vercel.app)

![Cairn's home page](images/home.png)

## What it does

- **Seven map styles**, including topographic, satellite, terrain and an outdoor style that brings out trails and water.
- **Outdoor layers** for trails, public land, forest roads and shaded hills.
- **A tilted 3D view** to see the shape of the land.
- **Search** by place name or coordinates.
- **Route planning** on foot, by bike or by car, with elevation.
- **Weather and alerts** from the National Weather Service.
- **Saved places, routes and collections**, private share links, and GPX import and export.
- **No account needed** to use the map. Saving needs one.

| Yosemite Valley with the layers panel | The same area from above, tilted |
|---|---|
| ![Topographic map of Yosemite Valley](images/map-layers.png) | ![Tilted satellite view of Yosemite](images/satellite-3d.png) |

## How it's built

```mermaid
flowchart LR
  A["Map and pages<br/>React and MapLibre"] --> B["26 API routes<br/>Next.js"]
  B --> C["Database<br/>PostgreSQL and PostGIS"]
  B --> D["Guarded client<br/>and cache"]
  D --> E["USGS, Forest Service,<br/>NOAA, OpenStreetMap"]
```

- **Front end:** Next.js and React with a MapLibre map, and a set of buttons, menus, dialogs and panels built for this app.
- **Back end:** 26 API routes for search, routes, trails, weather, elevation, tiles, saved data and sharing.
- **Database:** PostgreSQL with PostGIS, which understands shapes and distances, so "what's in this part of the map?" is quick to answer.
- **Accounts:** email and Google sign-in, email verification, password reset, a list of signed-in devices, and account deletion.
- **Swappable sources:** each kind of map data sits behind a common interface, so one supplier can be replaced without touching the rest.

## The hard parts

**Not being tricked into attacking itself.** A server that fetches web addresses can be fooled into reaching private systems. Every outside request in Cairn goes through one client. It allows only approved sites, checks where each address really leads, rechecks every redirect, and limits time and size. A code rule blocks anything that tries to go around it.

**Never getting a surprise bill.** Map services can get expensive fast. A circuit breaker counts requests to each one and stops at the free limit. The app then switches that feature off instead of spending money.

**Being honest about trail data.** Some forests publish which uses a trail allows, and some don't. Showing a blank as "nothing allowed" would be wrong, so Cairn treats "not published" as its own answer.

**Being kind to free services.** One elevation profile can need about 128 lookups. Cairn saves the answers for as long as the facts stay true: a year for the height of the ground, a week for a route. It stores a scrambled version of each search, never the words.

## Testing

There are 430 automated tests. In the last recorded run, the 294 that don't need a database passed. The other 136 need a real one and were skipped in that run. One test finds every API route in the project and fails if it's missing a login check or a rate limit. Others feed in malicious GPX files, and check that one person can't open another's data.

## Where it stands

The map is live and still being worked on. One known bug: on some map styles the "Loading map…" message stays on screen after the map has loaded, as you can see above. For this page I checked the public map, not the features behind sign-in.

## Built with

Next.js, React, TypeScript, Tailwind CSS, MapLibre, Prisma, PostgreSQL, PostGIS, Better Auth, Vitest and Playwright, hosted on Vercel.

Map data comes from the USGS, the USDA Forest Service, NOAA and OpenStreetMap contributors, with satellite images from Esri.

---

Made by [X3KLE](https://github.com/X3KLE), with help from AI coding tools including Claude. The code is private; this page is a showcase. See [all my projects](https://github.com/X3KLE/X3KLE).
