SiteLens — Netlify Deployment Package
=====================================

How to Deploy on Netlify:
1. Go to https://app.netlify.com/drop
2. Drag and drop this ZIP file (or its unzipped folder) into the upload area.
3. Wait a few seconds for Netlify to publish your live HTTPS URL.
4. Open the HTTPS URL on desktop or Android Chrome (tap "Add to Home screen" to install as a PWA).

Notes:
- HTTPS is required for GPS geolocation, rear-camera capture, and PWA installation.
- All inspection records and photos stay privately in the browser via IndexedDB (database: auditpro, store: k).
- Use Settings -> Download Backup regularly before changing domains or clearing browser data.
- Photos: max 3 per observation, with circle/arrow/pen markup. Ref format: AUD-YYYY-MM-NNN.
- Location: Capture GPS keeps the best reading for up to 25s; "Pick on map" uses the bundled Leaflet (vendor/leaflet) with OpenStreetMap or Esri satellite tiles (internet needed for tiles).
- ExcelJS is loaded via CDN for .xlsx exports with an automatic CSV fallback if offline.
  (Optional: To bundle ExcelJS 100% offline, copy vendor/exceljs.min.js from your older ZIP and add a local <script src="vendor/exceljs.min.js"></script> tag.)
