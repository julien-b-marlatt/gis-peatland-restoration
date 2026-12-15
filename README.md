# gis-peatland-restoration
Combining vector (land cover) and raster (elevation) data to identify favorable peatland restoration areas in Wicklow National Park, Ireland

## Data
Data available upon request

## Tools Used
* ArcGIS Pro

## Methodology
* Created new ploygon shapefile to identify an area of interest (AOI)
* Clipped elevation data (raster) and land classification data (vector) to my AOI
* Created random sample of points within my AOI
* Intersected these data with vector layer
* Extracted values to points from the raster layer
* Calculate the slope from the elevation data and create a new table for areas where elevation > 150m and slope is <1% (ideal for peatland that is prominent in Wicklow National Park)
* Create maps to visualize favorable peatland restoration areas and current land classifications

## Analysis
* Identify zones in the AOI that are favorable to peatlands (elevation > 150m and slope is <1%)
* Note what land classification is currently in that zone

## Future Analysis
* Estimate economic cost/benefit of changing the land classifications in the proposed zones from their current class to peatland
* Estimate net CO2e emissions of restoring peatlands in the proposed zones
