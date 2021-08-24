Welcome to the GeoFabrics wiki!

# Introduction
The `GeoFabrics` and associated sub-packages include routines and classes for combining point (i.e. LiDAR), vector (i.e. catchment of interest, infrastructure) and raster (i.e. reference DEM) to generate a hydrologically conditioned raster. This work has been initiated under the Endeavour funded [Increasing flood resilience across Aotearoa](https://niwa.co.nz/natural-hazards/research-projects/m%C4%81-te-haumaru-%C5%8D-te-wai-increasing-flood-resilience-across-aotearoa-0) project.

## Fetching geospatial data from web APIs
`GeoFabrics` utilises the [geoapis](https://github.com/niwa/geoapis) python package for downloading publicly available geospatial data. This is currently maintained by the same people as `GeoFabrics` and was split out of the `GeoFabrics` repository.

## Core DEM generation routines
The core DEM generation processing chain in `GeoFabrics` is contained in the processor module. The code flow is controlled within the run routine of the `GeoFabricsGenerator` class based on the contents of an JSON `instruction` file passed in at construction. This [instruction file](https://github.com/rosepearson/GeoFabrics/wiki/Instruction-file-contents) specifies the data sources to use during the DEM generation as well as other code flow logic.

Basic options include:
* Specification of which online data-services to get LiDAR and vector data from
* Inclusion of all or only ground classified LiDAR data
* Inclusion of bathymetry contour information for offshore interpolation

# Wiki pages
* [Package Install Instructions](https://github.com/rosepearson/GeoFabrics/wiki/Package-Install-Instructions)
  * [Package Requirements](https://github.com/rosepearson/GeoFabrics/wiki/Requirements)
* [Testing](https://github.com/rosepearson/GeoFabrics/wiki/Testing)
* [Basic Usage instructions](https://github.com/rosepearson/GeoFabrics/wiki/Basic-Usage-instructions)
  * [Instruction file contents](https://github.com/rosepearson/GeoFabrics/wiki)
