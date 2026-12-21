# The Order I'd Learn Modern Geoinformatics From Zero

## Part 1: Foundations

> Most GIS roadmaps start with software. This one starts with the ideas that every modern geospatial stack is built on.
> Learn these four and DuckDB, GeoPandas, Sedona, BigQuery, PostGIS and QGIS will all suddenly make sense.

**The four foundations, in order:**

| # | Foundation | The one idea | Practice in |
|---|-----------|--------------|-------------|
| 01 | [Columnar + Arrow thinking](#01-columnar--arrow-thinking) | Read only the columns and chunks you need | DuckDB, Parquet |
| 02 | [Cloud-native principles](#02-cloud-native-principles) | Query data where it lives, don't download it | DuckDB + httpfs, GDAL |
| 03 | [Spatial SQL basics](#03-spatial-sql-basics) | Spatial questions are just joins with a geometric condition | DuckDB spatial, PostGIS |
| 04 | [CRS handling + axis order](#04-crs-handling--axis-order) | Two numbers are meaningless without their CRS | PROJ, pyproj |

Star this repo so you can find it again. Parts 2 and later will be added here.

---

## One tool to practice all four: DuckDB

You don't need a server, a cloud account or a GIS license. One embedded database covers every foundation in this guide.

```bash
pip install duckdb pyproj
```

```sql
-- run once per session
INSTALL spatial; LOAD spatial;   -- ST_* functions, GDAL readers, PROJ
INSTALL httpfs;  LOAD httpfs;    -- read straight from S3 / HTTPS
```

Use the DuckDB CLI, a notebook, or DBeaver. The SQL is the same everywhere.

---

## 01. Columnar + Arrow thinking

![Row store vs columnar store](/assets/01-columnar-arrow.svg)

**Why it matters:** Analytics rarely needs every field. A row format like CSV or GeoJSON makes you read everything. A columnar format reads two columns out of forty and skips whole chunks that can't match your filter. That is where the 10x to 100x speedups in modern geo tooling come from.

**What you'll learn**
- Why columnar beats row storage for analytics: column pruning, compression and vectorized execution.
- How Apache Arrow lets tools share data in memory with no conversion, and how GeoArrow does the same for geometries.
- Why Parquet is the default for analytical storage: row groups, column statistics and predicate pushdown.

**Focus on**

| Subtopic | What to understand |
|----------|--------------------|
| **Apache Arrow** | A standard in-memory columnar layout. DuckDB, Polars, pandas and GDAL can hand the same buffers to each other without copying. |
| **GeoArrow** | Geometry types for Arrow. Coordinates are stored as plain columns instead of opaque blobs, so libraries like Lonboard can render millions of features fast. |
| **Parquet + GeoParquet** | Files are split into row groups, and each group stores min/max statistics. Engines read the footer first and skip groups that can't match your query. |
| **Native geo types in Parquet** | Since Parquet format 2.11 (March 2025), `GEOMETRY` and `GEOGRAPHY` are real logical types with bounding-box statistics. GeoParquet 2.0 builds on this. Know both, because you will meet GeoParquet 1.x files for years. |

**Try it**

```sql
-- See the row groups and the bbox statistics that make skipping possible
SELECT row_group_id, path_in_schema, stats_min, stats_max
FROM parquet_metadata('data/processed/buildings.parquet')
WHERE path_in_schema LIKE 'bbox%';
```

**Where you'll use it:** Every time you move data between tools, build a pipeline, or wonder why a 2 GB file opens instantly in one tool and crashes another.

**Resources**
- [Arrow Columnar Format specification](https://arrow.apache.org/docs/format/Columnar.html). The source of truth. Read the "Physical memory layout" section.
- [GeoArrow specification](https://github.com/geoarrow/geoarrow). Short and readable.
- [Interview with Kyle Barron on GeoArrow and GeoParquet](https://cloudnativegeo.org/blog/2024/12/interview-with-kyle-barron-on-geoarrow-and-geoparquet-and-the-future-of-geospatial-data-analysis/). The best plain-language explanation.
- [Native Geospatial Types in Apache Parquet](https://parquet.apache.org/blog/2026/02/13/native-geospatial-types-in-apache-parquet/). Where the format is heading.
- [GeoParquet specification](https://geoparquet.org/).

---

## 02. Cloud-native principles

![HTTP range requests against a Parquet file on S3](/assets/02-cloud-native.svg)

**Why it matters:** Modern geodata is too big to download: national building footprints, global imagery, Overture Maps. Cloud-native formats are designed so a client can fetch only the bytes it needs over plain HTTP. You run the query and the data stays in the bucket.

**What you'll learn**
- How HTTP range requests work, and why object storage (S3, GCS, Azure Blob) supports them for free.
- What makes a format cloud-optimized: metadata in one read, internal tiling or chunking, partial and parallel reads.
- How to query in place with DuckDB and GDAL, and how to find data with STAC catalogs.

**Focus on**

| Subtopic | What to understand |
|----------|--------------------|
| **HTTP range requests** | `Range: bytes=start-end` returns a slice of a file. Every cloud-native format is built around this one feature. |
| **Read the metadata first** | Parquet keeps its schema and statistics in a footer, and a COG keeps its tile index in the header. One small request tells the client exactly what to fetch next. |
| **Query in place** | `read_parquet('s3://...')` in DuckDB, or `/vsis3/` and `/vsicurl/` in GDAL, read remote files as if they were local. Filters are pushed down, so only matching row groups cross the network. |
| **Discovery with STAC** | A standard JSON catalog of what data exists, where it lives and what area and time it covers. Search the catalog, then range-read only the assets you need. |

**Try it**

```bash
# Ask a server for only the last 4 bytes of a remote Parquet file.
# Every Parquet file ends with the magic bytes PAR1.
curl -s -r -4 https://<public-bucket-url>/some-file.parquet
```

**Where you'll use it:** Satellite imagery (COG, Zarr), Overture and other open datasets (GeoParquet), web maps (PMTiles), and any pipeline that runs in the cloud. This is the default for new geospatial infrastructure.

**Resources**
- [Cloud-Optimized Geospatial Formats Guide](https://guide.cloudnativegeo.org/). The community reference for COG, Zarr, GeoParquet, COPC and PMTiles.
- [Overture Maps: querying with DuckDB](https://docs.overturemaps.org/getting-data/duckdb). Real query-in-place examples on a planet-scale dataset.
- [MDN: HTTP range requests](https://developer.mozilla.org/en-US/docs/Web/HTTP/Range_requests). The protocol itself in 5 minutes.
- [GDAL virtual file systems](https://gdal.org/en/stable/user/virtual_file_systems.html). `/vsis3/`, `/vsigs/`, `/vsiaz/`, `/vsicurl/`.
- [STAC specification](https://stacspec.org/).

---

## 03. Spatial SQL basics

![Spatial join, result map and predicate cheat sheet](/assets/03-spatial-sql.svg)

**Why it matters:** Most real GIS questions, like "how many X are in each Y" or "what is within 500 m of Z", are joins with a geometric condition. Once you can express them in SQL, the same skill works in DuckDB, PostGIS, BigQuery, Snowflake, Databricks and Sedona.

**What you'll learn**
- The core `ST_*` families: constructors, accessors, measurements and transformations.
- Spatial predicates and their exact meaning (the DE-9IM model), including the boundary edge cases that silently change results.
- How spatial joins and spatial indexes work, and how to tell whether your query is actually using one.

**Focus on**

| Subtopic | What to understand |
|----------|--------------------|
| **Core functions** | `ST_Point`, `ST_GeomFromText`, `ST_Area`, `ST_Length`, `ST_Distance`, `ST_Buffer`, `ST_Centroid`, `ST_Transform`, `ST_MakeValid`. That's about 80% of daily work. |
| **Predicates (DE-9IM)** | `ST_Intersects` (any contact), `ST_Contains` and `ST_Within` (strictly inside; a point on the boundary does not count), `ST_Covers` and `ST_CoveredBy` (boundary counts), `ST_DWithin` (within a distance). Picking the wrong one silently drops rows. |
| **Spatial joins** | `JOIN ... ON ST_Intersects(a.geom, b.geom)`. Engines first compare bounding boxes, which is cheap, then run the exact geometry test on the survivors. |
| **Indexes + EXPLAIN** | GiST in PostGIS, R-tree in DuckDB. Run `EXPLAIN` and look for an index scan or a spatial join operator. In DuckDB, an R-tree index is only used when one side of the predicate is a constant geometry. |
| **Geometry vs geography** | Geometry is planar math in your CRS units. Geography is spherical and measures in meters. `ST_Area` on lon/lat geometry returns square degrees, which is meaningless. See foundation 04. |

**Try it**

```sql
-- Points on a polygon's boundary: Contains says no, Covers says yes
SELECT
  ST_Contains(ST_GeomFromText('POLYGON((0 0, 2 0, 2 2, 0 2, 0 0))'), ST_Point(0, 1)) AS contains,
  ST_Covers  (ST_GeomFromText('POLYGON((0 0, 2 0, 2 2, 0 2, 0 0))'), ST_Point(0, 1)) AS covers;
-- contains = false, covers = true
```

**Where you'll use it:** Site selection, catchment and accessibility analysis, data validation (for example, which parcels overlap a protected area), enrichment pipelines, and any dashboard that aggregates by region.

**Resources**
- [PostGIS Introduction workshop](https://postgis.net/workshops/postgis-intro/). Free, hands-on, still the best spatial SQL course.
- [DuckDB spatial function reference](https://duckdb.org/docs/current/core_extensions/spatial/functions) and [R-tree indexes](https://duckdb.org/docs/current/core_extensions/spatial/r-tree_indexes).
- *Spatial SQL: A Practical Approach to Modern GIS Using SQL* by Matt Forrest (Locate Press, 2023). From zero to spatial data science in PostGIS.
- [*Spatial Data Management with DuckDB*](https://leanpub.com/duckdb) by Qiusheng Wu. DuckDB-first, with Python integration.

---

## 04. CRS handling + axis order

![Axis order mistake and CRS rules](/assets/04-crs-axis-order.svg)

**Why it matters:** A coordinate is two numbers plus an agreement about what they mean. Get the agreement wrong and your point in Braunschweig lands in the Arabian Sea, or your area comes back in square degrees. These bugs don't throw errors. They ship to production.

**What you'll learn**
- The axis order trap: `EPSG:4326` is officially latitude/longitude, while `OGC:CRS84`, GeoJSON and most software use longitude/latitude.
- PROJJSON: the machine-readable way to describe a CRS, used inside GeoParquet.
- Which CRS to use for which job: storing, measuring and displaying.

**Focus on**

| Subtopic | What to understand |
|----------|--------------------|
| **Axis order** | `EPSG:4326` is defined lat/lon. `OGC:CRS84` is the same datum in lon/lat. GeoJSON (RFC 7946) is always lon/lat. Since GDAL 3 and PROJ 6, libraries respect the authority's order unless you say otherwise: `always_xy=True` in pyproj, `always_xy := true` in DuckDB's `ST_Transform`, `OAMS_TRADITIONAL_GIS_ORDER` in GDAL. |
| **PROJJSON** | A JSON encoding of WKT2 that carries the datum, axes and units. GeoParquet stores the CRS this way. If no CRS is given, the default is `OGC:CRS84`. Generate one with `projinfo EPSG:25832 -o PROJJSON -q`. |
| **Store, measure, display** | Store in a geographic CRS (CRS84/4326). Measure in a suitable projected CRS: a local UTM zone (EPSG:25832 covers most of Germany), or an equal-area CRS for areas (EPSG:3035 for Europe). Display web maps in EPSG:3857, but never measure in it. |
| **Datums + transformations** | ETRS89 and WGS84 differ by decimeters, which matters for cadastre and engineering. PROJ picks a transformation pipeline for you. Learn to check which one it picked. |

**Try it**

```python
from pyproj import Transformer

lon, lat = 10.5268, 52.2689  # Braunschweig

t = Transformer.from_crs("EPSG:4326", "EPSG:25832", always_xy=True)
print(t.transform(lon, lat))  # (604183.4, 5792044.7) in meters, correct

# Without always_xy, EPSG:4326 expects (lat, lon).
# Pass (lon, lat) anyway and you get a wrong result without any error.
```

**Where you'll use it:** Every single project. Merging datasets from different agencies, computing areas and distances, publishing GeoParquet, and debugging "why is my layer in the ocean".

**Resources**
- [PROJJSON specification](https://proj.org/en/stable/specifications/projjson.html).
- [GDAL: CRS and axis order](https://gdal.org/en/stable/tutorials/osr_api_tut.html#crs-and-axis-order). The official explanation of the lat/lon change.
- [pyproj Gotchas](https://pyproj4.github.io/pyproj/stable/gotchas.html). Read the axis order section twice.
- [RFC 7946 (GeoJSON)](https://datatracker.ietf.org/doc/html/rfc7946). Why GeoJSON is always lon/lat.
- [spatialreference.org](https://spatialreference.org/) and [epsg.io](https://epsg.io/). Look up any CRS with its WKT2 and PROJJSON.

---

## Checkpoint project: all four foundations in one hour

**Goal:** total building footprint per district of your city, computed from a planet-scale dataset without downloading it.

```sql
INSTALL spatial; LOAD spatial;
INSTALL httpfs;  LOAD httpfs;
SET s3_region = 'us-west-2';

-- 0. Find the latest Overture release (don't hardcode it)
SELECT latest FROM 'https://stac.overturemaps.org/catalog.json';

-- 1. CLOUD-NATIVE + COLUMNAR: only your bbox and 3 columns leave S3
CREATE TABLE buildings AS
SELECT id, height, geometry
FROM read_parquet(
  's3://overturemaps-us-west-2/release/<RELEASE>/theme=buildings/type=building/*',
  hive_partitioning = 1)
WHERE bbox.xmin > 10.45 AND bbox.xmax < 10.60     -- Braunschweig, change to your city
  AND bbox.ymin > 52.22 AND bbox.ymax < 52.32;

-- 2. Load your districts (most city open-data portals publish them)
CREATE TABLE districts AS SELECT * FROM ST_Read('data/raw/districts.geojson');
--    Check its CRS first. If it isn't lon/lat, transform it before joining.

-- 3. SPATIAL SQL + CRS: join, then measure in meters, not degrees
SELECT d.name,
       count(*) AS buildings,
       round(sum(ST_Area(ST_Transform(b.geometry, 'EPSG:4326', 'EPSG:25832', always_xy := true))) / 1e6, 3) AS footprint_km2
FROM buildings b
JOIN districts d ON ST_Within(ST_Centroid(b.geometry), d.geom)
GROUP BY d.name
ORDER BY footprint_km2 DESC;

-- 4. COLUMNAR again: write a Hilbert-sorted, compressed Parquet file
COPY (SELECT * FROM buildings ORDER BY ST_Hilbert(geometry))
TO 'data/processed/buildings.parquet' (FORMAT parquet, COMPRESSION zstd);
```

Why the last step matters: sorting by a Hilbert curve puts nearby buildings in the same row groups, so their bbox statistics become tight and future spatial filters can skip most of the file.

**Make it portfolio-ready:** add a `README` with the question, a screenshot of the map, the numbers, and one paragraph on limitations (for example, Overture coverage gaps, or centroid assignment for buildings that straddle a boundary).

---

## Suggested project structure

Use this layout for your Part 1 learning repo. It grows with you into Parts 2 to 6.

```
modern-geo-foundations/
├── README.md                 # what you learned, with links to each folder
├── pyproject.toml            # or environment.yml; pin duckdb, pyproj, geopandas
├── .gitignore                # data/raw/, *.duckdb, .env
├── data/
│   ├── raw/                  # never edited, never committed
│   ├── interim/              # scratch outputs
│   └── processed/            # final GeoParquet (Hilbert-sorted, zstd)
├── sql/
│   ├── 01_columnar/          # parquet_metadata, column pruning experiments
│   ├── 02_cloud_native/      # remote queries, STAC lookups
│   ├── 03_spatial_sql/       # predicates, joins, EXPLAIN plans
│   └── 04_crs/               # transforms, axis-order checks
├── notebooks/                # exploration only; logic goes into src/
├── src/geo_foundations/
│   ├── io.py                 # read/write helpers (local + s3)
│   ├── crs.py                # one place for all CRS decisions
│   └── queries.py            # SQL loaded from sql/
├── tests/
│   └── test_crs.py           # catches axis flips before production does
└── docs/
    └── til.md                # "today I learned" log, great content later
```

The single most valuable file in that tree:

```python
# tests/test_crs.py
from pyproj import Transformer

BRAUNSCHWEIG = (10.5268, 52.2689)  # lon, lat

def test_lonlat_to_utm32n_is_not_flipped():
    t = Transformer.from_crs("EPSG:4326", "EPSG:25832", always_xy=True)
    easting, northing = t.transform(*BRAUNSCHWEIG)
    assert round(easting, -2) == 604200     # 604183.4
    assert round(northing, -2) == 5792000   # 5792044.7
```

---

## Five mistakes these foundations prevent

1. **Downloading a 50 GB file to read 2 MB of it.** Query in place.
2. **Saving analytics results as GeoJSON or Shapefile.** Use GeoParquet: smaller, typed, and it keeps the CRS.
3. **Computing areas in EPSG:4326 or EPSG:3857.** Transform to a projected or equal-area CRS first.
4. **Using `ST_Contains` when you meant `ST_Covers`.** Points on boundaries silently disappear.
5. **Trusting that a coordinate pair is lon/lat.** Check the CRS, check the axis order, and write the test.

---

## Coming next in the series

- **Part 2:** Raster and arrays: COG, Zarr, Xarray, chunking
- **Part 3:** Finding and streaming Earth observation data with STAC
- **Part 4:** Spatial indexing at scale: H3, S2, Hilbert curves, partitioning
- **Part 5:** Geospatial data pipelines: orchestration, validation, testing
- **Part 6:** GeoAI: foundation models, segmentation, embeddings

Follow [@codewithboi](https://instagram.com/codewithboi) for each part. Building the checkpoint project? Tag me. I want to see your city.

*Links checked December 2026.*
