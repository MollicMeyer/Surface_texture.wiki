# Broad Themes
We wanted to address **three** factors that would influence particle size fraction variability through space. 
1. **Parent Material**
2. **Distance from Loess sources**
3. **Terrain Morphometry**

### Note:
Predictions for target variables (regression equations) from the Cubist Tree-based regression algorithm in conjunction with point data covariates are to be extrapolated beyond the training dataset through space. Therefore raster calculator is used on the stack of predictive covariates. Because we have a mixed bag of vector and raster data at varying resolutions, all vector data was converted to 3-m GeoTIFFs. The remaining covariates at differing resolutions (>3-m), were unaltered, as the cell value at coarser scales simply overlaps finer-resolution predictors when performing the regression regression prediction of target variables.

## Parent Material
The main method for handling this was to use the [Physiographic Sub Regions map](https://github.com/MollicMeyer/Surface_texture/blob/master/IA-PM800.png) as a categorical predictor. Cubist is able to make regression rules by parsing the dataset based on category, an excellent tool when implementing expert knowledge into predictions. Because the map is based on landscape scale physiography and parent material, we're killing two bird with one stone by relating the parent material to terrain morphometry (3). The original shapefile was converted to a 3-m raster via ArcGIS for desktop 10.7 (Arc) with _polygon to raster_ tool. 

