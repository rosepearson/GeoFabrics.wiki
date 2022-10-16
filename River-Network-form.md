The River Bed estimation process relies on a river network that contains relational information relating reaches to each other and flow and friction information per reach.

The river environment classification networks published in Aotearoa New Zealand were used to inform the expected form of a network file. These can be read in as a `geopandas.GeoDataFrame` with columns including:
* reach ID - this is unique to each reach
* catchment area - the upstream catchment area
* to_node - the upstream network 'node' associated with the reach
* from_node - the downstream network 'node' associate with the reach

A reach friction and flow value is also expected for each reach. These should be added to the networks as additional columns. Where:
* flow - the mean annual flow per reach
* friction - the Manning's n friction per reach.

# Example 
Code for cleaning up REC1 and also combining it with a CSV of flows and frictions and reach ids.
```
rec1=geopandas.read_file(r"path\to\rec1.shp")
flow_and_friction=pandas.read_csv(r"path\to\bathy_dn1.csv.gz")



