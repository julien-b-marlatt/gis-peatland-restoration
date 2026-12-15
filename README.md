# gis-peatland-restoration
Combining vector (land classification cover) and raster (elevation) data to identify favorable peatland restoration areas in Wicklow National Park, Ireland

## Data
Data available upon request

## Tools Used
* ArcGIS Pro

## Methodology
* Create new ploygon shapefile to isolate an area of interest (AOI)
* Clip elevation data (raster) and land classification data (vector) to the AOI
* Create random sample of points within the AOI
* Intersect these data with vector layer
* Extract values to points from the raster layer
* Calculate the slope from the elevation data
* Create a new table for areas where elevation > 150m and slope is <1% (ideal for peatland that is prominent in Wicklow National Park)
* Create maps to visualize favorable peatland restoration areas and current land classifications

## Analysis
* Identify areas in the AOI that are favorable to peatlands (elevation > 150m and slope is <1%)
* Note what land classification currently covers that zone

## Future Analysis
* Estimate economic cost/benefit of changing the land classifications in the identified areas from their current class to peatland
* Estimate net CO2e emissions of restoring peatlands in the identified areas
