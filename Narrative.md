**PROJECT TITLE:**
   Elevation Processing

**DESCRIPTION:**
1. Problem Statement: The script/tool will use define projection, project raster, spatial analyst's extract by mask, hillshade, slope geoprocessing tools to accomplish task. 
2. Product objective and specifications:
3. Input and output datasets: **Input:** Elevation file and a polygon shapefile.  **Output:** A raster projected to NAD 983 UTM Zone 12N, a raster subsetted by the polygon shapefile, a hillshade, and a slope. 
4. Deliverables: Script name: Elevation Processing.py / Data: Raster file: foxlake (Esri Grid format) and AO.shp. 


**PROFESSIONAL OBJECTIVES:**
1. This script/tool can replace several steps of applying geoprocessing tools to a raster with only one step. This will reduce error in output datsets. 

**CONSTRAINTS AND FUTURE ENHANCEMENT:**
1. **Issues:**
* Finding data in directories and copying it directory where my folder structure will be created. 
* In the define_pjr function had difficulty joining the "_pjr.tif" to the end of the file.
* In the extract function my outraster was erroring out. 
* In the hill_shade function the output was opening up as unique values and not stretched. Also the hill_shade had streaks throughout the raster after it was stretched. 
* In the slope function the output was opening up with streaks. 
2. **Solutions:**
* Used stackflow website found that os.walk and shutli fixed the problem. 
* Used stackflow website and Python: Scripting for ArcGIS textbook and found the os.path.join corrected the issue. 
* I was using the wrong geoprocessing tool. I ran the ExtractbyMask tool and worked correctly. 
* From my research I have found that there isn't an arcpy function to stretch the hillshade so the user will have to stretch it inside ArcMap. To correct the streaks I applied a Bilinear resampling during the project raster function. 
* The bilinear resampling applied during the project raster function corrected the issue. 
3. **Enhancements:**
* To download data from a website, using an interoperability connection, or an ARCGIS REST API. 

**ASSUMPTIONS**
1. That there would of been more errors than I had. 
2. That the script would of been a little easier to write, since I was using
several arcpy functions.  

