GeoFabrics supports the estimation of river bathymetry from channel slope and width estimates generated from LiDAR derived DEMs, and River Environment Classification (REC) derived reach level flow and friction estimates. 

# Depth estimation equations
Two equations are supported.

# Flow and friction estimation
* _Flow_ is estimated from the statistically based [flood statistics web-map](https://niwa.maps.arcgis.com/home/item.html?id=ae4316ef6bc842c4aed6a76b10b0c39e). A 1 in 2.33 year flood is used as that causing channel forming flow. This is estimated from the provided flood returns using a Gumbel GFD. 
* _Friction_ is estimated for use in the uniform flow theory approach using (USGS tables)[https://pubs.usgs.gov/sir/2006/5108/pdf/sir20065108.pdf] that maps river type to n.  We need to know the type of each reach.  We do have a classification of bed sediment that could be used a proxy, it is a weighted average of proportional cover of bed sediment using categories: 1–mud; 2–sand; 3–fine gravel; 4–coarse gravel; 5–cobble; 6–boulder; 7–bedrock, predicted from a boosted regression tree model. 
In both cases, the values at each reach are mapped from REC version 1 (which is used by the flood statistics web-map, and has the reach type classification) to REC version 2.

# River width and slope estimation
