This page contains details about what parts of the framework each test exercises.


| Name | Framework stage(s) | Data Source(s) | Description |
| --- | ----------- | ----------- | ----------- |
| test_all_bathymetry_into_dem_wellington | `RawLidarDemGenerator`, `RiverBathymetryGenerator`, `WaterwayBedElevationEstimator`, `HydrologicDemGenerator` | Online vector LINZ, Online LiDAR OpenTopography | Tests all but the roughness stage |
| test_all_bathymetry_into_dem_wellington_with_roughness |  `RawLidarDemGenerator`, `RiverBathymetryGenerator`, `WaterwayBedElevationEstimator`, `HydrologicDemGenerator`, `RoughnessLengthGenerator` | Online vector LINZ, Online LiDAR OpenTopography | Tests all framework stages |
| test_measured_river_into_dem_westport | `RawLidarDemGenerator`, `MeasuredRiverGenerator`, `HydrologicDemGenerator`  | Online vector LINZ, Online LiDAR OpenTopography  | Tests riverbed interpolation and incorporating this into a DEM |
| test_measured_river_westport | `MeasuredRiverGenerator` | Local elevation cross sections | Tests the riverbed interpolation stage |
| test_multiple_lidar_ground_only | `RawLidarDemGenerator`, `HydrologicDemGenerator` | Online LiDAR OpenTopography | Use multiple LiDAR datasets |
| test_multiple_lidar_ground_only_roughness | `RawLidarDemGenerator`, `HydrologicDemGenerator`, `RoughnessLengthGenerator` | Online LiDAR OpenTopography | Use multiple LiDAR datasets |
| test_processor_local_files | `RawLidarDemGenerator`, `HydrologicDemGenerator` | Local vector, Local LiDAR | Test basic DEM generation |
| test_processor_local_files_limited_offshore_res | `RawLidarDemGenerator`, `HydrologicDemGenerator` | Local vector, Local LiDAR | Test automatic reduction in the offshore contour sampling if too many points. (Added for solving RBF interpolant. Maybe remove now that the default is linear.) |
| test_processor_local_files_offshore_after | `RawLidarDemGenerator`, `HydrologicDemGenerator` | Local vector, Local LiDAR | Test is the same if adding the offshore in a separate step. |
| test_processor_local_files_with_roughness | `RawLidarDemGenerator`, `RiverBathymetryGenerator`, `RoughnessLengthGenerator` | Local vector, Local LiDAR | Test basic DEM and roughness generation. |
| test_processor_remote_all_westport_ground_only | `RawLidarDemGenerator`, `HydrologicDemGenerator` | Online vector LINZ, Online LiDAR OpenTopography | Test ground classification filtering. |
| test_processor_remote_tiles_wellington | `RawLidarDemGenerator`, `HydrologicDemGenerator` | Online vector LINZ, Online LiDAR OpenTopography | Test basic DEM generation. |
| test_processor_remote_tiles_wellington_elevation_filter | `RawLidarDemGenerator`, `HydrologicDemGenerator` | Online LiDAR OpenTopography | Test filtering LiDAR by elevation to remove noise |
| test_processor_remote_tiles_westport | `RawLidarDemGenerator`, `HydrologicDemGenerator` | Online LiDAR OpenTopography | Test basic DEM generation |
| test_processor_remote_tiles_westport_ground_only | `RawLidarDemGenerator`, `HydrologicDemGenerator` | Online LiDAR OpenTopography | Test filtering LiDAR by point classification |
| test_raster_download_westport | `RawLidarDemGenerator`, `HydrologicDemGenerator` | Online vector LINZ, Online raster LINZ, Online LiDAR OpenTopography | Test raster download. |
| test_river_bathymetry_osm_wellington | `RiverBathymetryGenerator` | Online vector LINZ and OSM, Online LiDAR OpenTopography | Test riverbed elevation estimation from OSM. |
| test_river_bathymetry_wellington | `RiverBathymetryGenerator` | Online vector LINZ, Online LiDAR OpenTopography | Test riverbed elevation estimation without OSM. |
| test_waterways_bathymetry_wellington | `WaterwayBedElevationEstimator` | Online vector LINZ and OSM, Online LiDAR OpenTopography | Test waterbed elevation estimation. |


