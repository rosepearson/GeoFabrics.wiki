This page contains details about what parts of the framework each test exercises.


| Name | Framework stage(s) | Data Source(s) | Description |
| --- | ----------- | ----------- | ----------- |
| test_all_bathymetry_into_dem_wellington | `RawLidarDemGenerator`, `RiverBathymetryGenerator`, `WaterwayBedElevationEstimator`, `HydrologicDemGenerator` | Online vector Linz, Online LiDAR OpenTopography | Tests all but the roughness stage |
| test_all_bathymetry_into_dem_wellington_with_roughness |  `RawLidarDemGenerator`, `RiverBathymetryGenerator`, `WaterwayBedElevationEstimator`, `HydrologicDemGenerator`, `RoughnessLengthGenerator` | Online vector Linz, Online LiDAR OpenTopography | Tests all framework stages |
| test_measured_river_into_dem_westport | `RawLidarDemGenerator`, `MeasuredRiverGenerator`, `HydrologicDemGenerator`  | Online vector Linz, Online LiDAR OpenTopography  | Tests riverbed interpolation and incorporating this into a DEM |
| test_measured_river_westport | `MeasuredRiverGenerator` | Local elevation cross sections | Tests the riverbed interpolation stage |
| test_multiple_lidar_ground_only | `RawLidarDemGenerator`, `HydrologicDemGenerator` | Online LiDAR OpenTopography | Use multiple LiDAR datasets |
| test_multiple_lidar_ground_only_roughness | `RawLidarDemGenerator`, `HydrologicDemGenerator`, `RoughnessLengthGenerator` | Online LiDAR OpenTopography | Use multiple LiDAR datasets |
| test_processor_local_files | `RawLidarDemGenerator`, `HydrologicDemGenerator` | Local vector, Local LiDAR | Test basic DEM generation |
| test_processor_local_files_limited_offshore_res | `RawLidarDemGenerator`, `HydrologicDemGenerator` | Local vector, Local LiDAR | Test will automatically reduce the offshore contour sampling if too many points. Was relevant when solving with an RBF interpolant. May want to remove now that the default is linear. |
| test_processor_local_files_offshore_after | `RawLidarDemGenerator`, `HydrologicDemGenerator` | Local vector, Local LiDAR | Test is the same if adding the offshore in a separate step. |
| test_processor_local_files_with_roughness | `RawLidarDemGenerator`, `RiverBathymetryGenerator`, `RoughnessLengthGenerator` | Local vector, Local LiDAR | Test basic DEM and roughness generation. |
| test_processor_remote_all_westport_ground_only | `RawLidarDemGenerator`, `HydrologicDemGenerator` | Online vector Linz, Online LiDAR OpenTopography | Test ground classification filtering. |
| test_processor_remote_tiles_wellington | `RawLidarDemGenerator`, `HydrologicDemGenerator` | Online vector Linz, Online LiDAR OpenTopography |  |
| test_processor_remote_tiles_wellington_elevation_filter | `RawLidarDemGenerator`, `HydrologicDemGenerator` |  |  |
| test_processor_remote_tiles_westport | `RawLidarDemGenerator`, `HydrologicDemGenerator` |  |  |
| test_processor_remote_tiles_westport_ground_only | `RawLidarDemGenerator`, `HydrologicDemGenerator` |  |  |
| test_raster_download_westport | `RawLidarDemGenerator`, `HydrologicDemGenerator` |  |  |
| test_river_bathymetry_osm_wellington | `RiverBathymetryGenerator` |  |  |
| test_river_bathymetry_wellington | `RiverBathymetryGenerator` |  |  |
| test_waterways_bathymetry_wellington | `WaterwayBedElevationEstimator` |  |  |


