# Meta crown delineation

A Jupyter notebook that delineates individual tree crowns in a region of interest (ROI) from the [Meta global canopy height map](https://registry.opendata.aws/dataforgood-fb-forests/) with a marker-controlled watershed.

The notebook [`crown_delineation.ipynb`](crown_delineation.ipynb):

1. Loads an ROI from `input/` and shows it on a static map with an Esri satellite basemap (matplotlib and contextily).
2. Finds the Meta canopy height (CHM) tiles that cover the ROI in the public AWS bucket.
3. Mosaics those tiles over the ROI, saves the result as a GeoTIFF and maps it with a colour bar.
4. Segments tree crowns with a watershed, marks each tree at its crown centroid and maps both.
5. Plots histograms of tree height and crown area.

The segmentation follows `rs_algorithm.tree_crown` in `remote-sensing-open-source-docker` (ported from gtreeram) and uses the same defaults.

## Install

You need Python 3.11 or newer. No GDAL install and no AWS credentials are needed: the `rasterio` wheels include GDAL, and the Meta data is read over public HTTPS.

With [uv](https://docs.astral.sh/uv/):

```bash
uv sync
uv run jupyter lab crown_delineation.ipynb
```

With pip:

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -e .
jupyter lab crown_delineation.ipynb
```

## Usage

1. Put your ROI in `input/`. Any vector format GeoPandas reads works (GeoJSON, GeoPackage, Shapefile, FlatGeobuf, KML, GeoParquet), in any CRS. All features in the file are used. The notebook takes the first file in alphabetical order, or the file you set in `ROI_PATH`.
2. Optionally change the settings in the first code cell (see below).
3. Run all cells.

`input/sample_roi.geojson` is an example area of about 24 ha in the Vondelpark, Amsterdam. Replace or remove it to use your own ROI.

Keep the ROI small to start with: the mosaic and the watershed run in memory. An ROI of 1 km² is 1 million pixels on the 1 m grid and runs in seconds to minutes, mostly spent downloading. Above about 10 km² you will need several GB of RAM.

### Settings

| Setting | Default | Meaning |
|---|---|---|
| `ROI_PATH` | `None` | ROI file. `None` uses the first vector file in `input/` |
| `META_VERSION` | `"v2"` | `"v1"`: Meta and WRI global 1 m canopy height ([Tolan et al. 2024](https://doi.org/10.1016/j.rse.2023.113888)). `"v2"`: Meta's DINOv3-based canopy height v2. The watershed defaults were tuned on v2 |
| `RESOLUTION` | `1.0` | Pixel size (m) of the UTM grid the crowns are segmented on |
| `MIN_HEIGHT` | `3.0` | Treetops and crowns must be higher than this (m) after smoothing |
| `SIGMA` | `1.0` | Gaussian smoothing (pixels) before the treetop search |
| `MIN_DISTANCE` | `2` | Minimum distance between treetops (pixels) |
| `MIN_CROWN_AREA` | `4.0` | Crowns smaller than this (m²) are dropped |

Raise `MIN_DISTANCE` or `SIGMA` if large crowns are split into several trees, and lower them if clumps of trees come out as one crown.

## Outputs

All outputs are written to `output/`:

| File | Content |
|---|---|
| `meta_chm_<version>_mosaic.tif` | Meta CHM over the ROI, in the tile CRS (Web Mercator), Byte in metres, nodata 255 |
| `tree_crowns.geojson` | Crown polygons in EPSG:4326 with `tree_id`, `tree_height` (m), `crown_area` (m²), `chm_source` |
| `tree_centroids.geojson` | One point per tree at its crown centroid, same attributes |
| `map_roi.png`, `map_chm.png`, `map_tree_crowns.png` | The static maps shown in the notebook |
| `histograms.png` | Histograms of tree height and crown area |

## Method

1. **Tile search.** Meta CHM tiles are Cloud Optimized GeoTIFFs named by their Web Mercator quadkey: zoom 9 for v1 and zoom 10 for v2. The notebook computes the quadkeys that intersect the ROI bounds and opens them over HTTPS. Quadkeys without a file, such as tiles over the sea, are skipped.
2. **Mosaic.** Only the windows over the ROI are read from the tiles, merged, and masked to the ROI.
3. **Metric grid.** The mosaic is reprojected (bilinear) to a 1 m grid in the local UTM zone.
4. **Watershed.** The CHM is smoothed with a Gaussian filter. Treetops are the local maxima above `MIN_HEIGHT` that are at least `MIN_DISTANCE` apart. A watershed on the negative smoothed height grows one crown from each treetop, inside the area above `MIN_HEIGHT`. Crowns smaller than `MIN_CROWN_AREA` are dropped.
5. **Attributes.** `tree_height` is the unsmoothed CHM at the treetop. `crown_area` is the polygon area in the UTM grid. The tree location is the crown centroid. In irregular crowns the centroid can sit away from the treetop.

The reference job first resamples the CHM to 1/111,000° with Lanczos and only then reprojects to UTM. This notebook reprojects once, so its heights can differ from the job's by a few decimetres.

## Limitations

- **The CHM is a model prediction, not a measurement.** Meta's canopy height is estimated from satellite imagery by a deep learning model. Its error varies by region, forest type and image date. Tree heights and crown areas from this notebook are derived from those estimates and have not been validated against field or lidar data here. Validate against local reference data before you use them in reporting or impact claims.
- **Image dates vary.** The imagery behind each tile comes from different years, so the CHM does not show a single point in time.
- **Segmentation errors.** In dense or closed canopy the watershed can merge neighbouring crowns (undercounting) or split large crowns (overcounting). Small trees under taller canopy are not detected.
- **Buildings.** The CHM can give heights to buildings and other structures. Unlike the AHN4 path of the reference job, this notebook does not mask buildings, so check results in urban areas.

## Data and licence

- Meta and WRI, *High Resolution Canopy Height Maps*, AWS Open Data Registry: <https://registry.opendata.aws/dataforgood-fb-forests/>. The registry lists the licence as [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The registry page describes the v1 release; check the licence and citation of v2 before you publish results from it.
- Basemap: Esri World Imagery, fetched with contextily. Check the [Esri terms of use](https://www.esri.com/en-us/legal/terms/full-master-agreement) before publishing maps.
