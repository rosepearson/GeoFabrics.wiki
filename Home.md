Welcome to the GeoFabrics wiki!

# Introduction
The GeoFabrics and associated sub-packages include routines and classes for combining point (i.e. LiDAR), vector (i.e. catchment of interest, infrastructure) and raster (i.e. reference DEM) to generate a hydrologically conditioned raster. This work has been initiated under the Endeavour funded [Increasing flood resilience across Aotearoa](https://niwa.co.nz/natural-hazards/research-projects/m%C4%81-te-haumaru-%C5%8D-te-wai-increasing-flood-resilience-across-aotearoa-0) project.

## Fetching geospatial data from web APIs
GeoFabrics also contains support for downloading all LiDAR tiles from OpenTopography, or a particular vector layer from the LINZ data service. In both cases this data is only downloaded within a spectified polygon (catchment region). This functionality is contained in the lidar_fetch module for LiDAR, and the vector_fetch model for vector data. It can be used independently of the other geofabrics modules (aside from a slight dependency on the geometry module) and will be separated into an independent package in issue 23. Example of its usage can be found in `tests/test_lidar_fetch` and `tests/test_vector_fetch`.

## Core DEM generation routines
The core DEM generation processing chain in GeoFabrics is contained in the processor module. The code flow is controlled within the run routine of the GeoFabricsGenerator class based on the contents of an JSON instruction file passed in at construction. This instruction file specifies the data sources to use during the DEM generation as well as other code flow logic.

# Wiki pages
* [Package Install Instructions](https://github.com/rosepearson/GeoFabrics/wiki/Package-Install-Instructions)
  * [Package Requirements](https://github.com/rosepearson/GeoFabrics/wiki/Requirements)
* [Testing](https://github.com/rosepearson/GeoFabrics/wiki/Testing)
* [Basic Usage instructions](https://github.com/rosepearson/GeoFabrics/wiki/Basic-Usage-instructions)
  * [Instruction file contents](https://github.com/rosepearson/GeoFabrics/wiki)
