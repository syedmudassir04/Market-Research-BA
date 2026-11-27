# Market Research BA

Find mapped shops by PIN code and see where the postal map leaves a gap. This Google Colab notebook runs the same spatial analysis on a tiny fictional city or on live map data for Hyderabad. Use it to plan a retail survey, compare mapped shop counts across PINs, or build a list of areas for follow-up.

## Run the example

1. Download `Retail_Market_Research.ipynb` and open it in [Google Colab](https://colab.research.google.com/) using **File → Upload notebook**.
2. Leave `MODE = "demo"` and `SHOP_TYPE = "*"`. Run **Runtime → Run all**.
3. Inspect the PIN summary and shop preview, then download the ZIP. The demo uses bundled fictional features and skips the city data download. Colab may install GDAL on the first run.

The example has four shops. Two bakeries make the difference between a shop count and a postal count easy to see.

| Demo PIN | All mapped shops | Bakeries only |
| --- | ---: | ---: |
| 990001 | 1 | 1 |
| 990002 | 2 | 0 |
| 990003 | 0 | 0 |
| Unassigned (postal gap) | 1 | 1 |

The unassigned bakery appears in `Places` with a blank PIN. Set `SHOP_TYPE = "bakery"` and rerun to reproduce the last column.

## Run Hyderabad or change the shop type

Set `MODE = "live"`. The default city footprint is the area inside Hyderabad's Outer Ring Road. The notebook downloads the boundary, the intersecting PIN polygons, and a regional OpenStreetMap extract. The first run can download hundreds of megabytes. Keep the runtime open. Changing only the shop filter reuses the cached extract.

| Setting | Values |
| --- | --- |
| `SHOP_TYPE` | `"*"` for all mapped shop types, or an OpenStreetMap `shop` value such as `"clothes"`, `"books"`, or `"bakery"` |
| `EXPORT_TO_SHEETS` | `True` opens Google's sign-in prompt in Colab and uploads the four tables |
| `TARGET_SHEET_URL` | Leave blank to create a spreadsheet, or enter a spreadsheet you can edit to add four timestamped tabs |

For a different Hyderabad footprint, upload a WGS84 polygon file named `city.geojson` to Colab's working directory before the live run. If the postal service times out, upload WGS84 PIN polygons named `pins.geojson` with a six-digit `pin_code`, `pincode`, `pin` or `postcode` field. The CSV export also works without connecting Google Sheets.

## How the coverage works

1. Intersect the city boundary with the postal polygons. Keep each PIN with a positive area inside the city.
2. Select shops by their OpenStreetMap `shop` tag. Keep mapped localities, streets and landmarks as context.
3. Clip each feature to the city and associate it with each PIN it overlaps. A street crossing two PINs gets one row in each. A shop in a postal gap remains in the detail table.
4. Add locality names when address tags or intersecting mapped area polygons supply them. Retain the feature ID so a reviewer can trace the assignment.

| Output | What it contains |
| --- | --- |
| `PINs.csv` | Counts by PIN, including PINs with zero mapped shops |
| `Places.csv` | One row per PIN, feature and category. Filter `Type = Shop` for the retail inventory. |
| `Search_queue.csv` | Follow-up queries for each PIN and named locality. Live runs include clickable Google Maps searches. |
| `Coverage.csv` | Source information, processed area, postal gap area and unassigned row count |
| `postal_gaps.geojson` | Geometry of the city area without a matching postal polygon |

A zero means the extract contains zero matching shop features for that PIN. Real shops can be missing, outdated, or represented by more than one map object. A shop footprint crossing multiple PINs contributes to each, so summing PIN counts can double-count it. For a citywide count of distinct mapped objects, filter to shops and count distinct `Feature ID` values across all rows. Google Maps links support manual follow-up.

## Data sources

- Hyderabad boundary — Telangana State Remote Sensing Applications Centre, [Outer Ring Road polygon, layer 49](https://tgrac.telangana.gov.in/arcgis/rest/services/TCUR_Folder/TCUR_Telangana_Core_Urban_Region_V2/MapServer/49).
- Postal boundaries — [Esri India PIN Code Boundary layer, 2025](https://livingatlas.esri.in/server1/rest/services/India/Pincode_Boundary_2025/MapServer/0). The Department of Posts also publishes [PIN boundary GeoJSON](https://www.data.gov.in/catalog/all-india-pincode-boundary-geo-json).
- Shop, locality, street and landmark features — © OpenStreetMap contributors. [Geofabrik regional extract](https://download.geofabrik.de/asia/india/southern-zone.html) · [OpenStreetMap attribution and ODbL](https://www.openstreetmap.org/copyright).
