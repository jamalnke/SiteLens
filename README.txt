# SiteLens

**Site inspection and audit recorder for facilities management.**

SiteLens replaces manual inspection reports. Record issues, photos and GPS locations on site from your phone, then export a finished Excel audit report in one tap. There is no typing up notes, no pasting photos and no formatting after the inspection.

It is a Progressive Web App (PWA): it installs on a phone or desktop, works offline, and keeps all data on the device.

---

## Features

**Inspections**
- Create an inspection with site/area name, date and auditor name
- Add any number of observations, each with location, issue description and remarks
- Everything autosaves as you type, including a half-finished observation
- Mark an inspection as Draft or Completed

**Photos and markup**
- Up to 3 photos per observation, from the camera or the gallery
- Photos are compressed to JPEG (max 1600 px) to keep storage small
- Markup editor to highlight the problem:
  - Circle, Arrow and Pen tools in red, yellow or white
  - Move tool to drag shapes and resize them with handles
  - Undo, Delete shape and Clear
- Markups are saved into the photo, and the original is kept so you can edit again later

**Location**
- **Capture GPS** listens for up to 25 seconds and keeps the most accurate reading. It stops early at ±5 m, and shows live accuracy (Good, Fair or Low)
- **Pick on map** lets you tap the map or drag a pin to the exact spot, with Street and Satellite views and a My location button

**Reference numbers**
- Audit reference format: `AUD-YYYY-MM-NNN`, for example `AUD-2026-12-001`
- The serial restarts at 1 every month, based on the inspection date
- The SL (serial) number restarts at 1 in every inspection

**Records and dashboard**
- Home dashboard with totals, recent records and inspection history
- Records screen with filters by reference, location, auditor and date

**Excel report**
- Preview before download, then export to `.xlsx`
- A4 landscape layout, with a slim title: *Site Inspection and Audit Report - Site Name*
- Columns: SL, Audit Ref, Location (with GPS), Issue Description, Photos, Closeout Photo, Remarks
- Photos are stacked in one column, each labelled Photo 1, 2, 3, and fitted inside its own cell
- A marked area for the closeout photo to be added after rectification
- Falls back to a CSV file if Excel export is not available

**Backup**
- Download a full backup as JSON and restore it later
- Rolling autosave copy with Recover Previous Autosave
- Reset / Clear Data to start fresh

---

## Using the app

1. Open **New** and fill in the site/area, date and your auditor name.
2. Tap **Add Observation**. Enter the location and description.
3. Add up to 3 photos and use the ✎ button on a photo to circle or arrow the issue.
4. Capture the GPS position, or use **Pick on map**.
5. Save the observation. Repeat for every issue.
6. Tap **Preview / Export Excel**, check the preview and download the report.

---

## Tech

- Plain HTML, CSS and JavaScript in a single `index.html`, with no build step
- Data stored in the browser with IndexedDB (database `auditpro`, store `k`)
- [ExcelJS](https://github.com/exceljs/exceljs) for `.xlsx` export (loaded from a CDN)
- [Leaflet](https://leafletjs.com/) for the map picker (bundled in `vendor/leaflet`)
- Service worker and web manifest for install and offline use

## Project structure

```
index.html            the whole app
sw.js                 service worker (offline cache)
manifest.json         PWA manifest
icons/                app icons
vendor/leaflet/       bundled Leaflet library
```

---

## Run locally

The app is static, so any simple web server works. From the project folder:

```
python -m http.server 8080
```

or

```
npx serve -l 8080
```

Then open `http://localhost:8080`.

## Deploy

Upload the project files to any static host that serves over HTTPS, such as GitHub Pages. `index.html` must be at the top level of the site.

**HTTPS is required** for GPS, camera access and installing the app (`localhost` also counts as secure for testing).

To install: open the site in Chrome or Edge and use *Install app* (desktop) or *Add to Home screen* (Android).

## Updating the app

When you change any file, change `CACHE_NAME` in `sw.js` (for example `sitelens-v6` to `sitelens-v7`). This makes installed copies download the new version.

---

## Good to know

- **Your data stays on your device.** Nothing is uploaded anywhere. Clearing browser data deletes it, so download a backup regularly and before changing domains.
- **Internet is needed** for the first Excel export (ExcelJS loads from a CDN) and for map tiles in Pick on map. Everything else works offline. To make Excel export work fully offline, download `exceljs.min.js` into `vendor/` and load it with a local `<script>` tag.
- **GPS accuracy** depends on the device. For best results, use it outdoors with high-accuracy location turned on. Indoors, use Pick on map with the Satellite view.

## Credits

Map library: Leaflet (BSD-2-Clause). Map tiles: OpenStreetMap contributors and Esri.
