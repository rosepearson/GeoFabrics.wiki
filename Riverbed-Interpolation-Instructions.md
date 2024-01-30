These options control behaviour of the surveyed cross section elevations interpolation stage and are all grouped under the `measured` key-value.


* `cross_section_spacing` [Required int] - Defines the spacing between sampled cross sections along the river, which define where the river elevations are interpolated at. Spacing between long-sections (intermediate long sections). 

* `samples_per_section` [Required int] - The number of locations to interpolate the bed elevation along each sampled cross section.

* `estimate_fan` [Optional bool - default False ] - If True create a fan out to sea.