We use [yaml R package](https://CRAN.R-project.org/package=yaml) to store configurations. Once read into R the configuration is a named list - you can access the elements by name.  Easy!

Other than being readable/writeable as a YAML, there are no rules about what goes into a configuration.  Obviously the idea is to embedded as many reasonable user options into the configuration as possible (without being silly).  Once you have a system that works for you workflow, then multiple versions of the configuration can be made.  


### Read a configuration

```
CFG <- uvc::read_configuration("/path/to/config.yaml")
```

### Parts of a configuration (a suggestion)

[An example yaml](https://github.com/BigelowLab/uvc/blob/main/inst/docs/v0.000.yaml) shows a number of sections:

#### A header section

A header section isn't labeled as such, but it provides globally constant values.  Some are just for programmer's
convenience.  Some define the study are of interest which can be converted to spatial object.

```
version: v0.000
name: mvc
longname: Moose Vehicle Collision
datapath: /mnt/ecocast/projectdata/uvc/mvc
bbox:
  xmin: -71.1
  ymin:  43
  xmax: -67
  ymax: 47.5
```

#### Inputs

Here we define both occurrence and covariate data.  The names chosen for elements are used within scripts you develop.

Note the special case `$datapath` - anywhere this is encountered in the YAML the value is replaced by the actual path specified as `datapath` in the global header.

```
occurence:
  filename: $datapath/occur/occur.csv.gz
covariates:
  static:
    roads:
      filename: $datapath/covars/road_data.csv.gz
    meogis:
      path: $datapath/covars/static_layers
      vars:
        - elevation
        - forest_distance
        - moose_harvest
        - road_type
        - speed_limit
        - wetland_distance
        - land_type
      template: road_location_longlat.tif
  dynamic:
    nam:
      - mean_relhum
      - mean_sndep
      - mean_trnstr
      - mean_vegcvr
    solar:
      - solar_elevation
      - solar_azimuth_u
```      

#### Model parameters

Here you can define which `package::function` to build your model, as well as information on how to split the occurences into test/train groups.

Below we specify `dimso::maxent` as the model engine, with 20/80 split into testing/training.  We specify the seed value for the random number generator so that a guven result can be replicated.  To not specify a seed value (or any other value) set it equal to tilde (`~') which is interpreted by `yaml::read_yaml()` as `NULL`.

```
model:
  engine: dismo::maxent
  split: 0.2
  seed: 19951218
  nmin: 3 
  nback: 5000
  window:
    - -5.0
    - 5.0
```

#### Prediction

Below we define the interval, in hours, to make predictions for a given day, as well as declaring the output type.

Deep down, we feed the prediction spatial point data.  The `rds` format will save that as a serialized R data object on disk. Alterenatively, you could save this as a rasterized object in GeoTIFF format.  The options are 

 + "none" don't save the prediction
 
 + "csv" save the prediction in CSV format (gzipped)
 + "rds" save a serialized spatial point dataset (fast and small)
 + "raster" rasterize and save as a GEOTIFF

You can specify multiples.  To save as 'rds' and 'raster' set format equal to "rds+raster" 

```
prediction:
  step: 1
  format: rds
```