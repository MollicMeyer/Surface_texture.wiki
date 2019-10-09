# Broad Themes
We wanted to address **three** factors that would influence particle size fraction variability through space. 
1. **Parent Material**
2. **Distance from Loess sources**
3. **Terrain Morphometry**

### Note:
Predictions for target variables (regression equations) from the Cubist Tree-based regression algorithm in conjunction with point data covariates are to be extrapolated beyond the training dataset through space. Therefore raster calculator is used on the stack of predictive covariates. Because we have a mixed bag of vector and raster data at varying resolutions, all vector data was converted to 3-m GeoTIFFs. The remaining covariates at differing resolutions (>3-m), were unaltered, as the cell value at coarser scales simply overlaps finer-resolution predictors when performing the regression regression prediction of target variables.

## Parent Material
The main method for handling this was to use the [Physiographic Sub Regions map](https://github.com/MollicMeyer/Surface_texture/blob/master/IA-PM800.png) as a categorical predictor. Cubist is able to make regression rules by parsing the dataset based on category, an excellent tool when implementing expert knowledge into predictions. Because the map is based on landscape scale physiography and parent material, we're killing two birds with one stone by relating the parent material to terrain morphometry (3). The original shapefile was converted to a 3-m raster via ArcGIS for desktop 10.7 (Arc) with _polygon to raster_ tool. 

## Distance from Loess Sources
We identified **five** major rivers that could possibly contribute to the loess source, i.e. the Missouri, Nishnabotna, Des Moines, Iowa, and Cedar Rivers. Additionally, the predominance of westerly winds led us to believe calculating euclidean distance east of each river source would be a valuable predictor. Hindsight is 20/20 and further reading makes me wonder if we should've also used distance **west** of the Mississippi. Many sedimentologists have postulated that swirling catabatic easterly winds east of the Des Moines lobe around the last glacial maximum (LGM) could've contributed to loess deposition in the eastern portion of the state. Nonetheless, we stand by the current methods for this case study.

![](https://github.com/MollicMeyer/Surface_texture/blob/master/MajorRiversLoessSource.jpg)

For each river polyline shapefile, the _euclidean distance_ tool in Arc was calculated. The tool also has a directional measure, which was critical, since we are concerned with distance east of each river. Each raster was written in geoTIFF (100-m resolution to save space) format into the same folder to perform some conditional looping. YAY! our first piece of script in python v 2.7 with Arc!

```## import modules
import arcpy, os
from arcpy import env
##enable overwriting
arcpy.env.overwriteOutput = True
##enable spatial analyst extension
from arcpy.sa import *
arcpy.CheckOutExtension("Spatial")

##set workspace where direction and distance rasters are saved
env.workspace = r'T:\Projects\Iowa\data\Loesssources'
##set folder to write to
outFolder = r'T:\Projects\Iowa\data\Loesssources\DistanceEast'

##list direction and distance rasters for looping
directionList = arcpy.ListRasters("*eucd*","TIF")
distanceList = arcpy.ListRasters("*euc_m*", "TIF")

#zip list for looping
rList = zip(directionList, distanceList)

#reclassify the rasters to 1 for east direction
#and to -1 for west direction; append to new list
eastlist = []
for d in rList:
    deast = Reclassify(d[0], "VALUE", RemapRange([[202.5, 337.5, 1], [-1, 202.49, 0], [337.51, 360, 0]]))
    eastlist.append(deast)

#save rasters with original name to outfolder
for d in rList:
    if d[0] != 0:
        eastdistances = d[1]
        eastdistances.save(outFolder + '//' + str(e[-4:len(e)]) + '.tif')
```

### What does this look like? Here's an example of the Des Moines River, which basically bisects the state.
Green values are positive and red values are negative. 

![](https://github.com/MollicMeyer/Surface_texture/blob/master/DesMoineEastWest.jpg)
