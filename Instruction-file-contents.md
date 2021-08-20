The `GeoFabricsGenerator` in geofabrics `processor` module accepts the contents of a JSON `instruction` file as a dictionary. The page briefly details the supported instruction file structure before providing links to different example instruction files.

# Basic structure
The instruction file has the following basic structure, where the `"apis"` keyword and contents is optional and only specified if data is being pulled from remote locations.

```
{ "instructions":  {
    "output": {    
        "crs": { "horizontal": 2193, "vertical": 7839 },
        "grid_params": { "resolution": 10 },
    },
    "data_paths": { "result_dem": "path/to/results_dem.nc", "catchment_boundary": "path/to/catchment.zip" },
    "apis": { "open_topography": "True", 
              "linz": { "land": { "layers": [51153], "type": "GEOMETRY" }
    }
    "general": {}
    }
}
```
## Output

## `data_paths`
The `"data_paths"` specify the local location where data is to read from or written to. All paths should be a forward-slash separated file path. Accepted `"data_paths"` keywords are:
1. `"catchment_boundary"` - The location to the catchment boundary polygon within which to generate a DEM.
2. `"temp_raster"` - The location to temporarily download a file used in the DEM generation process. Note we hope to remove the need for this in the future.
3. `"result_dem"` - The location to save the generated DEM to. 
4. `"local_cache"` - The location to download a copy of remotely sourced data. This is required if the `"apis"` keyword is specified. [Optional]
5. `"land"` - The location of a local copy of a polygon defining the land (i.e. [NZ Coastline](https://data.linz.govt.nz/layer/51153-nz-coastlines-and-islands-polygons-topo-150k/)). [Optional]
6. `"bathymetry_contours"` - The location of a local copy of a vector file defining the bathymetry contours (i.e. [NZ Dpth Contours](https://data.linz.govt.nz/layer/50448-depth-contour-polyline-hydro-190k-1350k/)). [Optional]
7. `"benchmark_dem"` - The location of a DEM file if you want your DEM to be compared against it. This is used for testing during developement. [Optional]

## `apis`
The `"apis"` [Optional] specify the remote location where data is to be read from. Accepted `"apis"` keywords are:
1. `"open_topography"` - Specify and set to `"True"` if LiDAR data is to be pulled from OpenTopography.
2. `"linz"` - Specify this if you want vector data to be downloaded from the LINZ Data Service. This requires a `"key": "YOUR_LINZ_API_KEY"` to be specified, and layer/type pairs for the specific vector data you want to download. Accepted vector data are `"land"` and `"bathymetry_contours"`. Examples of such data on the LDS are [land](https://data.linz.govt.nz/layer/51153-nz-coastlines-and-islands-polygons-topo-150k/) and [data](https://data.linz.govt.nz/layer/50448-depth-contour-polyline-hydro-190k-1350k/).

# Examples
Check out the instruction.json files for each test for examples of the instruction keywords.

## Example - pull data remotely
[instruction file](https://github.com/rosepearson/GeoFabrics/blob/main/tests/test_processor_remote_all_westport/test_processor_remote_all_westport.py)


# Example - from local data
[instruction file](https://github.com/rosepearson/GeoFabrics/blob/main/tests/test_processor_local_files/test_processor_local_files.py)