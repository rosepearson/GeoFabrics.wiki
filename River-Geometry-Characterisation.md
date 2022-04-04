The river width, slope and water surface elevation are estimated from ground and vegetation DEMs (1 metre resolution) derived from LiDAR along a river channel. Currently the River Environment Classification (REC) version 2 has been used to defined the river channel, but the same basic approach could be applied to any river network.

# The overall pipeline
This is done in three main steps:
1. Select the REC channel to estimate and create a ground and vegetation DEMs along the channel
2. Improve the REC defined channel centre-line alignment by detecting the actual channel location from sampled cross-section elevations along the channel.
3. Estimate the width and slope along the channel from sampled cross-section elevations along the aligned channel.

![image](https://user-images.githubusercontent.com/22883860/161460431-491173d2-f48f-4edf-bafa-5f50fefd738b.png)

# Channel Alignment
The channel alignment process begins by sampling cross sections along a smooth spline through the REC defined channel centre line. The sampled cross sections are then used to identify the 'most likely' portion of the sampled cross section to be channel (i.e. the widest deep bit). The midpoints of each of the 'most-likely' channel sections are then used to define a new smoothed spline, where the `width_centre_smoothing` attribute in the instruction file defines the level of smoothing to applied.

The 'most likely' location of the channel is estimated from the sampled cross section elevations using a __fixed-threshold bi-directional edge detection algorithm__ (shown below) to detect all regions less than a threshold within a certain distance to the centre of the cross section. The threshold is set as the estimated water surface plus the `bank_threshold` attribute in the instruction file. The widest of these regions is then selected as the 'most likely' channel location. The number of possible channels wider than the `min_channel_width` attribute in the instruction file are recorded and only cross sections with only one channel greater than the `min_channel_width` are used to define the new smoothed spline.

The minimum elevation along each cross section with in a distance of the cross section centre is recorded as a proxy for the water surface elevation. A [unimodal fit](https://analyticalsciencejournals.onlinelibrary.wiley.com/doi/epdf/10.1002/cem.935) is applied to ensure the water surface is monotonically increasing. This provides the estimate water surface elevation.

### Figure of fixed-threshold bi-directional edge detection algorithm

# Width and slope estimation
The channel width and slope are estimated from sampled cross sections along the aligned spline using an approach similar to that employed during the alignment step. The water surface is estimated as described in the alignment stage. The slope is then calculated as the derivative of the water surface elevation. This was is smoothed to ensure a positive non-zero slope estimate to avoid divide by zero errors.

The channel width is then estimated from the sampled cross section elevations using a variable-threshold bi-directional edge detection algorithm (shown below). This algorithm is an extension of the fixed-threshold bi-directional edge detection algorithm, where are additional step is added to increase the threshold value applied to the widest channel. The threshold is increased until either the elevations begin to reduce on one side or another of the `max_bank_height` attribute in the instruction file is reached.  

### Figure of variable-threshold bi-directional edge detection algorithm
