# Uttarakhand Glacial Lake (GLOF) Portal — USDMA

A state-focused GLOF portal for Uttarakhand. It shows Uttarakhand's glacial lakes by default; other Himalayan states can be switched on or off from the sidebar.

## Features
- Satellite, topographic and street basemaps, with Uttarakhand district boundaries
- Switches for each state (Uttarakhand is on by default; the others are off)
- Filters for NDMA risk category (A/B/C/UC), district, lake type, and search
- Summary counts and charts that update with the filters
- A sortable lake inventory table with a **CWC rank** column; click a row to zoom to the lake
- Each lake shows both **District (NDMA)** and **District (GIS)**, which comes from its coordinates. Rows where the two differ are flagged ⚠ for verification
- The portal opens on the 13 Uttarakhand NDMA lakes only; the NRSC inventory is off until switched on
- **NRSC glacial lake inventory** layer (7,536 lakes; 344 in Uttarakhand): points at state scale, lake outlines at zoom 12+, its own table tab, and a minimum-area filter
- Each NDMA lake is linked to its NRSC polygon (190 of 197 matched within 500 m), which adds area, elevation and the NRSC district
- Table download as CSV

## Folder layout
```
index.html                  the portal
data/uttarakhand_13_lakes.csv / .geojson   the 13 Uttarakhand NDMA lakes with NRSC area, elevation and district (cwc_rank column ready to fill)
data/lakes.js               NDMA lake inventory (197 lakes, 13 in Uttarakhand)
data/uk_districts.js        Uttarakhand district boundaries
data/himalayan_states.js    state outlines
data/nrsc_uk.js             NRSC glacial lake inventory: Uttarakhand polygons (344)
data/nrsc_others.js         NRSC inventory: other states, lake centroids (loaded when a state is switched on)
data/cwc_ranking.csv        CWC ranking — fill this in
```

## CWC category
`data/cwc_ranking.csv` holds the CWC data from the **CWC report "First Order Assessment of Glacial Lakes"** (Morphology & Climate Change Directorate), taken from Table 1 (Degree of Hazard) and the Conclusion table. It covers 8 lakes, each linked to an NDMA lake:

| CWC lake ID | NDMA ID | State | CWC category | Flow path |
|---|---|---|---|---|
| 02_53N_05 | NDMA083 | Uttarakhand (Chamoli) | Very High Risk | 55 km. The report rates it the most critical of the 8 |
| 01_52H_02 | NDMA001 (Gepang Gath) | Himachal | Very High Risk | |
| 01_53I_02 | NDMA082 | Himachal | Very High Risk | |
| 01_52H_01 | NDMA076 | Himachal | Very High Risk | |
| 01_52D_15 | NDMA078 | Himachal | Very High Risk | |
| 01_43N_08 | NDMA068 | J&K | High Risk | |
| 01_43N_03 | NDMA072 | J&K | Medium Risk | |
| 01_52B_010 | NDMA063 | Ladakh | Medium Risk | |

Columns: `ndma_id, cwc_lake_id, sdc_id, cwc_category, nrsc_rank, flow_path_km, area_2022_ha, lat, lon, district, remarks`. Add rows to this file as new CWC assessments come in; the portal links each row by `ndma_id`, or by lat/lon within 1 km.

Note: CWC rates NDMA083 "Very High Risk", but NDMA lists the same lake as Category C.

## Publish on GitHub Pages
1. Create a repo and push these files to the `main` branch.
2. Go to Settings → Pages → Source: "Deploy from a branch", then select `main` / root.
3. The site goes live at `https://<org>.github.io/<repo>/`.

If you open `index.html` straight from disk, everything works except the automatic CSV load. Use the button in that case, or run `python -m http.server`.

## Data sources and notes
- NRSC Glacial Lake Inventory (NRSC_V12 shapefile), reprojected from Albers Equal Area to WGS84. Uttarakhand outlines are simplified to about 4 m.
- Lake data: NDMA GLOF Portal (mitigation.ndma.gov.in/glof), `getalllakedetails` API, retrieved 28 Nov 2026.
- In the NDMA records, all 13 Uttarakhand lakes are listed as district "Chamoli" and sub-basin "Alaknanda". The matching NRSC polygons place 6 in Pithoragarh (Sarda sub-basin) and one each in Uttarkashi, Tehri Garhwal and Bageshwar.
- Boundaries come from open datasets (GADM, datameet) and are indicative only. They are not Survey of India–authenticated. Replace them with SOI or USAC boundaries before official use.
