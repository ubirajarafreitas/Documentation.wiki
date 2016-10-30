# GLUE WEB Metadata Documentation
## Map Initialization Table
Defines which maps will be preloaded in a map, given a user profile

### Table Name:MapInitialization
**Map Initialization**

Name|Content|Description
---|---|---|
id|integer|Unique identification
prf_id|integer|Foreign key to Profile table
map_name|varchar(32)|Layer name
map_type|char[3]|XYZ/OSM/WMS/WFS/WCS/GWS
address|varchar(128)|URL or OGC/SFS layer table name
tile_format|char[16]|image.jpg/image.png
visbility|boolean|true/false
min_res|integer| 0-24
max_res|integer|0-24, must be greater than min-res
server_min_res|integer|0-24
server_max_res|integer|0-24 must be greater than server-min-res
min_scale|integer|scale denominator: 1-5000000
max_scale|integer|scale denominator:1-5000000
transition|char[16]|resize/
opacity|float|0-1
transparent|boolean|true/false

