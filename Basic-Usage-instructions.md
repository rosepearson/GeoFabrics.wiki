`GeoFabrics` and the DEM generation pipeline classes contained in the `processor` module are designed to be used in one of two ways. Each can either be accessed by importing the package then using the particular class directly, or through one of the entry point scripts in the root src directory. 

# Importing GeoFabrics
Basic code stub looks like:

```
from geofabrics import processor
import json
with open(r'path\to\file.json', 'r') as file_pointer:
            instructions = json.load(file_pointer)
runner = processor.DemGenerator(instructions)
runner.run()
```

Information about accepted instruction file key-words can be found in the Wiki under [Instruction file contents](https://github.com/rosepearson/GeoFabrics/wiki/Instruction-file-contents).

# Entry point scripts
Two scripts `main.py` and `benchmarking.py` are provided in the `src` folder to facilitate using the geofabrics package as a stand alone tool.
* `main.py` - running either of the DEM generation routines over a data-set given an instruction file to produce a DEM.
* `benchmarking.py` - running the `LidarDemGenerator` class over a data-set (best to make it over a small subset of the catchment) for a range of `chunk_sizes` and `numbers_of_cores` at a given `resolution, so that the best combination can be selected for the full-sized catchment.

## Running main.py script
In the conda environment defined in the `root\environment_linux.yml` or `root\environment_window.yml`, run the following:

`python src\main.py --instructions full\path\to\instruction.json`