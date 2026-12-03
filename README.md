# Glider forecast

Two single-file web pages that turn Open-Meteo model data into soaring forecast maps for a task area. No server, no installs, no accounts. Everything runs in your browser.

| Page | File | Use it for |
|---|---|---|
| Planning | `index.html` | On a laptop before flight. Load a task and step through hour-by-hour maps, today and up to 16 days ahead. |
| In-flight | `flight.html` | On a phone in the air. Shows the model's current conditions around your GPS position, using very little mobile data. |

If this repository is published with GitHub Pages, the pages are at:

- `https://YOUR-NAME.github.io/YOUR-REPO/` (planning)
- `https://YOUR-NAME.github.io/YOUR-REPO/flight.html` (in-flight)

## Planning page

- Drag and drop a task file (`.tsk`, `.cup`) or a CSV of `name, lat, lon` with coordinates in degrees/minutes/seconds. You can load a `.tsk` and a `.cup` together (select both in the file picker, or drop both at once): the task comes from the `.tsk` and the waypoint names come from the `.cup`.
- Maps: thermal top, cloudbase, thermal strength (with stipple for the buoyancy/shear ratio), winds, CAPE.
- Switch between height above ground (AGL) and above sea level (ASL), set the colour range and banding, and add roads, towns, rivers and lakes.
- Choose the margins around the task, or centre on your GPS position.
- Rain and storms: **Rain** (mm in the hour up to the time shown), **Rain chance** (model probability) and the existing **CAPE** map for storm and overdevelopment risk. The day summary adds the total forecast rain from 0900 to 1800 and the highest rain chance for each day. These are forecasts, not live radar, so they cannot show what is falling right now.
- Radar: a **Radar** button overlays the latest observed rain radar from [RainViewer](https://www.rainviewer.com/) on the map (off by default). **Radar loop** plays the past two hours. Radar shows what is falling now, not the forecast hour you have selected, so it is hidden (and the loop disabled) for any map more than one hour ahead. Radar tiles are small pictures loaded from RainViewer, and coverage and detail are limited. Check RainViewer's terms if you share this page, and keep their attribution.
- Wind display: **Wind style** cycles arrows, feather barbs (staff into the wind, half feather 5 kt, full 10 kt, flag 50 kt) and numbers (direction the wind comes from / speed in kt, for example 330/12). **Wind on other maps** overlays 10 m or 5000 ft wind in that style on the thermal, cloudbase and other maps.
- Saving Open-Meteo credits: **Hold data** (on by default) means changing the margins, task, waypoints or centre never fetches a forecast by itself, and the page reuses the forecast saved in your browser when it opens. **Redraw map (no new data)** re-applies margins, task and waypoints to the forecast already loaded. Only **Refresh data** asks Open-Meteo for a new forecast. If your new area extends beyond the data already loaded, the page says so and repeats the edge values until you refresh. Changing the forecast range or Compare models also waits for Refresh data.
- Compare models: loads Open-Meteo best match (ECMWF 9 km over most of Australia), ICON and GFS. Shows their mean, each model on its own, and two spread maps (thermal top, thermal strength) where high values mean the models disagree. It uses about three times the data of a normal load, and the status line estimates how much of Open-Meteo's free daily allowance a load used.
- Surface temperature: a **Surface temp** map (2 m air temperature in degrees C, the model's value for the hour shown) and a Max surface temp column in the day summary. It needs a fresh forecast after you update the file, so press Refresh data once.
- Day summary: a table with one row per forecast day at the task centre (or your position in Centre mode): peak thermal top, peak thermal strength and its hour, cloudbase and 5000 ft wind at 14:00, peak CAPE, and (with Compare models on) how well the models agree. Click a row to show that day.
- Animation: **Play** steps through the hours of the chosen day, or through every day (**Play: all days**). It pauses briefly at the end of each loop. Choose slow, medium or fast. Space plays or pauses, and the left and right arrow keys step one hour. While it plays, auto-stretch is switched off so the colours stay fixed, and it comes back on when you pause.
- Works on a phone, and keeps the last forecast so it still opens offline.
- Plan a task by clicking: press **Plan task**, then click the map to add turnpoints. A click near a waypoint or town snaps to it and uses its name; elsewhere the point is named from the nearest known place, e.g. *Dubbo-North*. Click a point to select it, then click the map to move it; click on a leg to insert a point; names and radii are editable in the table, which lists each leg's length, track and the running total. **Close loop** finishes at the start, **Undo** steps back, and **Save .tsk / .cup** exports the task for XCSoar or SeeYou (waypoint altitudes are written as 0). Lengths are centre to centre. The map view is held while planning; use the margin boxes for more room.
- **Satellite** button: cycles off, colour, infrared. It overlays the latest cloud picture from Japan's Himawari-9 satellite (JMA public web tiles), about 10 minutes old, drawn semi-transparent over the forecast map so you can compare forecast cloud with real cloud. Colour is only useful in daylight; infrared works day and night and shows cold (high) cloud as bright. Resolution is about 4 km per pixel, so it shows cloud fields, not individual cumulus. Like radar it is observed, so it is hidden for maps more than 1 hour ahead. Each image is about 15-20 KB per tile and a map needs a few tiles. Credit: Japan Meteorological Agency.
- Time-matched planning: set a take-off time and a speed in the plan panel. Each point gets an ETA, and in **auto** mode the map switches to the hour of the point you add or select (take-off 12:00 at 100 km/h, first turnpoint 110 km away: the map shows 13:00). Set it to **manual** to hold the hour yourself. The product and hour buttons are repeated in the plan panel, so you can flick between, for example, thermal top and cloudbase for the same point without scrolling.
- **Margins −/+** widen or narrow all four margins by 25 km, and **50** resets them. The default is now 50 km on each side (margins you saved earlier are kept). Typing in the boxes still works.
- **Cumulus** map: the thermal top divided by the estimated cloudbase. Grey (under 1) means the thermals should top out below the condensation level, so blue. Above 1 cumulus should form: green is a few small cumulus, yellow to orange is increasingly deep cloud, and red (about 2 or more) points to spreading out or overdevelopment, so check it against CAPE and the rain maps. This is the same idea as the cumulus-potential charts in RASP-style forecasts, built from the model's temperature and dew point. It does not use the model's own cloud cover, which is poor for small cumulus, and real bases are often higher than the surface-parcel estimate in dry air.

## In-flight page

- Opens on your GPS position and shows a small map (20, 40, 60 or 100 km half-width) with a glider symbol.
- Tabs for Now, +1h and +2h. A **Radar** button (always off when the page opens) overlays the latest observed radar, which adds roughly 8 KB per map tile, a few tiles at most, and refreshes at most every 10 minutes while it is on. A **Barbs** button shows 10 m or 5000 ft wind barbs on any map. A **Cumulus** map (thermal top divided by cloudbase, over 1 means cumulus should form) is included. A **Surface temp** map and card are included too. A **Satellite** button (off, colour, infrared) works the same way as on the planning page and is off when the page opens. Values at your position: thermal top, cloudbase, surface temperature, cumulus ratio, thermal strength, shear, winds and CAPE.
- One data request of about 17 KB, refreshed only when the data is over 20 minutes old or you have moved a long way. Shows how much data it has used.
- Keeps the last data and shows it when you have no signal.
- Shows the task you last loaded on the planning page, if both pages are hosted on the same site.
- Needs location permission for the site, and an `https` address (GitHub Pages provides this).

## How the numbers are made

Data comes from the free [Open-Meteo](https://open-meteo.com/) forecast API. These are derived estimates, not direct model outputs:

- **Thermal top (planning page)** is found from the temperature profile: a parcel 0.5 K warmer than the surface air is lifted on a dry adiabat until it is no longer warmer than the model's air. The calculation uses the model's pressure-level temperatures, so it is coarse (a few levels). If a model gives no pressure levels it falls back to the model's boundary layer depth. The 0.5 K is a judgement, not a measured value, so check it against what you find in flight.
- **Cloudbase** is estimated as 125 m per degree of temperature minus dew point.
- **Thermal strength** is the convective velocity scale W*, from the thermal top (planning page) or the model's boundary layer depth (in-flight page) and the surface heat flux. The two pages can therefore differ a little.
- **Shear (buoyancy/shear ratio)** is an approximation from the wind difference between the surface and 850 hPa. The thresholds are not the same as those used by RASP or SkySight, so do not compare them directly.
- **Ground height** is the model's own elevation, not a terrain model, so it can be well off in hilly country.

## Limits

- The model grid is roughly 10 to 25 km. It cannot see individual ridges, paddocks or small towns, and zooming in does not add detail.
- Model runs are typically several hours old, and "Now" is a forecast for the current hour, not an observation.
- Forecasts more than about 8 days out are low confidence.
- Indicative only. Do not rely on this page for flight safety decisions, and use your flight computer and official forecasts to navigate and plan.
- Not tested in every browser. Developed and checked in Chrome. Intended for Firefox on Android.

## Setting this up on GitHub Pages

1. Create a public repository.
2. Upload the planning page as `index.html` and the in-flight page as `flight.html` (**Add file > Upload files**; on an empty repository use the "uploading an existing file" link).
3. Go to **Settings > Pages**, set the source to **Deploy from a branch**, branch **main**, folder **/ (root)**, and save.
4. After a minute or two the pages are live at the addresses above.

To update a page, upload the new file with the same name and commit it. Pages rebuilds in a minute or two.

## Privacy

- Your task and settings are stored only in your own browser (local storage and IndexedDB).
- Your GPS position is used on your device. The weather requests send only rounded grid coordinates around you to Open-Meteo.
- The repository is public, so do not upload anything you do not want others to see.

## Credits and licences

- Weather data: [Open-Meteo](https://open-meteo.com/) (free for non-commercial use, with attribution; check their terms).
- Roads, towns, rivers and lakes: [Natural Earth](https://www.naturalearthdata.com/), public domain.
- The glider symbol is a self-drawn lookalike, not copied from XCSoar.

Choose a licence for your own code when you share this (for example MIT) and add it as a `LICENSE` file.
