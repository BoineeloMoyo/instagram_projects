# The Order I'd Learn Modern Geoinformatics From Zero

## Part 2: Standards, Specs and Data Formats

Part 1 gave you the mental model: columnar data, cloud-native access, spatial SQL and CRS discipline. Part 2 gives you the vocabulary. Every serious geospatial stack today is built from a small set of open formats and APIs. Know what each one is for and you can read any architecture diagram, pick the right tool in minutes, and stop converting everything to Shapefile.

The sections follow the path data travels: **store it, store it big, store it in 3D, serve it, ship it to a map, index the planet.**

One idea connects almost every format here: **an index or directory sits at a known place in the file, so a client fetches only the bytes it needs with HTTP range requests.** Once you see that pattern, every new format is easy to learn.

| # | Section | What to learn | One-line rule |
|---|---|---|---|
| 01 | Vector Storage | GeoPackage, GeoParquet 1.1 | GeoPackage to exchange, GeoParquet to analyze |
| 02 | Raster & Multidimensional | COG, Zarr v3 + GeoZarr | COG for 2D images, Zarr for cubes over time |
| 03 | Point Clouds | LAS / LAZ, COPC | LAZ to archive, COPC to stream and analyze |
| 04 | OGC APIs | Plain REST & JSON, Tiles / EDR / Processes | One endpoint per question, plain HTTP and JSON |
| 05 | Tiles | MVT & MLT, PMTiles | MVT or MLT is what's inside, PMTiles is the box |
| 06 | Spatial Indexes | H3 & S2, A5 & OGC API DGGS | Turn geometry into cell IDs, then join like normal data |

---

## 01. Vector Storage

![Vector storage](/assets/01-vector-storage.svg)

**Why it matters.** Points, lines and polygons with attributes are the most common geospatial data you will touch. Shapefile was the default for 30 years and it shows: 10-character column names, a 2 GB limit and several files per layer. GeoPackage replaces it for exchange and editing. GeoParquet replaces it for analytics at scale, and it plugs straight into the data engineering stack (DuckDB, Spark, data lakes).

| Focus on | What to learn | Why it pays off |
|---|---|---|
| GeoPackage internals | SQLite tables `gpkg_contents`, `gpkg_geometry_columns`, `gpkg_spatial_ref_sys` and the R-tree index | You can debug layers, geometry types and CRS issues yourself |
| GeoParquet columnar reads | Read only needed columns, sort data spatially, row groups | Queries scan a fraction of the data |
| GeoParquet 1.1 metadata | Geometry encoding (WKB or GeoArrow), CRS as PROJJSON (default `OGC:CRS84`), bbox covering column | Most GeoParquet bugs are metadata bugs |
| Moving between them | `ogr2ogr` conversion and querying on S3 with DuckDB | Exchange in GeoPackage, analyze in GeoParquet |

```bash
ogr2ogr -f Parquet parcels.parquet parcels.gpkg -lco COMPRESSION=ZSTD -lco WRITE_COVERING_BBOX=YES
```

```sql
INSTALL spatial; LOAD spatial;
SELECT count(*) FROM 'parcels.parquet'
WHERE bbox.xmin > 10.45 AND bbox.xmax < 10.60 AND bbox.ymin > 52.22 AND bbox.ymax < 52.32;
```

**Where to apply it:**
- Field surveys edited offline in QGIS or QField (GeoPackage)
- Querying one city's buildings from a global dataset on S3 (GeoParquet)
- Feature tables for ML models built from building or parcel attributes (GeoParquet)

**Resources:**
- GeoParquet spec and tools: https://geoparquet.org/
- GeoPackage standard: https://www.geopackage.org/

---

## 02. Raster & Multidimensional

![Raster and multidimensional](assets/02-raster-multidimensional.svg)

**Why it matters.** Satellite imagery, elevation models and climate models are rasters or N-dimensional arrays, and they are huge: one Sentinel-2 scene is about a gigabyte, and climate archives reach petabytes. Cloud Optimized GeoTIFF (COG) and Zarr let you read only the tile or chunk you need, straight from object storage. Every Earth observation and climate AI workflow depends on that.

| Focus on | What to learn | Why it pays off |
|---|---|---|
| COG layout | Internal tiles (512 x 512 is the GDAL default) and overviews | One tile at one zoom is a single HTTP request |
| COG compression | DEFLATE or ZSTD with a predictor for elevation and science values, JPEG or WEBP for RGB imagery | Smaller files without corrupting measurements |
| Zarr chunking | Chunk shape matched to the read pattern (time series vs maps), v3 sharding | Fast reads without millions of tiny objects |
| GeoZarr conventions | CRS and multiscale metadata on top of Zarr v3 (still maturing in OGC) | GIS tools can understand your cubes |

```bash
gdal_translate dem.tif dem_cog.tif -of COG -co COMPRESS=DEFLATE -co PREDICTOR=YES
pip install rio-cogeo && rio cogeo validate dem_cog.tif
```

```python
import xarray as xr
ds = xr.open_dataset("temperature.nc", chunks={"time": 24})
ds.to_zarr("temperature.zarr", zarr_format=3, mode="w")   # xarray + zarr-python 3
```

**Where to apply it:**
- Crop monitoring: NDVI for one farm from Sentinel-2 COGs, without downloading full scenes
- Climate analysis: 40 years of hourly temperature as one Zarr cube, sliced per city
- AI training: Zarr cubes as datasets for Earth observation models

**Resources:**
- COG overview: https://cogeo.org/
- Cloud-Native Geospatial Formats Guide (COG and Zarr): https://guide.cloudnativegeo.org/

---

## 03. Point Clouds

![Point clouds](assets/03-point-clouds.svg)

**Why it matters.** Lidar and photogrammetry capture the world as billions of 3D points with attributes such as intensity, return number and classification. They power flood models, forest inventories, powerline inspection and digital twins. LAS/LAZ is the format every lidar program delivers. COPC makes the same data streamable: it is to point clouds what COG is to rasters.

| Focus on | What to learn | Why it pays off |
|---|---|---|
| Point attributes | Intensity, return number, ASPRS classification codes (2 = ground, 6 = building) | You can filter ground, buildings or vegetation in one step |
| LAS header and LAZ | Point format, scale and offset, CRS, lossless LAZ compression | Correct coordinates and much smaller files |
| COPC octree | Points organized by an octree inside a normal LAZ 1.4 file | Stream one area at one level of detail |
| PDAL pipelines | `pdal info`, `pdal translate`, filters and writers | One tool for inspect, convert, filter and rasterize |

```bash
pdal info --summary survey.laz
pdal translate survey.laz survey.copc.laz
```

**Where to apply it:**
- Forestry: canopy height for one forest stand from a national lidar archive
- Flood risk: ground points to a terrain model (DTM) for water simulation
- Urban planning: building heights and roof shapes for solar potential

**Resources:**
- COPC specification: https://copc.io/
- USGS 3DEP lidar as COPC (free data): https://planetarycomputer.microsoft.com/dataset/3dep-lidar-copc

---

## 04. OGC APIs

![OGC APIs](assets/04-ogc-apis.svg)

**Why it matters.** Files are great for bulk access. When data changes often, is huge, or needs filtering and computing on the server, you need an API. The OGC API family replaces the XML-heavy WMS, WFS and WPS with plain REST, JSON and OpenAPI: URLs you can open in a browser and responses any language can read. Clients like QGIS and GDAL work with them out of the box, so you don't have to design your own API.

| Focus on | What to learn | Why it pays off |
|---|---|---|
| The shared pattern | Landing page, `/conformance`, `/collections`, OpenAPI docs | Learn one server, understand them all |
| Features (plain REST & JSON) | `/collections/{id}/items` with `bbox`, `datetime`, paging and CQL2 filters | Precise GeoJSON queries with no custom backend |
| Tiles and EDR | Tile matrix sets (`WebMercatorQuad`), EDR queries by position, area or trajectory | Fast maps and slices of weather or climate grids |
| Processes | Process descriptions, sync vs async jobs, job status and results | Run models on the server, not on the laptop |

```bash
curl "https://demo.pygeoapi.io/master/collections?f=json"
curl "https://demo.pygeoapi.io/master/collections/lakes/items?f=json&limit=2"
```

**Where to apply it:**
- Open data portals serving bus stops or parcels filtered by map view (Features)
- Wind forecasts along a drone flight path (EDR)
- A flood model run on the server from a water level input (Processes)

**Resources:**
- OGC API overview and status of each standard: https://ogcapi.ogc.org/
- pygeoapi, a Python server to try them all: https://pygeoapi.io/

---

## 05. Tiles

![Tiles](assets/05-tiles.svg)

**Why it matters.** Web maps are fast because they never draw the whole world. The map is cut into a `z/x/y` pyramid: zoom 0 is one tile, and every zoom level splits each tile into four. Two questions decide your tile stack: how the data inside a tile is encoded (MVT or MLT), and how the tiles are packaged and served (PMTiles). Keep those two apart and the topic gets simple.

| Focus on | What to learn | Why it pays off |
|---|---|---|
| The tile pyramid | `z/x/y` addressing, zoom levels, 4^z tiles per level | You understand every web map stack |
| MVT encoding | Protobuf layers and features, coordinates on a 4096 grid per tile | Works in every major map library |
| MapLibre Tile (MLT) | Column-based tile encoding, MLT 1.0 released January 2026, `"encoding": "mlt"` on the source | Smaller tiles and faster decoding |
| PMTiles | Header, directory and tiles in one file, read with HTTP range requests | Maps hosted on S3 or a static site with no tile server |

```bash
tippecanoe -o buildings.pmtiles -zg --drop-densest-as-needed buildings.geojson
pmtiles show buildings.pmtiles
```

**Where to apply it:**
- An election results map on a static site that survives traffic spikes (PMTiles)
- Basemaps with light and dark styles from the same tiles (MVT)
- Dense layers on low-end phones where size and decoding speed matter (MLT)

**Resources:**
- PMTiles docs and viewer: https://docs.protomaps.com/
- MapLibre Tile specification: https://maplibre.org/maplibre-tile-spec/

---

## 06. Spatial Indexes

![Spatial indexes](assets/06-spatial-indexes.svg)

**Why it matters.** Spatial joins on raw geometry are expensive. A discrete global grid system (DGGS) splits the planet into cells with IDs at many resolutions. Convert points and polygons to cell IDs once, and spatial questions become ordinary `GROUP BY` and `JOIN` operations. That is how ride-hailing, delivery and telecom companies analyze billions of events, and it makes location data easy to use as features in ML models.

| Focus on | What to learn | Why it pays off |
|---|---|---|
| H3 | Hexagons, 16 resolutions, neighbor lookups (`grid_disk`); cells are not equal area | Clean neighborhood and movement analysis |
| S2 | Cube faces, 31 levels, Hilbert curve ordering, exact parent/child nesting | Fast range scans and region coverings |
| A5 | Equal-area pentagon cells, 31 levels | Fair counts and densities worldwide |
| OGC API DGGS | Zones, zone depth, data per zone for any grid (OGC Standard, 2025) | One standard API for gridded data |

```sql
INSTALL h3 FROM community; LOAD h3;
SELECT h3_latlng_to_cell(lat, lon, 8) AS cell, count(*) AS trips
FROM 'trips.parquet' GROUP BY cell ORDER BY trips DESC;
```

**Where to apply it:**
- Ride or delivery demand per neighborhood (H3)
- Fast "what's near me" lookups in a key-value database (S2)
- Global biodiversity or population counts per equal-area cell (A5)

**Resources:**
- H3 documentation: https://h3geo.org/
- A5 documentation and playground: https://a5geo.org/

---

## Five mistakes to avoid

1. **Calling any GeoTIFF a COG.** Without internal tiles and overviews it is not cloud optimized. Validate it.
2. **Writing GeoParquet without spatial sorting.** Unsorted data makes the bbox statistics useless, so every query scans everything.
3. **Using GeoJSON for large data.** It has no index and no compression. Use GeoParquet for analysis and PMTiles for maps.
4. **Mixing up PMTiles and MVT.** PMTiles is the package. MVT or MLT is the encoding inside each tile.
5. **Comparing H3 cell counts as densities.** H3 cells vary in area. Divide by cell area or use A5.

---

## Project: one city, every format

Pick one city with open building and lidar data and build this end to end:

1. Load building footprints into **GeoPackage**, convert to sorted **GeoParquet**, and compare DuckDB query times.
2. Convert a DEM to a **COG** and a short climate time series to **Zarr v3**.
3. Convert one lidar tile from **LAZ** to **COPC** and extract ground points.
4. Serve the buildings with **pygeoapi** as **OGC API Features**.
5. Package the buildings as **PMTiles** and show them in MapLibre.
6. Aggregate building count and mean height per **H3** cell and map the result.

If you can explain why each step uses the format it does, you understand Part 2.

```
city-formats-lab/
├── README.md
├── pyproject.toml
├── data/                     # keep out of Git
│   ├── raw/                  # original downloads, never edited
│   ├── vector/               # .gpkg, .parquet
│   ├── raster/               # COGs, .zarr stores
│   ├── pointcloud/           # .laz, .copc.laz
│   └── tiles/                # .pmtiles
├── pipelines/
│   ├── 01_vector.sh
│   ├── 02_raster.py
│   ├── 03_pointcloud.sh
│   ├── 04_api/pygeoapi-config.yml
│   ├── 05_tiles.sh
│   └── 06_h3.sql
├── web/
│   ├── index.html            # MapLibre map
│   └── style.json
├── benchmarks/
│   └── results.md            # sizes and query times you measured
└── tests/
    ├── test_cog_valid.py     # every COG passes validation
    └── test_crs.py           # every output has the expected CRS
```

---

Part 3 is next: catalogs with STAC and real processing pipelines.

**Follow [@codewithboi](https://www.instagram.com/codewithboi/) for the rest of the series.**
