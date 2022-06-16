GeoFabrics supports the inclusion of river bathymetry data as part of the DEM generation process. The river bathymetry data must be paired bathymetry point data and a polygon defining the extents of the river. These are specified by the `river_bathymetry` and `river_polygons` instruction file options as described in the [Instruction file contents](https://github.com/rosepearson/GeoFabrics/wiki/Instruction-file-contents).

River bathymetry data can either come from measured observations, or be estimated using the `RiverBathymetryGenerator` processor module class. This page focuses on the estimation of river bathymetry data.

## Estimating River Bathymetry
The river bathymetry of a given channel is estimated in several stages:
1. The slope and width of the channel are estimated from LiDAR derived DEMs.
2. The flow and friction of the channel are derived from River Environment Classification (REC) at the reach level.
3. The depth of the channel is calculated from the river geometry and flow characteristics
4. The bed elevation of the channel is calculated from the depth and water elevation.

A basic validation of the approach has been preformed as described at [Bathymetry estimate validation](https://github.com/rosepearson/GeoFabrics/wiki/Bathymetry-Estimation-Validation)

## The pipeline including incorporation into a DEM
__*There is also an alternative pipeline were Open Street Maps is used to provide an  aligned river centreline. This removes the need for the alignment step.*__
The full pipeline of estimating river bathymetry data through including it in a DEM is shown below. 
![image](https://user-images.githubusercontent.com/22883860/161165653-fc39fbff-91d9-4d95-9b29-ca31cc61ff1a.png)

# 1. River width and slope estimation
The river width and slope (as well as water surface elevation) are estimated along a channel as detailed in the [River Geometry Characterisation](https://github.com/rosepearson/GeoFabrics/wiki/River-Geometry-Characterisation) page.

# 2. Flow and friction estimation
Flow and friction at each river environment classification (REC) version 1 reach are estimated as described below. The values at each reach are then mapped from REC version 1 to REC version 2.

* _Flow_ is estimated from the statistically based [flood statistics web-map](https://niwa.maps.arcgis.com/home/item.html?id=ae4316ef6bc842c4aed6a76b10b0c39e), which is based on the REC1 version 1 network. A 1 in 2.33 year flood return is used as the flow above which channel forming flow is caused. This is estimated from the provided flood returns using a Gumbel GFD. 

* _Friction_ is estimated for use in the uniform flow theory approach using [USGS tables](https://pubs.usgs.gov/sir/2006/5108/pdf/sir20065108.pdf) that map river type to n.  The REC version 1 bed sediment classification is used as a proxy for reach type. It is a weighted average of proportional cover of bed sediment using categories: 1–mud; 2–sand; 3–fine gravel; 4–coarse gravel; 5–cobble; 6–boulder; 7–bedrock, predicted from a boosted regression tree model. 

# 3. Depth estimation equations
Two equations based on different hydrologic assumptions as used to calculate depth given river width, slope, flow and in one case bed friction. Currently a minimum slope of 0.01% is assumed. Any slopes less than this are replaced by this slope.

## Uniform flow theory
This is based on the published approach [Estimating River Channel Bathymetry in Large Scale Flood Inundation Models](https://agupubs.onlinelibrary.wiley.com/doi/10.1029/2020WR028301) by Neal et al (or on [sharepoint](https://niwa.sharepoint.com/sites/FloodResilienceAotearoa/NationalFloodMapping/Shared%20Documents/Forms/AllItems.aspx?id=%2Fsites%2FFloodResilienceAotearoa%2FNationalFloodMapping%2FShared%20Documents%2FReference%20Papers%2FRiver%20Bathymetry%2FNeal%20et%20al%20WRR%202021%20channel%20bathymetry%2Epdf&parent=%2Fsites%2FFloodResilienceAotearoa%2FNationalFloodMapping%2FShared%20Documents%2FReference%20Papers%2FRiver%20Bathymetry) for those with access).

![image](https://user-images.githubusercontent.com/22883860/161170382-9db59baf-5790-4c14-b0c6-6db709b93d74.png)

## Hydraulic geometry
This is based on the published critique [Comment on ‘‘Flow resistance equations without explicit estimation of the resistance coefficient for coarse-grained rivers’’ by Rau ́lLo ́pez, JavierBarraga ́n, and M. A ́ngels Colomer](https://www.researchgate.net/publication/245099684_Comment_on_Flow_resistance_equations_without_explicit_estimation_of_the_resistance_coefficient_for_coarse-grained_rivers_by_Raul_Lopez_Javier_Barragan_and_M_Angels_Colomer)  by Rupp and Smart (or on [sharepoint](https://niwa.sharepoint.com/sites/FloodResilienceAotearoa/NationalFloodMapping/Shared%20Documents/Forms/AllItems.aspx?id=%2Fsites%2FFloodResilienceAotearoa%2FNationalFloodMapping%2FShared%20Documents%2FReference%20Papers%2FRiver%20Bathymetry%2FRupp%5F2007%5FComment%5Fon%5Fflow%5Fresistance%5Fequations%5Fwithout%5Fexplicit%5Festimation%5Fof%5Fthe%5Fresistance%5Fcoefficient%2Epdf&parent=%2Fsites%2FFloodResilienceAotearoa%2FNationalFloodMapping%2FShared%20Documents%2FReference%20Papers%2FRiver%20Bathymetry) for those with access).

![image](https://user-images.githubusercontent.com/22883860/161170540-42a1375b-eba7-4975-8d70-69d5c5dd1a12.png)

# 4. Bed elevation estimation
The depth equations give estimated river depths along a channel. This can be translated to a river bed elevation if you know the water surface elevation, which is estimated as part of the [River Geometry Characterisation](https://github.com/rosepearson/GeoFabrics/wiki/River-Geometry-Characterisation) process. The river bed elevation along the river channel is simply:

_river bed elevation = water surface elevation - river depth_