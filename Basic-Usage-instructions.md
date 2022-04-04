`GeoFabrics` and the DEM generation pipeline classes contained in the `processor` module are designed to be used in one of two ways. Either by:
* Importing the package then using the processor classes directly
* Executing one of the entry point scripts in the root src directory 

If you haven't yet installed `GeoFabrics`, check out [Package Install Instructions](https://github.com/rosepearson/GeoFabrics/wiki/Package-Install-Instructions).

# Importing GeoFabrics
Once installed, the `GeoFabrics` `processor` module can be directly imported and used. A basic code stub looks like:

```
from geofabrics import processor
import json
with open(r'path\to\file.json', 'r') as file_pointer:
            instructions = json.load(file_pointer)
runner = processor.LidarDemGenerator(instructions)
runner.run()
```

Information about accepted instruction file key-words can be found in the Wiki under [Instruction file contents](https://github.com/rosepearson/GeoFabrics/wiki/Instruction-file-contents).

# Entry point scripts
Alternatively, two scripts, `main.py` and `benchmarking.py`, are provided in the `src` folder to facilitate using the `GeoFabrics` package as a stand alone tool. These can be run in the conda environment defined in the `root\environment_linux.yml` or `root\environment_window.yml` with the following (substitute `benchmarking.py` for `main.py`):

```
python src\main.py --instructions full\path\to\instruction.json
```

* `main.py` - this runs the relevant DEM generation pipeline class given an instruction file to produce a DEM. The relevant pipeline class is determined by the contents of the instruction file. If a `dense_dem` is specified the `BathymetryDemGenerator` class is executed, if the `channel_bathymetry` section is  included the `RiverBathymetryGenerator` class is executed, and otherwise the `LidarDemGenerator` class is executed.

* `benchmarking.py` - this runs the `LidarDemGenerator` class over a data-set (best to make it over a small subset of the catchment) for a range of `chunk_sizes` and `numbers_of_cores` at a given `resolution`, so that the best combination from a performance perspective can be selected for the full-sized catchment. A plot showing the execution time of each combination is produced. More details including execution instructions can be found at the [Performance and Benchmarking](https://github.com/rosepearson/GeoFabrics/wiki/Performance-and-benchmarking) wiki page. 


