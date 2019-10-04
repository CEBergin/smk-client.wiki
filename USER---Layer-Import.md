The Layer Import  ![Layer Import Button](https://raw.githubusercontent.com/CEBergin/smk-client/master/images/smk-wiki-images/ForestHealthSMKImages/materialDesignIcons/landscape-24px.svg?sanitize=true)  button is located on the menu bar in the upper left corner of the screen. If there is not a Layer Import icon but instead a   ![](https://raw.githubusercontent.com/CEBergin/smk-client/master/images/smk-wiki-images/ForestHealthSMKImages/materialDesignIcons/dehaze-24px.svg?sanitize=true)  icon instead, then please click it instead as that will open a dropdown menu. The dropdown menu will then contain a Layer Import icon. Clicking on the Layer Import icon will open the Layer menu.

The Layer Import menu will start on a default Layer Service option. This can be changed by clicking the dropdown menu located under “Select Layer Service” and then clicking on one of the other options. The current options are “arcGIS”, “WMS”, and “GeoJSON”. These options have different functionality and will be described separately.

![](https://raw.githubusercontent.com/CEBergin/smk-client/master/images/smk-wiki-images/ForestHealthSMKImages/DefaultLayerImport.PNG)
 

 
## arcGIS
For arcGIS once you’re ready to browse the available layers hit the button labelled “Fetch arcGIS Layers”. This will require internet access as the layer access is fetched. “Loading…” will be displayed while the layers are loading in.
Once the loading is finished you will be looking at a layer of categories, each with a small arrow pointing towards them, a checkbox, and their category description. 
If you click on the arrow, or on the category description this will expand the section, showing sub-categories. If you click on a subcategory name or arrow the layers themselves will be displayed.

To add a layer, click a checkbox next to the layer’s name. If you wish to add a category of layers, click on that categories name. This will toggle on or off all layers below that category.

While it is possible to add a large number of layers at once, generally this is not advised due to the time it will take, and the possibility that the map will start to run slower with more layers added.  Add the Layer(s) you need.

Once you have all the layers you wish to import checked, press the import layer button at the top of the layer list. Once pressed the button will start to add the layers to the map, and then the screen will flash once completed. Please do not attempt to use the map while importing layers as possible unexpected behavior may occur. 

![](https://raw.githubusercontent.com/CEBergin/smk-client/master/images/smk-wiki-images/ForestHealthSMKImages/arcGISLayersSelected.PNG)



## WMS

Once you have selected WMS from the dropdown menu, an input area will be displayed showing the WMS input area to put in a WMS link. The default link creates a list of all WMS links available from [https://openmaps.gov.bc.ca/geo/pub/ows](https://openmaps.gov.bc.ca/geo/pub/ows) however your own WMS link may be provided instead.

![](https://raw.githubusercontent.com/CEBergin/smk-client/master/images/smk-wiki-images/ForestHealthSMKImages/LayerImportDefault.PNG)
 

Once you’ve written your link in the WMS input area, hit the button below it labelled Fetch WMS Layers. 
A loading message will briefly appear while the layer list is being populated. Once finished the layer list will appear with a series of arrows, checkboxes, and category names. Any arrow or category name can be selected to expand the category. Inside are the various data styles for that category.

A style or category can be added to the list of layers to import by clicking on the checkbox next to the layer or category name. Once you have selected all the layers you wish to import, click the Import Layer button.
	
For WMS layers, due to the possible large files sizes, it is suggested to only add one layer at a time, unless you are aware of the sizes of the layer, as multiple large files can quickly cause the system to run out of memory.

Once you have clicked the Import Layer button the files will begin to transfer. Once finished the map will flash and you will be able to find the layers in your layer list. Please do not attempt to use the map while layers are transferring as possible unexpected behavior may occur.
 
![](https://raw.githubusercontent.com/CEBergin/smk-client/master/images/smk-wiki-images/ForestHealthSMKImages/WMSLayersSelected.PNG)

 
## GeoJSON

Once you have selected GeoJSON from the dropdown menu the GeoJSON import menu appears. There is an arrow and text labelled “GeoJSON Styling Options” that when clicked expands the styling options menu.

To import a GeoJSON file without styling, click the browse button, selected a GeoJSON file on your computer and hit open. This will add the contents of the GeoJSON file to your map.

![](https://raw.githubusercontent.com/CEBergin/smk-client/master/images/smk-wiki-images/ForestHealthSMKImages/GeoJSONMinusStyling.PNG)

If you wish to style the GeoJSON you are importing, before hitting the browse button, click the “GeoJSON Styling Options” and then there are various options; the effects of which are described below.

 ![](https://github.com/CEBergin/smk-client/blob/master/images/smk-wiki-images/ForestHealthSMKImages/GeoJSONWithStyling.PNG)

### GeoJSON Style Options:

Stroke Color:  Stroke color determines the outer edge of GeoJSON polygons, as well as the color of lines and points.  To select the color, click on the box with the blue center which is a color picker. Once clicked the color picker will open, allowing you to select from basic colors, set your own, or pick from gradients. Once you have selected the color you wish to use hit the OK button.

 

Line Stroke Display: Displays whether or not the outer line stroke is displayed for polygons and circles as demonstrated in these two images with otherwise identical styling options:

With Line Stroke On:	

![](https://github.com/CEBergin/smk-client/blob/master/images/smk-wiki-images/ForestHealthSMKImages/GeoJSONWithLineStroke.PNG)


With Line Stroke Off:
 	
![](https://github.com/CEBergin/smk-client/blob/master/images/smk-wiki-images/ForestHealthSMKImages/GeoJSONWithoutLineStroke.PNG)



Stroke Width: The relative width of the outer Stroke line. 

The image below displays the difference between Stroke Width sizes 3, 10, 30, 100. Stroke Width sizes range between 1 and 100.

![](https://raw.githubusercontent.com/CEBergin/smk-client/master/images/smk-wiki-images/ForestHealthSMKImages/StrokeWidthExample.PNG)


 
Stroke Opacity:  The value representing how opaque the layer is. Ranges from 0 where the Stroke line is not visible and 100 where the stroke line complete blocks the image behind it. The lines in the image below are otherwise identical except for their stroke opacity of 0.01, 0.25,  0.65 (our default and suggested value), and 1.

![](https://raw.githubusercontent.com/CEBergin/smk-client/master/images/smk-wiki-images/ForestHealthSMKImages/strokeOpacityExample.PNG)
 

Fill enabled: This represents if fill should be present on polygons. Both Polygons in the below image have the same fill color, but the bottom Polygon’s Fill is disabled, which is the only difference between them.
 
![](https://raw.githubusercontent.com/CEBergin/smk-client/master/images/smk-wiki-images/ForestHealthSMKImages/FillEnabledVDisabled.PNG)


Fill Opacity Selection: The value representing how opaque the layer is from 0 to 100. In the image below the top Polygon has an opacity of 0.2, the default and our recommended value. The bottom polygon has a value of 0.7 making it difficult to see through.


![](https://raw.githubusercontent.com/CEBergin/smk-client/master/images/smk-wiki-images/ForestHealthSMKImages/FillOpacity.PNG)
 

Fill Color: Fill color represents the color the Fill Value inside Polygons and Circles is.

![](https://raw.githubusercontent.com/CEBergin/smk-client/master/images/smk-wiki-images/ForestHealthSMKImages/FillColor.PNG)

 
Line Cap, Line Join, Dash Array, Dash Offset,  are all minor options which only slightly effect how the GeoJSON is presented. Photos are not included as the details are still difficult to discern. These effects can be generally ignored, but they are available if needed.

Line Cap: Changes the shape at the end of lines, or corners for Polygons.
LineJoin: Changes the shape where lines meet.
Dash Array: Sets the outer lines to be dashed or not. If they’re dashed there are some minor differences in dash spacing.
Dash Offset: Changes when the dashes start, slightly altering the appearance of the dashes.

The option to determine how a shape “is a presentation attribute defining the algorithm to use to determine the inside part of a shape.” Can lead to shapes having an inner hollow space or not. Generally safe to leave alone.
