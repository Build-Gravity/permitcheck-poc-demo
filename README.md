# PermitCheck BC — POC Demo

Sales demo for Adam Morris (Plans.io). Shows BC address → parcel boundary → zoning panel.

---

## How to Open

**Option A — Local server (recommended, avoids CORS issues):**
```bash
npx http-server . -p 8080 --cors
# open http://localhost:8080
```

**Option B — Python:**
```bash
python -m http.server 8080
# open http://localhost:8080
```

**Option C — File directly:** Open `index.html` in Chrome. Some APIs may not load due to browser CORS restrictions on `file://` URLs. Use a local server for the demo.

---

## Demo Script (for Adam)

1. Open the app — clean "PermitCheck BC" header with "Powered by Plans.io"
2. Click the **Kelowna** chip to auto-fill a demo address
3. Watch it geocode, fetch the parcel boundary (blue polygon on map), and load zoning
4. Show the **R1 — Single Family Residential** zone + setback grid (front 7.5m, rear 7.5m, side 1.2m)
5. Point to the **"Likely Approvable"** green badge
6. Click **"Request Permit Documents"** → shows Plans.io contact modal
7. Try **Victoria** chip to show it works in another city
8. Try **Vancouver** chip to show live zoning data from Vancouver Open Data API

**Best demo order:** Kelowna → Victoria → Vancouver. Kelowna is the target market.

---

## APIs Used

| API | URL | Coverage | Auth |
|-----|-----|----------|------|
| BC Address Geocoder | `geocoder.api.gov.bc.ca` | All BC | None (1000 req/min) |
| ParcelMap BC WFS | `openmaps.gov.bc.ca/geo/pub/ows` | All BC | None |
| Vancouver Zoning | `opendata.vancouver.ca` OpenDataSoft | Vancouver | None |
| Victoria Zoning | `maps.victoria.ca` ArcGIS REST | Victoria | None |
| Kelowna Zoning | `maps.kelowna.ca` ArcGIS REST | Kelowna | None (with fallback) |
| Basemap | OpenStreetMap | Global | None |

All data is licensed under OGL-BC, ODbL, or equivalent open government licenses. Attribution shown in app footer.

---

## What's Live vs. Hardcoded

| Feature | Status |
|---------|--------|
| Address geocoding | **Live** — BC Geocoder API |
| Parcel polygon on map | **Live** — DataBC WFS (BBOX query) |
| Vancouver zoning code | **Live** — Vancouver Open Data API |
| Victoria zoning code | **Live** — Victoria ArcGIS REST |
| Kelowna zoning code | **Live** with fallback to R1 demo data if API unavailable |
| Setback values | **Hardcoded** from bylaw PDFs (10 Kelowna zones, 17 Vancouver zones, 9 Victoria zones) |
| Feasibility badge | **Hardcoded** — always "Likely Approvable" (demo placeholder) |
| Request Permit Documents | **Placeholder** — opens contact modal with mailto:hello@plans.io |

---

## Known Limitations (for Adam's awareness)

- **Setbacks are not from a live API** — there is no free structured setback API in BC. Values are hardcoded from bylaw PDFs. Production would need automated bylaw extraction (LLM pipeline).
- **Zoning coverage is 3 cities** — Kelowna, Victoria, Vancouver. Other BC municipalities show "coming soon."
- **Parcel WFS uses BBOX** — returns the smallest active parcel in the bounding box. Edge cases exist for addresses near parcel boundaries.
- **Kelowna live zoning** may fall back to demo data (R1) if the ArcGIS endpoint is unavailable. The parcel data always loads.
- **No mobile app** — responsive layout works but is not optimized for full mobile use.

---

## File Structure

```
permitcheck-poc/
├── index.html    # Complete single-file app (HTML + CSS + JS)
└── README.md     # This file
```

No build step, no dependencies to install. All JS/CSS libraries loaded via CDN.

---

## Extending for Production

1. **More cities:** Add ArcGIS REST endpoints for Burnaby, Surrey, Abbotsford, Prince George
2. **Live setbacks:** Build LLM pipeline → PDF → structured JSON (Claude does this well)
3. **Permit type routing:** Detect permit type from zone + proposed use → pre-fill application
4. **Backend:** Add Node/Python backend to handle CORS proxy + rate limiting for production scale
5. **Heritage/overlay checks:** BC Provincial overlay data available via DataBC WMS

---

*Data sources: BC Address Geocoder (OGL-BC), ParcelMap BC (OGL-BC/LTSA), City of Vancouver Open Data, City of Victoria Open Data, City of Kelowna Open Data, OpenStreetMap (ODbL).*
