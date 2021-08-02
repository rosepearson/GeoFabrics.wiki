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

# Example - pull data remotely

# Example - from local data