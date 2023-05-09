This page contains details about what parts of the framework each test exercises.


| Name | Framework stage(s) | Data Source(s) | Description |
| --- | ----------- | ----------- | ----------- |
| test_all_bathymetry_into_dem_wellington | `RawLidarDemGenerator`, `RiverBathymetryGenerator`, `WaterwayBedElevationEstimator`, `HydrologicDemGenerator` | Online vector Linz land & bathymetry_contours, Online  LiDAR OpenTopography | Tests all but the roughness stage |
| test_all_bathymetry_into_dem_wellington_with_roughness |  `RawLidarDemGenerator`, `RiverBathymetryGenerator`, `WaterwayBedElevationEstimator`, `HydrologicDemGenerator`, `RoughnessLengthGenerator` | Online vector Linz land & bathymetry_contours, Online  LiDAR OpenTopography | Tests all framework stages |
| test_measured_river_into_dem_westport |  |  |  |
| test_measured_river_westport|  |  |  |

