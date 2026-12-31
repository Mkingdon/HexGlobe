# Hex globe

A dark, monochrome globe covered in hexagons (about 300 km across). Tap a hexagon to mark where you have been; it turns orange, the countries you have touched get a light outline, and the counter goes up. Drag to spin, pinch or scroll to zoom, tap **Countries** for the list and a search box.

Runs entirely in the browser. No account, no tracking, no server.

## Your progress

Everything is saved in your browser's local storage on that device. Nothing is sent anywhere.

- **Backup > Download backup** saves a small `.json` file of your globe.
- **Backup > Load backup** replaces the current globe with a backup file (with an undo for the last load).
- The same file moves your globe between phone and laptop.
- Clearing site data, or leaving the site unused for a long time on iPhone Safari, can erase browser storage, so download a backup now and then. The page shows how many changes are not yet backed up.

## Publish with GitHub Pages

1. Put these files in a new GitHub repository (GitHub Desktop: Add local repository, then Publish repository). Keep it public; GitHub Pages on a free account needs that.
2. On GitHub: **Settings > Pages > Build and deployment**. Source: **Deploy from a branch**. Branch: `main`, folder `/ (root)`. Save.
3. After a minute the site is at `https://<your-username>.github.io/<repo-name>/`.

To try it locally, run `python3 -m http.server` in this folder and open `http://localhost:8000`. Opening `index.html` straight from disk will not work because the map files are loaded with `fetch`.

## Files

- `index.html`: the whole app
- `world.json`, `low.json`: country outlines (Natural Earth via [world-atlas](https://github.com/topojson/world-atlas), 1:50m and 1:110m)
- `vendor/`: [d3](https://d3js.org), [topojson-client](https://github.com/topojson/topojson-client) and [h3-js](https://github.com/uber/h3-js), bundled so the page has no external requests. Their licences are alongside.

## Notes

Country names come from the map data. Overseas territories count as their parent country's outline when you mark a hexagon there, and a hexagon that crosses a border lets you choose which countries to count.

Licence: MIT (see `LICENSE`).
