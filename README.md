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

- Drag and drop a task file (`.tsk`, `.cup`) or a CSV of `name, lat, lon` with coordinates in degrees/minutes/seconds.
- Maps: thermal top, cloudbase, thermal strength (with stipple for the buoyancy/shear ratio), winds, CAPE.
- Switch between height above ground (AGL) and above sea level (ASL), set the colour range and banding, and add roads, towns, rivers and lakes.
- Choose the margins around the task, or centre on your GPS position.
- Wind barbs: a button cycles 10 m, 5000 ft and off. Barbs (staff into the wind, half feather 5 kt, full 10 kt, flag 50 kt) show on every map, and replace the arrows on the wind maps.
- Animation: **Play** steps through the hours of the chosen day, or through every day (**Play: all days**). It pauses briefly at the end of each loop. Choose slow, medium or fast. Space plays or pauses, and the left and right arrow keys step one hour. While it plays, auto-stretch is switched off so the colours stay fixed, and it comes back on when you pause.
- Works on a phone, and keeps the last forecast so it still opens offline.

## In-flight page

- Opens on your GPS position and shows a small map (20, 40, 60 or 100 km half-width) with a glider symbol.
- Tabs for Now, +1h and +2h. A **Barbs** button shows 10 m or 5000 ft wind barbs on any map. Values at your position: thermal top, cloudbase, thermal strength, shear, winds and CAPE.
- One data request of about 17 KB, refreshed only when the data is over 20 minutes old or you have moved a long way. Shows how much data it has used.
- Keeps the last data and shows it when you have no signal.
- Shows the task you last loaded on the planning page, if both pages are hosted on the same site.
- Needs location permission for the site, and an `https` address (GitHub Pages provides this).

## How the numbers are made

Data comes from the free [Open-Meteo](https://open-meteo.com/) forecast API. These are derived estimates, not direct model outputs:

- **Cloudbase** is estimated as 125 m per degree of temperature minus dew point.
- **Thermal strength** is the convective velocity scale W*, from the boundary layer depth and surface heat flux.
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
