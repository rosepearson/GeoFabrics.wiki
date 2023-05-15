This page contains details about what parts of the framework each test exercises.


| Name | Framework stage(s) | Data Source(s) | Description |
| --- | ----------- | ----------- | ----------- |
| test_dem_generation_local_1| `RawLidarDemGenerator`, `HydrologicDemGenerator` | Local vector, Local LiDAR | Test basic DEM generation |
| test_dem_generation_local_2 | `RawLidarDemGenerator`, `HydrologicDemGenerator` | Local vector, Local LiDAR | Test automatic reduction in the offshore contour sampling if too many points. (Added for solving RBF interpolant. Maybe remove now that the default is linear.) |
| test_dem_generation_local_3 | `RawLidarDemGenerator`, `HydrologicDemGenerator` | Local vector, Local LiDAR | Test is the same if adding the offshore in a separate step. |
| test_dem_generation_multiple | `RawLidarDemGenerator`, `HydrologicDemGenerator` | Online LiDAR OpenTopography | Use multiple LiDAR datasets |
| test_dem_generation_westport_1 | `RawLidarDemGenerator`, `HydrologicDemGenerator` | Online vector LINZ, Online LiDAR OpenTopography | Test ground classification filtering. |
| test_dem_generation_wellington_1 | `RawLidarDemGenerator`, `HydrologicDemGenerator` | Online vector LINZ, Online LiDAR OpenTopography | Test basic DEM generation. |
| test_dem_generation_wellington_2 | `RawLidarDemGenerator`, `HydrologicDemGenerator` | Online LiDAR OpenTopography | Test filtering LiDAR by elevation to remove noise |
| test_dem_generation_westport_2 | `RawLidarDemGenerator`, `HydrologicDemGenerator` | Online LiDAR OpenTopography | Test basic DEM generation |
| test_dem_generation_westport_3 | `RawLidarDemGenerator`, `HydrologicDemGenerator` | Online LiDAR OpenTopography | Test filtering LiDAR by point classification |
| test_dem_generation_westport_4 | `RawLidarDemGenerator`, `HydrologicDemGenerator` | Online vector LINZ, Online raster LINZ, Online LiDAR OpenTopography | Test raster download. |
| test_many_stages_local | `RawLidarDemGenerator`, `RiverBathymetryGenerator`, `RoughnessLengthGenerator` | Local vector, Local LiDAR | Test basic DEM and roughness generation. |
| test_many_stages_multiple | `RawLidarDemGenerator`, `HydrologicDemGenerator`, `RoughnessLengthGenerator` | Online LiDAR OpenTopography | Use multiple LiDAR datasets |
| test_many_stages_wellington_1 | `RawLidarDemGenerator`, `RiverBathymetryGenerator`, `WaterwayBedElevationEstimator`, `HydrologicDemGenerator` | Online vector LINZ, Online LiDAR OpenTopography | Tests all but the roughness stage |
| test_many_stages_wellington_2 |  `RawLidarDemGenerator`, `RiverBathymetryGenerator`, `WaterwayBedElevationEstimator`, `HydrologicDemGenerator`, `RoughnessLengthGenerator` | Online vector LINZ, Online LiDAR OpenTopography | Tests all framework stages |
| test_many_stages_westport | `RawLidarDemGenerator`, `MeasuredRiverGenerator`, `HydrologicDemGenerator`  | Online vector LINZ, Online LiDAR OpenTopography  | Tests riverbed interpolation and incorporating this into a DEM |
| test_riverbed_estimation_wellington_1 | `RiverBathymetryGenerator` | Online vector LINZ and OSM, Online LiDAR OpenTopography | Test riverbed elevation estimation from OSM. |
| test_riverbed_estimation_wellington_2 | `RiverBathymetryGenerator` | Online vector LINZ, Online LiDAR OpenTopography | Test riverbed elevation estimation without OSM. |
| test_riverbed_interpolated_wellington | `MeasuredRiverGenerator` | Local elevation cross sections | Tests the riverbed interpolation stage |
| test_waterways_estimation_wellington | `WaterwayBedElevationEstimator` | Online vector LINZ and OSM, Online LiDAR OpenTopography | Test waterbed elevation estimation. |


