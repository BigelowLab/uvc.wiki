Prediction storage
================

Prediction storage is a bit of challenge as the prediction output is
approximately 2.4M numeric values (one per input road location). The
challenge is choosing a relative lightweight (small disk footprint),
quick (fast input-output) and faithful format (lossless). Below we
compare a selection of 4 choices… out of a sea of choices.

-   CSV (spatial points, gzipped) Portable, mostly lossless (binary-text
    loss of precision), slower IO, biggish files.

-   [GeoPackage](https://www.geopackage.org/) (spatial points) Portable,
    lossless, slow transaction, BIG files

-   [R serialized object](https://rdrr.io/r/base/readRDS.html) (spatial
    points) **Not** portable except within reasonably related instances
    of R, lossless, fast, small files.

-   [GeoTIFF](https://www.ogc.org/standards/geotiff) Portable, lossy,
    fast with small files (but that sort of depends upon resolution)

### Load example data

``` r
suppressPackageStartupMessages({
  library(dplyr)
  library(readr)
  library(sf)
  library(stars)
  library(microbenchmark)
  library(kableExtra)
})

CFG <- uvc::read_configuration("/mnt/ecocast/projectdata/uvc/mvc/versions/v0/v0.000/v0.000.yaml")

x <- readRDS(uvc::version_path(CFG, "xcast", "2022-09-14T000000.rds"))
x
```

    ## Simple feature collection with 2373364 features and 1 field
    ## Geometry type: POINT
    ## Dimension:     XY
    ## Bounding box:  xmin: -71.04643 ymin: 43.06724 xmax: -66.95177 ymax: 47.35997
    ## Geodetic CRS:  WGS 84
    ## # A tibble: 2,373,364 × 2
    ##     pred             geometry
    ##    <dbl>          <POINT [°]>
    ##  1 0.215  (-68.3285 47.35997)
    ##  2 0.229  (-68.32888 47.3597)
    ##  3 0.221   (-68.3285 47.3597)
    ##  4 0.238 (-68.32888 47.35943)
    ##  5 0.230  (-68.3285 47.35943)
    ##  6 0.247 (-68.32888 47.35916)
    ##  7 0.238  (-68.3285 47.35916)
    ##  8 0.257 (-68.32888 47.35889)
    ##  9 0.247  (-68.3285 47.35889)
    ## 10 0.269 (-68.32888 47.35862)
    ## # … with 2,373,354 more rows

### Writing to disk

``` r
PATH <- tempdir()
TEMPLATE <- uvc::raster_template()

FILES <- c(
  'rds' = file.path(PATH, "test.rds"),
  'csv' = file.path(PATH, "test.csv.gz"),
  'gpkg' = file.path(PATH, "test.gpkg"),
  'tif' = file.path(PATH, "test.tif")
)


save_as_rds <- function(x) {  saveRDS(x, file = FILES[['rds']]) ; NULL  } 
save_as_csv <- function(x) { write_csv(x, file = FILES[['csv']]) ; NULL}
save_as_gpkg <- function(x) { write_sf(x, FILES[['gpkg']], delete_dsn = TRUE) ; NULL }
save_as_geotiff <- function(x) { st_rasterize(x, template = TEMPLATE, file = FILES[['tif']]); NULL }

microbenchmark(save_as_rds(x), save_as_csv(x), save_as_gpkg(x), save_as_geotiff(x), times = 10L, unit = "s")
```

    ## Unit: seconds
    ##                expr       min        lq      mean    median        uq       max
    ##      save_as_rds(x)  7.459980  7.509977  7.537914  7.545308  7.558462  7.622037
    ##      save_as_csv(x) 18.463301 18.577007 19.399570 19.124580 19.850212 21.360044
    ##     save_as_gpkg(x) 37.534373 37.720887 38.169829 38.150852 38.602557 38.851715
    ##  save_as_geotiff(x)  3.624841  3.904530  4.063602  4.038079  4.138285  4.823709
    ##  neval
    ##     10
    ##     10
    ##     10
    ##     10

So, it’s faster to rasterize and write a geotiff than to write points…
but RDS is a close second.

### File sizes

``` r
fi <- file.info(FILES) |> 
  as_tibble() |> 
  dplyr::select(size) |> 
  mutate(name = names(FILES), .before = 1) |>
  mutate(size = size/1e6)
fi
```

    ## # A tibble: 4 × 2
    ##   name     size
    ##   <chr>   <dbl>
    ## 1 rds    22.3  
    ## 2 csv    33.5  
    ## 3 gpkg  254.   
    ## 4 tif     0.241

The rasterize version produces the smallest files (but depends upon
resolution of raster). Among the spatial points RDS yields the smallest
file.

### Reading from disk

``` r
read_as_rds <- function() { readRDS(file = FILES[['rds']]); NULL }
read_as_csv <- function() { read_csv(file = FILES[['csv']], show_col_types = FALSE); NULL }
read_as_gpkg <- function() { read_sf(FILES[['gpkg']]); NULL }
read_as_geotiff <- function() { read_stars(FILES[['tif']]); NULL }

microbenchmark(read_as_rds(), read_as_csv(), read_as_gpkg(), read_as_geotiff(), times = 10L, unit = "s")
```

    ## Unit: seconds
    ##               expr        min         lq        mean      median          uq
    ##      read_as_rds() 3.16599618 3.24523588 4.246878642 3.979519552  5.41880948
    ##      read_as_csv() 1.45568795 1.52810197 2.015469576 1.643578274  2.32499332
    ##     read_as_gpkg() 8.64359208 9.16596019 9.993798096 9.518392978 11.13507646
    ##  read_as_geotiff() 0.00358035 0.00415486 0.004407168 0.004326292  0.00451317
    ##           max neval
    ##   5.964858856    10
    ##   3.940218112    10
    ##  12.778188792    10
    ##   0.005893427    10

Again, the rasterized version is fastest, but for input it’s CSV that
shines. Keep in mind that raster is very lossy but CSV is mostly
lossless.
