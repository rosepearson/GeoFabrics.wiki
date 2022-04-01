The river width, slope and water surface elevation are estimated from 1 metre vegetation and ground LiDAR derived DEM along the river channel defined by REC 2.  

## The overall pipeline
This is done in three main steps:
1. Select channel to estimate from REC and create a ground and vegetation DEMs along the channel
2. Improve the REC defined channel centre-line alignment by detecting the actual channel location from sampled cross-section elevations along the channel.
3. Estimate the width and slope along from sampled cross-section elevations along the aligned channel.

![image](https://user-images.githubusercontent.com/22883860/159395950-3d6a7f78-90b3-4a3c-82b3-1e34e38a4e64.png)


## The width estimation algorithm
In both the alignment (step 2) and width (step 3) steps the channel width is estimated from cross sections using a threshold detection algorithm.

## Fixed threshold detection
In the initial width estimates as part of the alignment step are achieved with a fixed threshold detection algorithm. The sampled elevations along each cross section are traversed around the channel centre to detect adjacent samples that are either below the threshold over the estimated water surface elevation or NaN (as NaN can indicate water with no returns). The longest of these adjacent sections is then taken as the channel width and location for that cross section. This is done from the ground cross section elevations. The vegetation elevations are only used to ensure the NaN values are not just under a tree.

## Variable threshold detection
In the final width estimation as part of the - more to come.
