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
data/lakes.js               NDMA Harmonized Glacial Lake List v14 (197 lakes, 13 in Uttarakhand)
data/uk_districts.js        Uttarakhand district boundaries
data/himalayan_states.js    state outlines
data/nrsc_uk.js             NRSC glacial lake inventory: Uttarakhand polygons (344)
data/nrsc_others.js         NRSC inventory: other states, lake centroids (loaded when a state is switched on)
data/cwc_ranking.csv        CWC ranking — fill this in
```

## Lake list and CWC category
The main dataset is the **NDMA Harmonized Glacial Lake List, Version 14** (Annexure-I). It was circulated in NDMA letter No. 8-236/2026-Mitigation (E-120066), dated 23.10.2026, after reconciliation with CWC. It covers 197 lakes; 13 are in Uttarakhand (5 A, 4 B, 4 C).

- **NDMA category:** A, B, C or UC (reconciled; the higher of the NDMA and CWC ratings was kept)
- **CWC category:** CWC's risk index, I (highest) to IV. "—" means the lake is outside CWC coverage (CWC covers lakes over 10 ha)

CWC categories of the Uttarakhand lakes in v14:

| CWC category | Lakes |
|---|---|
| II | NDMA429 (Tehri Garhwal) |
| III | NDMA423 Basudhara Tal, NDMA424, NDMA425, NDMA085 |
| IV | NDMA430, NDMA083, NDMA084, NDMA086 Nag Kund |
| — | NDMA426, NDMA427, NDMA428, NDMA431 (under 10 ha) |

To update the list when NDMA issues a new version, regenerate `data/lakes.js` from the new Annexure-I.

`data/cwc_ranking.csv` holds extra details for 8 lakes from the CWC report "First Order Assessment of Glacial Lakes": the SDC degree of hazard, NRSC rank and estimated flow-path length. NDMA083 is the only Uttarakhand lake in that report. It has a 55 km flow path and is rated the most critical of the 8.

## Publish on GitHub Pages
1. Create a repo and push these files to the `main` branch.
2. Go to Settings → Pages → Source: "Deploy from a branch", then select `main` / root.
3. The site goes live at `https://<org>.github.io/<repo>/`.

If you open `index.html` straight from disk, everything works except the automatic CSV load. Use the button in that case, or run `python -m http.server`.

## Data sources and notes
- NRSC Glacial Lake Inventory (NRSC_V12 shapefile), reprojected from Albers Equal Area to WGS84. Uttarakhand outlines are simplified to about 4 m.
- Lake data: NDMA Harmonized Glacial Lake List v14 (23.10.2026). The seismic category is taken from the NDMA GLOF portal.
- The v14 districts match the NRSC inventory for all lakes that have a matching NRSC polygon. (The older portal data listed all 13 Uttarakhand lakes as Chamoli.)
- Boundaries come from open datasets (GADM, datameet) and are indicative only. They are not Survey of India–authenticated. Replace them with SOI or USAC boundaries before official use.
