This page contains details about what parts of the framework each test exercises.


| Name | Framework stage(s) | Data Source(s) | Description |
| --- | ----------- | ----------- | ----------- |
| test_all_bathymetry_into_dem_wellington | `RawLidarDemGenerator`, `RiverBathymetryGenerator`, `WaterwayBedElevationEstimator`, `HydrologicDemGenerator` | Online vector Linz land & bathymetry_contours, Online  LiDAR OpenTopography | Tests all but the roughness stage |
| test_all_bathymetry_into_dem_wellington_with_roughness |  `RawLidarDemGenerator`, `RiverBathymetryGenerator`, `WaterwayBedElevationEstimator`, `HydrologicDemGenerator`, `RoughnessLengthGenerator` | Online vector Linz land & bathymetry_contours, Online  LiDAR OpenTopography | Tests all framework stages |
| test_measured_river_into_dem_westport | `RawLidarDemGenerator`, `MeasuredRiverGenerator`, `HydrologicDemGenerator`  | Online  LiDAR OpenTopography & Local river survey data  | Tests riverbed interpolation and incorporating this into a DEM |
| test_measured_river_westport | `MeasuredRiverGenerator` | Local river survey data | Tests the riverbed interpolation stage |
| test_multiple_lidar_ground_only |  |  |  |
| test_multiple_lidar_ground_only_roughness |  |  |  |
| test_processor_local_files |  |  |  |
| test_processor_local_files_limited_offshore_res |  |  |  |
| test_processor_local_files_offshore_after |  |  |  |
| test_processor_local_files_with_roughness |  |  |  |
| test_processor_remote_all_westport_ground_only |  |  |  |
| test_processor_remote_tiles_wellington |  |  |  |
| test_processor_remote_tiles_wellington_elevation_filter |  |  |  |
| test_processor_remote_tiles_westport_ground_only |  |  |  |
| test_raster_download_westport |  |  |  |
| test_river_bathymetry_osm_wellington |  |  |  |
| test_river_bathymetry_wellington |  |  |  |
| test_waterways_bathymetry_wellington |  |  |  |


