The river width, slope and water surface elevation are estimated from ground and vegetation DEMs (1 metre resolution) derived from LiDAR along a river channel. Currently the River Environment Classification (REC) version 2 has been used to defined the river channel, but the same basic approach could be applied to any river network.

# The overall pipeline
This is done in three main steps:
1. Select the REC channel to estimate and create a ground and vegetation DEMs along the channel
2. Improve the REC defined channel centre-line alignment by detecting the actual channel location from sampled cross-section elevations along the channel.
3. Estimate the width and slope along the channel from sampled cross-section elevations along the aligned channel.

![image](https://user-images.githubusercontent.com/22883860/161460431-491173d2-f48f-4edf-bafa-5f50fefd738b.png)

# Channel Alignment
The channel alignment process begins by sampling ground and vegetation elevations along cross sections down the length of a smooth spline of a REC defined channel centre-line. The sampled elevations are used to identify the 'most-likely' portion of the sampled cross section to be the channel (i.e. the widest deep bit). In cross sections where there is no ambiguity in the 'most likely' channel section, the midpoint of each 'most-likely' channel section are used to define a new _aligned spline_.

The 'most-likely' channel section in each cross section is estimated using a __fixed-threshold bi-directional edge detection algorithm__ applied to the sampled elevations at each cross section. The algorithm detects all regions less than a threshold within a certain distance to the centre of the cross section as shown below. The _threshold_ is calculated locally at each cross section as the estimated _water surface elevation_ plus the instruction file `min_bank_height` value. 

The number of detected sections wider than the instruction file `min_channel_width` value is used to check for any ambiguity in the 'most-likely' channel. Only cross sections with only one detected section wider than the instruction file `min_channel_width` value are used to define the new _aligned spline_. The _aligned spline_ is smoothed by the instruction file `width_centre_smoothing` value.

The minimum elevation along each cross section with in a distance of the cross section centre is recorded as a proxy for the water surface elevation. A [unimodal fit](https://analyticalsciencejournals.onlinelibrary.wiley.com/doi/epdf/10.1002/cem.935) is applied to ensure the water surface is monotonically increasing. This provides the estimate water surface elevation.



### Figure of fixed-threshold bi-directional edge detection algorithm

# Width and slope estimation
The channel width and slope are estimated from sampled cross sections along the aligned spline using an approach similar to that employed during the alignment step. The water surface is estimated as described in the alignment stage. The slope is then calculated as the derivative of the water surface elevation. This was is smoothed to ensure a positive non-zero slope estimate to avoid divide by zero errors.

The channel width is then estimated from the sampled cross section elevations using a variable-threshold bi-directional edge detection algorithm (shown below). This algorithm is an extension of the fixed-threshold bi-directional edge detection algorithm, where are additional step is added to increase the threshold value applied to the widest channel. The threshold is increased until either the elevations begin to reduce on one side or another of the `max_bank_height` attribute in the instruction file is reached.  

### Figure of variable-threshold bi-directional edge detection algorithm
