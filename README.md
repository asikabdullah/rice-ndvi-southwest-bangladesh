# Rice-season crop health in southwest Bangladesh with Sentinel-2 NDVI

Monthly cropland NDVI for **Barishal, Khulna and Jashore** districts (2019–2025), built in Google Colab with Google Earth Engine. The project tracks Boro and Aman season crop vigour, compares the three districts, and maps NDVI for the 2025 Aman peak.

## Research question
How has crop health, measured by Sentinel-2 NDVI, changed during the Aman and Boro rice seasons in Barishal, Khulna and Jashore districts from 2019 to 2025?

## Data
All data is read live from Google Earth Engine; nothing needs to be downloaded.

| Data | Earth Engine ID | Use |
|---|---|---|
| Sentinel-2 Surface Reflectance (harmonized) | `COPERNICUS/S2_SR_HARMONIZED` | NDVI = (B8 − B4) / (B8 + B4) |
| FAO GAUL 2015, level 2 | `FAO/GAUL/2015/level2` | District boundaries |
| ESA WorldCover 10 m v200 (2021) | `ESA/WorldCover/v200` | Cropland mask (class 40) |

## Method
1. Filter Sentinel-2 scenes over the three districts (2019–2025, scene cloud cover < 60%).
2. Mask clouds, cloud shadow, cirrus and saturated pixels with the Scene Classification Layer (SCL).
3. Compute NDVI, take a monthly median composite and keep only cropland pixels.
4. Average NDVI per district each month at 100 m scale. Months are requested one at a time to stay within the Earth Engine Community plan's concurrency limit.
5. Summarise peak-season NDVI (Boro = Feb–Mar, Aman = Sep–Oct) per year and fit a simple linear trend.
6. Map Aman 2025 (Sep–Oct) NDVI over cropland.

## Results

### Monthly NDVI
![Monthly cropland NDVI](figures/monthly_ndvi.png)

- Each year shows two peaks: one around March–April (Boro) and one around October (Aman).
- Khulna's cropland NDVI is lower than Barishal's and Jashore's in most months.
- Gaps in June–August come from monsoon cloud cover.

### Boro and Aman peak NDVI
![Boro and Aman peak NDVI by year](figures/boro_aman_peak_ndvi.png)

- **Boro:** Jashore is highest and Khulna lowest in every year. All three districts are higher in 2025 than in 2019.
- **Aman:** Peak NDVI is generally higher than Boro and varies more from year to year. Barishal was higher than Jashore in 2023 and 2024. Khulna's 2025 Aman NDVI rose to about the same level as Barishal's.

### Aman 2025 NDVI map
![Aman 2025 NDVI map](figures/aman_2025_ndvi_map.png)

Jashore's cropland is mostly dark green (high NDVI). Low-NDVI patches appear in southern Khulna and parts of Barishal. White areas in southern Khulna are the Sundarbans forest and rivers, removed by the cropland mask.

## Limitations
- NDVI covers all crops on cropland pixels, not rice alone.
- WorldCover is a 2021 snapshot; land-use change after 2021 is not reflected, and some aquaculture ponds may be labelled as cropland.
- Monsoon clouds leave few clear scenes in June–August.
- District means at 100 m are a summary; field-level variation is lost.
- Possible reasons for Khulna's lower NDVI, such as salinity or shrimp farming, are not tested here.
- Trend slopes come from seven years of data and should be read as descriptive.

## How to run
1. Register a Google Cloud project for noncommercial use at [earthengine.google.com](https://earthengine.google.com).
2. Open `NDVI_Barishal_Khulna_Jashore.ipynb` in Google Colab.
3. Set `PROJECT_ID` in the second code cell to your project ID.
4. Run the cells in order. The monthly NDVI cell takes about 10 minutes.

Outputs: `ndvi_monthly_3districts.csv`, `ndvi_season_3districts.csv`, charts, and an interactive map. An optional cell exports the Aman 2025 NDVI map to Google Drive as a GeoTIFF.

## Tools
Python, Google Earth Engine, geemap, pandas, matplotlib, SciPy, Google Colab

## Author
Abdullah Al Jubair — M.S. in Plant Pathology, Sher-e-Bangla Agricultural University
ORCID: [0009-0001-8443-2104](https://orcid.org/0009-0001-8443-2104)

## License
MIT
