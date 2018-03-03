**PROJECT TITLE:** Elevaion Processing

**SUMMARY:**
1. Script creates a folder structure of four folders where the outputs will be stored. A raw elevation dataset will be selected from designated folder, a projection will be defined if "Unknown" or doesn't have the same projection of the AO polygon. The newly projected raster will be clipped to the polygon and be saved in the Raster folder. The newly clipped raster will go through the hillshade geoprocess and saved in the Hillshades folder. The newly clipped raster will go through the slope geoprocess and saved in the Slopes folder. Create a toolbox to be used in Esri ArcMap. 
2. The task will be efficient, because it allows the user to process raw elevation, give it a projection, and create a hillshade and slope in one step unlike using several Esri tool. It will be accurate because it limits human error by cutting down on the steps. 
3. Data: Esri Grid formatted elevation file (downloaded from USGS), AO polygon
