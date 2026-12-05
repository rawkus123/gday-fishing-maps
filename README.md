# G'Day Fishing offline map packs

Download mirror for the offline map packs used by the **G'Day Fishing** Android app (Ridkitech). This repository holds only data files, attached to releases. There is no code here.

Each release is one version of one region pack, tagged `<pack>-<version>` (for example `nsw-syd-20261205`). The app checks every file it downloads against a SHA-256 that is pinned inside the app, so a changed or damaged file is never used.

## Data and credits

The files are derived from open data. Reuse them under each source's licence, with the credit shown.

| Files | Source | Licence / credit |
|---|---|---|
| `basemap.pmtiles`, `places.idx`, `water_bodies.txt` | OpenStreetMap, via the Protomaps daily build | ODbL. © OpenStreetMap contributors |
| `depth.pmtiles`, `relief.pmtiles`, `depth_grid.zip` | NSW bathymetry from multibeam and marine lidar surveys; NSW single-beam surveys (AODN); Sydney Harbour DEM (Wilson & Power 2018) | CC BY. NSW Department of Climate Change, Energy, the Environment and Water; NSW Office of Environment and Heritage; Wilson, K. and Power, H. (2018), Scientific Data 5:180115 |
| `landforms.pmtiles`, `landforms_grid.zip` | NSW seabed landforms derived from marine lidar data 2022 (Linklater et al.) | CC BY 3.0 AU. NSW Department of Climate Change, Energy, the Environment and Water |
| `restrictions.txt` | NSW marine parks and aquatic reserves | CC BY 4.0. NSW Department of Primary Industries |
| `lifejacket_areas.txt` | NSW Administrative Boundaries (local government areas) | CC BY 4.0. © State of New South Wales (Spatial Services, a business unit of the Department of Customer Service NSW) |
| `eot20_subset.csv` | EOT20 global ocean tide model (DGFI-TUM, doi:10.17882/79489) | CC BY 4.0 |

These files are not for navigation. Depths are approximate and some areas are interpolated or not surveyed.
