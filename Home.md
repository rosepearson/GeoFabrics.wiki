Welcome to the GeoFabrics wiki!

# Introduction
The `GeoFabrics` and associated sub-packages include routines and classes for combining point (i.e. LiDAR), vector (i.e. catchment of interest, infrastructure) and raster (i.e. reference DEM) to generate a hydrologically conditioned raster. This work has been initiated under the Endeavour funded [Mā te haumaru ō te wai](https://niwa.co.nz/natural-hazards/research-projects/m%C4%81-te-haumaru-%C5%8D-te-wai-increasing-flood-resilience-across-aotearoa-0) (Increasing flood resilience across Aotearoa) project.

Support has been added for distributed computing environments using Dask, so that DEM generation can be spread across many processors.

`GeoFabrics` is a Python library. [Black](https://github.com/psf/black) is used to ensure strict adherence to [PEP8](https://peps.python.org/pep-0008/) standards and a line length of 88.

![DEM_generation_workflow](https://user-images.githubusercontent.com/22883860/161160505-e4f35d17-a517-4416-9451-86610868dbce.png)


## Fetching geospatial data from web APIs
`GeoFabrics` utilises the [geoapis](https://github.com/niwa/geoapis) python package for downloading publicly available geospatial data. This is currently maintained by the same people as `GeoFabrics` and was split out of the `GeoFabrics` repository.

# Documentation
## API Docs
Sphinx combined with GitHub Pages is used to create web-hosted documentation from the embedded docstrings in the source code at [https://rosepearson.github.io/GeoFabrics/](https://rosepearson.github.io/GeoFabrics/)

## Wiki pages
Documentation specific to general usage, installation, testing and contribution of GeoFabrics can be found in the Wiki pages. 
* [Package Install Instructions](https://github.com/rosepearson/GeoFabrics/wiki/Package-Install-Instructions)
  * [Package Requirements](https://github.com/rosepearson/GeoFabrics/wiki/Requirements)
* [Basic Usage instructions](https://github.com/rosepearson/GeoFabrics/wiki/Basic-Usage-instructions)
  * [Instruction file contents](https://github.com/rosepearson/GeoFabrics/wiki)
  * [netCDF output file contents](https://github.com/rosepearson/GeoFabrics/wiki/netCDF-output-file-contents)
* [River Bathymetry Estimation](https://github.com/rosepearson/GeoFabrics/wiki/River-Bathymetry)
  * [River Geometry Characterisation](https://github.com/rosepearson/GeoFabrics/wiki/River-Geometry-Characterisation)
  * [Bathymetry Estimation Validation](https://github.com/rosepearson/GeoFabrics/wiki/Bathymetry-Estimation-Validation)
* [Testing and GitHub actions](https://github.com/rosepearson/GeoFabrics/wiki/Testing)
  * [Performance and Benchmarking](https://github.com/rosepearson/GeoFabrics/wiki/Performance-and-benchmarking)
  * [Spyder IDE Setup](https://github.com/rosepearson/GeoFabrics/wiki/Spyder-IDE-Setup)


# Package structure
The following diagram shows the package module and class structures. Inheritance is marked through colour connections, and classes included in other classes in indicated with arrows. The `processor` module contains pipelines that generate DEMs or other outputs based on the contents of instruction files. The `geometry`, `dem` and `bathymetry_estimation` modules contain classes to help with these generation pipelines.

![image](https://user-images.githubusercontent.com/22883860/160971260-f5f21b9e-b120-4781-b149-7c2cc0adf392.png)

## DEM generation routines - `processor` module
The core DEM generation processing chain in `GeoFabrics` is contained in the processor module. The code flow is controlled within the `run` routines of the various pipeline classes (inherited from the same abstract `BaseProcessor` class) based on the contents of an JSON `instruction` file passed in at construction. The [instruction file](https://github.com/rosepearson/GeoFabrics/wiki/Instruction-file-contents) (link to wiki page) specifies the data sources to use during the DEM generation as well as other code flow logic. `Dask` is used to allow parallel processing across many CPU cores hydrologically conditioned DEM from LiDAR with more details under [performance and bench-marking](https://github.com/rosepearson/GeoFabrics/wiki/Performance-and-benchmarking). 

The `main.py` script is used as an entry point to the library. It determines which processor class(es) to run based on the instruction file contents. See [instruction file](https://github.com/rosepearson/GeoFabrics/wiki/Instruction-file-contents) (link to wiki page) for details on how `main.py` selects which processor classes to run, and [Basic usage](https://github.com/rosepearson/GeoFabrics/wiki/Basic-Usage-instructions#Entry-point-scripts) for details on how to run `main.py`.

Each of pipeline class supports slightly different functionality as described below. 

* The `LidarDemGenerator` class - Construct a hydrologically conditioned DEM from LiDAR and bathymetry information. Generally most of the execution time is spent on the creation of the DEM from LiDAR, so a DEM of just the LiDAR region and its extents is also saved in case we want to add new bathymetry in the future.

* The `BathymetryDemGenerator` class - Construct a new hydrologically conditioned DEM from a DEM created by the `LidarDemGenerator` class and some bathymetry information. This allows additional bathymetry information to be added as it becomes available without the computation load associated with generating a DEM from LiDAR. 

* The `RiverBathymetryGenerator` class - Estimate river bathymetry depths from river flows, slopes, frictions and widths along a main channel, where the channel width and slope are estimated from DEM generated from LiDAR. More details at [River Bathymetry estimation](https://github.com/rosepearson/GeoFabrics/wiki/Bathymetry-Estimation).

* The `DrainBathymetryGenerator` class - Estimate waterway bed elevations from Open Street Maps (OSM). Drains and streams are considered, while rivers are ignored (expected to be considered in the `BathymetryDemGenerator` class). In the case of open waterways (i.e. no `tunnel` tag), no increases in elevation are enforced down slope. In the case of closed waterways (i.e. `tunnel` tag), the lowest elevation in the area is taken as the bed elevation.  

Basic instructions for running these processor pipelines are outlined in the [Basic Usage Instructions](https://github.com/rosepearson/GeoFabrics/wiki/Basic-Usage-instructions) page. 

