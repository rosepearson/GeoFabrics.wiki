The `LidarDemGenerator` class is the main entry point. This can either be accessed by importing the package then using the class directly, or through the main.py script in the root src directory. 

The `BathymetryDemGenerator` class can also be accessed by directly importing the package, or with the main.py script with an `instruction.json` file containing the `dense_dem` data_paths key-word. 

Information on the contents of the instruction files required as inputs to `GeoFabricsGenerator` can be found at: [Instruction file contents](https://github.com/rosepearson/GeoFabrics/wiki/Instruction-file-contents), and information for running `main.py` or individual unit tests in Spyder can be found at [Spyder-IDE-Setup](https://github.com/rosepearson/GeoFabrics/wiki/Spyder-IDE-Setup)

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

# Running main.py script
In the conda environment defined in the root\environment.yml, run the following:

`python src\main.py --instructions full\path\to\instruction.json`