# Black style
`GeoFabrics` adheres to the [Black](https://github.com/psf/black) formatter. Spyder can be set to use [Black](https://github.com/psf/black) under preferences as described in this [slack overflow post](https://stackoverflow.com/questions/55698077/how-to-use-code-formatter-black-with-spyder).

# Run paths
If you are using spyder you can make the following changes to run main and the tests using Run (F5).

## Running main
Go to 'Run>Configuration per file...' and check the Command line options under General settings. Enter the following:

`--instructions full\path\to\your\instruction.json`

See image below:

![image](https://user-images.githubusercontent.com/22883860/127434946-782f3a51-ea8c-485e-baea-3bd6b33ee39a.png)

## Running a test
Go to 'Run>Configuration per file...' and check the The following directory under Working directory settings and specify the root of the repository with no quotes. Do this for each Python test file (usually one per test folder)

`full\path\to\the\repository\root`

See image below:

![image](https://user-images.githubusercontent.com/22883860/127434795-6d3848fb-6b2f-4ddf-ad4b-2450722f2f8d.png)

If you get an module import error for geofabrics module when running a test, try select 'Execute in a dedicated console' under the 'Console' section of the 'Run>Configuration per file...' window.