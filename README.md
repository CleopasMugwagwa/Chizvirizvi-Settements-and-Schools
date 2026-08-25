# Chizvirizvi Settlement Survey Dashboard

Interactive web dashboard for point settlement data (households, farm houses, and places of worship) in the Chizvirizvi area, built for the Geo App Development module.

## What it does

- Fetches two GeoJSON files at runtime with `fetch()`: `chizvirizvi_settlements.geojson` (2,315 points) and `secondary_schools_chizvirizvi.geojson` (24 points, filtered from a national schools dataset to the Chizvirizvi extent)
- Clusters settlement points for performance, colour-coded by ward (7 wards + unassigned)
- Filter by ward, search by ward number, toggle church landmarks and the secondary schools layer on/off independently
- Click any point (settlement, church, or school) for its details and coordinates
- Responsive: sidebar becomes a swipe-up drawer on mobile

## Data note

`Secondary_Schools.geojson` is a national dataset (1,339 schools, no province/district attributes populated). It's filtered here to the ~24 schools falling within the Chizvirizvi bounding box, with only `name` and coordinates kept, since that's what the dashboard needs.

## Tech

Plain HTML/CSS/JS, Leaflet.js + Leaflet.markercluster (via CDN), CARTO dark basemap. No build step, no dependencies to install.

## Run locally

You can now open `index.html` directly by double-clicking it — it will detect that `fetch()` is blocked on `file://` and automatically use the copy of the data embedded in the page instead. No server required for a quick check.

For the full experience (and to match how it'll behave once deployed), running a local server is still recommended:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy

### 1. Push to GitHub
```bash
git init
git add .
git commit -m "Chizvirizvi settlement dashboard"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

### 2. Deploy on Netlify
1. Go to [app.netlify.com](https://app.netlify.com) → **Add new site** → **Import an existing project**
2. Connect GitHub, pick this repo
3. Build command: leave blank. Publish directory: leave blank (or `.`)
4. Click **Deploy** — Netlify gives you a live link in under a minute

Send the Netlify URL (e.g. `https://your-site-name.netlify.app`) to your lecturer.
