The GeoFabricsGenerator in geofabrics processor module accepts the contents of a JSON instruction file as a dictionary. The page briefly details the supported instruction file structure before providing links to different example instruction files.

# Basic structure
The instruction file has the following basic structure, where the `"apis"` keyword and contents is optional and only specified if data is being pulled from remote locations.

```
{ "instructions":  {
    "projection": 2193,
    "grid_params": { "resolution": 10 },
    "data_paths": { "result_dem": "path/to/results_dem.nc", "catchment_boundary": "path/to/catchment.zip" },
    "apis": { "open_topography": "True", 
              "linz": { "land": { "layers": [51153], "type": "GEOMETRY" }
        }
    }
}
```

The `"data_paths"` specify the local location where data is to read from or written to. Accepted `"data_paths"` keywords are:
1. `"catchment_boundary"` - The location to the catchment boundary polygon within which to generate a DEM.
2. `"temp_raster"` - The location to temporarily download a file used in the DEM generation process. Note we hope to remove the need for this in the future.
3. `"result_dem"` - The location location to save out the generated DEM. 
4. `"local_cache"` - The location to download a copy of remotely sourced data. This is required if the `"apis"` keyword is specified. [Optional]
5. `"land"` - The location of a local copy of a polygon defining the land (i.e. [NZ Coastline](https://data.linz.govt.nz/layer/51153-nz-coastlines-and-islands-polygons-topo-150k/)). [Optional]


# Example - pull data remotely

# Example - from local data