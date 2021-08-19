# Required Software
See the `environment_windows.yml` or `environment_linux.yml` depending on your operating system under root for a list of package dependencies.

# Required Credentials
Several of the data servies GeoFabrics can pull data from require an API key before they can be accessed. You will have to create these before they can be used, and specify them in your instruction file for normal use of GeoFabrics, or in an `.env` file for running the GeoFabrics unit tests. See [.env_API_file](https://github.com/rosepearson/GeoFabrics/wiki/Testing#.env_API_file) for instructions on creating a `.env` file.

* Create a [LINZ](https://data.linz.govt.nz/) login and API key to pull vector data from the LINZ data service. Create your API at [LINZ API](https://data.linz.govt.nz/my/api/) once logged in.
* Create a [LRIS](https://lris.scinfo.org.nz/) login and API key to pull vector data from the LRIS data service. Create your API at [LRIS API](https://lris.scinfo.org.nz/my/api/) once logged in.