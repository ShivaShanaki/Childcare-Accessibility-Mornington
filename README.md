# Childcare Accessibility Analysis — Mornington Peninsula

## Overview
This project analyses accessibility to childcare centres across the Mornington Peninsula, Victoria, Australia. Using a 2km service-area buffer around childcare locations, the analysis estimates what proportion of the local population lives within accessible distance of a childcare centre — and highlights areas that may be underserved.

**Key result: Based on OpenStreetMap data, approximately 28.1% of the Mornington Peninsula's population lives within 2km of a mapped childcare centre.**

## Data Sources
- **SA1 (Statistical Area Level 1) boundaries** — Australian Bureau of Statistics (ABS), 2021 ASGS
- **Population data** — ABS 2021 Census, General Community Profile (Table G01), SA1 level
- **Childcare locations** — OpenStreetMap (via QuickOSM plugin), `amenity=childcare`
- **Study area boundary** — Mornington Peninsula polygon (ABS)

## Methodology
1. Extracted SA1 boundaries intersecting the Mornington Peninsula study area
2. Joined 2021 Census population data (Total Persons) to each SA1 by SA1 code
3. Retrieved childcare locations (points and building polygons) from OpenStreetMap and merged them into a single point layer
4. Reprojected all layers to a consistent projected CRS (GDA2020 / MGA Zone 55, EPSG:7855) to allow accurate distance-based calculations
5. Created a 2km buffer around childcare points and dissolved overlapping buffers into a single coverage area
6. Intersected the buffer with SA1 boundaries to identify the portion of each SA1 falling within the coverage area
7. Estimated population within the buffer using area-weighted interpolation (assuming population is evenly distributed within each SA1):

   `population_in_buffer = total_population × (area_within_buffer / total_SA1_area)`
8. Summed the estimated population within the buffer and compared it to the total study area population to calculate the overall coverage percentage

## Results
- Based on OpenStreetMap data, approximately 28.1% of the Mornington Peninsula's population lives within 2km of a mapped childcare centre.
- Coverage is based only on childcare centres recorded in OpenStreetMap, and is likely underestimated, especially in the southern Peninsula.

## Limitations
- Childcare locations are sourced from OpenStreetMap, a crowd-sourced dataset that may not capture all facilities — particularly in less densely mapped or rural areas
- Population is assumed to be evenly distributed within each SA1, which is an approximation; actual population density can vary within a single SA1
- The 2km buffer is a straight-line (Euclidean) distance and does not account for actual road networks or travel time
- Several known centres, including some around Rosebud, are missing from the dataset.

## Tools
QGIS 3.44, QuickOSM plugin

## Author
Shiva Shanaki
