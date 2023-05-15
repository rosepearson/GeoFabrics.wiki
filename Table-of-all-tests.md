This page contains details about what parts of the framework each test exercises.


| Name | Framework stage(s) | Data Source(s) | Description |
| --- | ----------- | ----------- | ----------- |
| test_all_bathymetry_into_dem_wellington | `RawLidarDemGenerator`, `RiverBathymetryGenerator`, `WaterwayBedElevationEstimator`, `HydrologicDemGenerator` | Online vector Linz land & bathymetry_contours, Online  LiDAR OpenTopography | Tests all but the roughness stage |
| test_all_bathymetry_into_dem_wellington_with_roughness |  `RawLidarDemGenerator`, `RiverBathymetryGenerator`, `WaterwayBedElevationEstimator`, `HydrologicDemGenerator`, `RoughnessLengthGenerator` | Online vector Linz land & bathymetry_contours, Online  LiDAR OpenTopography | Tests all framework stages |
| test_measured_river_into_dem_westport | `RawLidarDemGenerator`, `MeasuredRiverGenerator`, `HydrologicDemGenerator`  | Online  LiDAR OpenTopography & Local river survey data  | Tests riverbed interpolation and incorporating this into a DEM |
| test_measured_river_westport | `MeasuredRiverGenerator` | Local river survey data | Tests the riverbed interpolation stage |
| test_multiple_lidar_ground_only | `RawLidarDemGenerator`, `HydrologicDemGenerator` |  |  |
| test_multiple_lidar_ground_only_roughness | `RawLidarDemGenerator`, `HydrologicDemGenerator`, `RoughnessLengthGenerator` |  |  |
| test_processor_local_files | `RawLidarDemGenerator`, `HydrologicDemGenerator` |  |  |
| test_processor_local_files_limited_offshore_res | `RawLidarDemGenerator`, `HydrologicDemGenerator` |  |  |
| test_processor_local_files_offshore_after | `RawLidarDemGenerator`, `HydrologicDemGenerator` |  |  |
| test_processor_local_files_with_roughness | `RawLidarDemGenerator`, `RiverBathymetryGenerator`, `RoughnessLengthGenerator` |  |  |
| test_processor_remote_all_westport_ground_only | `RawLidarDemGenerator`, `HydrologicDemGenerator` |  |  |
| test_processor_remote_tiles_wellington | `RawLidarDemGenerator`, `HydrologicDemGenerator` |  |  |
| test_processor_remote_tiles_wellington_elevation_filter | `RawLidarDemGenerator`, `HydrologicDemGenerator` |  |  |
| test_processor_remote_tiles_westport | `RawLidarDemGenerator`, `HydrologicDemGenerator` |  |  |
| test_processor_remote_tiles_westport_ground_only | `RawLidarDemGenerator`, `HydrologicDemGenerator` |  |  |
| test_raster_download_westport | `RawLidarDemGenerator`, `HydrologicDemGenerator` |  |  |
| test_river_bathymetry_osm_wellington | `RiverBathymetryGenerator` |  |  |
| test_river_bathymetry_wellington | `RiverBathymetryGenerator` |  |  |
| test_waterways_bathymetry_wellington | `WaterwayBedElevationEstimator` |  |  |


