These options control behaviour of the riverbed estimation stage and are all grouped under the `waterways` key-value.

The `drains` section is required if incorporating drains from Open Street Map (OSM). 

* `widths` [Required `dict`] - The widths respectively assumed for the OSM drains, streams and rivers. i.e. `{"drain": 5, "stream": 7.5, "river": 10}`. Note the rivers entry is optional. If it is omitted all rivers are ignored.