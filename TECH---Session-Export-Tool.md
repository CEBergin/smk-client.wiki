# Session Export 

[Individual Session Export Functions In Depth](#session-export-functions)

Session Export creates a map-config.json file based on your map's current settings.

## Brief Overview

Alright, Session Export. This is a big one. If you were to look at the tool-sessionexport.js you might be forgiven for thinking this is a simple process. Hey it’s only like eighty-something lines.  The problem being that much of the session export functionality is required by other tools to create a map-config file that they can immediately use.

Hence most of the Session Export functionality is actually within util.js from around line 760 with the big 

“/////////SMK EXPORT FUNCTIONALITY/////////////” 

title letting you know where all the useful functions start all the way down to around line 2000 where you get the notice below:

“///////// END OF SMK SESSION EXPORT FUNCTIONALITY ////////”

So that’s a lot of information and functions that are reasonably complex. So the plan here is to describe in a high level way how Session Export works by walking you through the various function calls (and it may not be a bad idea here to follow along with a debugger putting break points in various functions so you see how it works.) and giving you an idea of how the information is collected from SMK and packaged into a map-config file.


## Adding the Session Export Tool to your Map-Config.json file
```
    {
      "type": "sessionexport",
      "enabled": true,
      "order": 9,
      "position": "list-menu",
      "icon": "backup",
      "title": "Session Export"
    },
```
To add the Session Export Tool to your Map-Config.json file, navigate to the tools section. (Probably control-f for '"tools": [' minus single quotes. Once you find it, insert it between any two tools.

For example if you see the tools like this:
```

    {
      "type": "coordinate",
      "enabled": true,
      "order": 3
    },
    {
      "type": "directions",
      "enabled": true,
      "order": 4,
      "position": "toolbar",
      "icon": "directions_car",
      "title": "Directions"
    },


```

Just add it in the middle like:
```
     {
      "type": "coordinate",
      "enabled": true,
      "order": 3
    },
    {
      "type": "sessionexport",
      "enabled": true,
      "order": 9,
      "position": "list-menu",
      "icon": "backup",
      "title": "Session Export"
    },
    {
      "type": "directions",
      "enabled": true,
      "order": 4,
      "position": "toolbar",
      "icon": "directions_car",
      "title": "Directions"
    },


```
Then on load the tool will be part of your map.

Once I’ve discussed the data flow, then I’ll go into detail describing how each individual function operates in case you’re attempting to change something later.

## Data Flow

Creating a map-config file
Session Export starts in tool-sessionexport.js when a user clicks on the session-export button in the toolbar. That button being clicked calls the function “createJsonLink()” passing in the current SMK.MAP[1] object which contains all the needed information for a map-export.

CreateJsonLink then calls SMK.UTIL.copyIntoJSONObject on the SMK-MAP[1] object we passed in. It’s going to give us back a completed map-config.json that we’re going to turn into a blob,  which we create an element which holds the blob as a download link and you get your map-config.json file.

While I will cover that function in detail later, for now the import part is HOW did we generate the map-config file in copyIntoJSONObject.

### Creating a jsonObjectHolder

For our first stop in copyIntoJSONObject is creating the empty jsonObjectHolder that represents the structure of the map-config file we want to create. We get this from createSMKJSONObject which essentially makes an empty json structure and returns it.

Next we want to grab all our data from that initial SMK.MAP[1] object we passed in so we head over to copyFromSMK. This essentially transfers over all the values from the current smk object into our created jsonObjectHolder and returns it. If createSMKJSONObject was creating the structure, this is filling that structure with current data.

### Changing Layer Visibility

While we have copied over the data from the base smk object this doesn’t handle getting information on which layers were currently visible or not. So we need to loop through our tools to find the layer tool, and then call two recursive functions. The first , “recursiveToggleDisplayOff”, which turns all the layers off, and the second “recuresiveSetDisplayVisibility”  which finds the current status of the various layers to set them appropriately.
Next we find the current co-ordinates and zoom-level so we can set them for the map-config file. 

The only thing left before handing back the completed jsonObjectHolder ready to be turned into a file for download is to call the function handleLeafletDrawingsAndGeoJSONLayers.

### Handling Drawings

Of course the last thing to do in this case is also the largest and most complicated. Unlike everything else we’ve done so far SMK had no previous knowledge of GeoJSON or Leaflet Drawings so we’ll be explicitly gathering this information directly from leaflet and transforming it back into GeoJSON.

Okay so handleLeafletDrawingsAndGeoJSONLayers opens and immediately passes off most of the work to fillDrawingsWithGeoJSON which is going to return your jsonObjectHolder with GeoJSON formatted drawings.

So let’s head into fillDrawingsWithGeoJSON. fillDrawingsWithGeoJSON has an initial main loop through smk.$viewer.map.layers because it needs to identify what layers are GeoJSON or Leaftlet drawing layers as opposed to the other type of layers found in the map.

### Handling Leaflet Drawings

If it finds a leaflet drawing it will go into getLeafletDrawing where it will handle the various leaflet shapes and return different types of leaflet drawing objects based on what it found. Once it has that it still needs to be converted into GeoJSON which is handled by “convertleafletDrawingToGeoJSON” which uses the GeoJOSNCreator class to create the shell of the GeoJSON, and then uses different conversion functions for each type of object to convert the latitude and longitudes. Otherwise it’s mostly copying over data into that GeoJSONCreator instance.

Now all that has to happen for each Leaflet drawing on the map, and the specifics will be slightly different depending on the shape, but once each shape has been processed all leaflet drawings are in the jsonObjectHolder(which will eventually be our map-config.json file).

So great that’s Leaflet Drawings handled. Next the bigger process, processing GeoJSON.

### Handling Imported GeoJSON 

The rest of the considerable process of fillDrawingsWithGeoJSON involves dealing with with GeoJSON. The reason this part of the process is complicated is because GeoJSON can be nested. Most pieces of GeoJSON are a Feature, but a Feature can belong (and most do) to a Feature Collection with surrounds it. Feature Collections also contain Geometry Collections which are made up of separate pieces of Geometry. And these can all be nested within each other. 

If you’re unfamiliar with the structure of GeoJSON you might want to take a second to look at https://geojson.org/ to see some examples of it.

It’s important to remember we’re trying to re-create GeoJSON here. GeoJSON was added to leaflet through an import and we need to re-create that GeoJSON precisely but leaflet doesn’t store any of this information as GeoJSON. Now part of the GeoJSON import into leaflet allows for some fields to be attached which helps us identify which GeoCollections or Feature Collections or MultiPolygons/Points/Lines these individual pieces came from.
Worth noting that how points were handled shifted partways through development which is why points and multipoints are handled differently compared to all the other GeoJSON objects.

### Geometry Collection Handling

So the first thing the system does is attempt to rebuild Geometry Collections by finding all pieces inside the system that have a Geometry Collection tag attached to their drawing. So we assemble every layer (except points and multipoints) that were originally part of a Geometry Collection.

An important function here is the “createJSONGeometryCollectionObject” which takes an individual layer and determines which Geometry Collection an individual layer comes from an builds an array with that GeoCollections Array to store all of those layers (these layers are still not GeoJSON)

Once this loop is finished we have an array (arrayOfGeometryCollections) that contains all the various layers that were part of a GeometryCollection together (but not as GeoJSON yet!).

While this loop is going on, anything that isn’t in a Geometry Collection (but not Points and MultiPoints as previously discussed, they’re special!) is being processed into GeoJSON via one of the most important functions in this whole process:  “retrieveExistingGeoJSONFromLeaflet” which can and does convert a leaflet map layer into a GeoJSON object.

### Converting leaflet layers into GeoJSON

Converting Layers from GeoJSON is a function with two main sets of switches, depending on if the json is originally from a GeoCollection or not.
In this case all our GeoCollection data is still being collected into an array so we’re only dealing with GeoJSON of the Non-GeoCollection and Non-Point/Multi Point.

So in the second half of the function we have our switch for the various types of GeoJSON. Each of them when passed to their value use the GeoJSONCreator class to assemble GeoJSON from the layer that was passed to it. In addition each of their latitude and longitudes will have to be handled differently depending on the type of GeoJSON they were, with functions for every type of GeoJSON geography.
Once this function finished it returns a rebuiltGeoJSON object containing all the relevant data as GeoJSON.

Now that we’ve returned from converting the Non-GeoCollection and Non-Point/Multi Point layers into GeoJSON we still have two pieces left to deal with. The GeoCollections are all still being collected into an array at this point so we need to deal with the Point/MultiPoints.

### Points and MultiPoints

Points are easy. If we have an independent point we can just ship it off to retrieveExistingGeoJSONFromLeaflet and get a nice GeoJOSN point object back that we stuff into drawings.

MultiPoints are more complicated than Points. Generally Multipoints need to be handled in a similar way to Geometry Collections in that way to need to create an array of MultiPoints, which is in turn filled up of arrays that only contain points from the same MultiPoint Collection. Once the loop has finished we’ll have all our layers that are from the same multipoint in an array together ready for processing.

### Outside of the main layer processing loop

Now we’re outside of the mega loop that was handling all layers, distributing them amongst GeoCollections, MultiPoints, as well as turning simpler stuff directly into GeoJSON.

Now currently our MultiPoints and GeoCollections are not GeoJSON, they’re just in arrays with other layers that have similar MultiPoint or Geocollection IDS.

### Reassemble Multi Point

To transform our array of separate points from the same original Multipoint we pass our arrayOfMultiPoints into reassembleMultiPoints which will transform an element of that array back into a GeoJSON MultiPoint and then push it into our drawings. The transformation from layer to GeoJSON still does happen through retrieveExistingGeoJSONFromLeaflet, the data just had to be prepared correctly first.

### Reassemble Geometry Collection

Now all our MultiPoint Collections are correctly reassembled into MultiPoint GeoJSON we need to do the same for the layers in the arrayOfGeometryCollections. In a loop each element of the arrayOfGeometryCollections is passed to “reassambleGeoJSONGeometryCollection” which will do some of the heavy lifting of recombing the Geometry Collection.

Inside ressembleGeoJSONGeometryCollection we’re only dealing with one set of layers from the same Geometry Collection at a time. We generate an outer shell of the Geometry Collection, and then use retrieveExistingGeoJSONFromLeaflet to transform all the layers that will make up the Geometry Collection back into GeoJSON. Once the layer is safely GeoJSON again we can pull all the relevant information from it and add it to the GeoCollection.

Once that finishes for each set of layers from each Geometry Collection or Geometry Collections are safely assembled.

### Combining MultiPoints/Points and GeoCollections

Next we need to account for the fact that some of these Multipoints/Points actually came from one of our existing Geometry Collections. To handle that we run “combineGeometryCollectionsAndPointsAndMultiPoints” which recombines the two by checking if the points or multi points had a geometry collection ID and then seeing if a Geometry Collection exists with that ID then recombining them.

Now that only worked if the MultiPoints/Points came from a Geometry Collection that was already created, because it had other geometries inside it. It does not account for the situation where the Geometry Collection was made entirely of MultiPoints/Points. To handle that the next function that is called is “handlePointAndMultiPointOnlyGeoCollections”

This function is complex as it has to look through the existing GeoCollections to see if a Point/Multi point is from that GeoCollection, if it is it has to see if it’s already inside it, if it’s not it needs to be added to it.

The tricky part is that sometimes you’ve checked all the GeoCollectionsID compared to your Point/MultiPoint GeoCollectionID and not found a match meaning you need to create a GeoCollection with that value, which later Points/MultiPoints need to check because they made be from that GeoCollection as well.

The end result is that all Points/MultiPoints are inside GeoCollections, sometimes ones that were just generated for them.

### Dealing with duplicates

Because values were copied from drawings into their GeoJSON we now have duplicates. That’s why the last two steps used a duplicate of our drawings array so as not to fill it with duplicates unnecessarily. So the last thing we do is filter out the duplicates to ensure no copies get transferred to the main array.

Now that’s the end of fillDrawingsWithGeoJSON which means we return back to handleLeafletDrawingsAndGeoJSONLayers but now we have all our layers as their correct GeoJSON. Well mostly. Still one type of GeoJSON left to handle but we needed everything else handled first.

### GeoJSONFeature Collections

Next all our individual elements be they Geometry Collections or other loose features need to get wrapped up in the GeoJSON Feature Collections they may have originally come from. For that we loop through all our drawings adding them to a feature collection if they have one via “buildingAFeatureCollection.”

Now that everything has been copied into an arrayOfFeatureCollections we delete the originals still outside a feature collection all the handling of GeoJSON is complete and we return the jsonObjectHolder once again.

That returns us to the end of “CopyIntoJSONObject” which brings us out SMK.UTIL entirely and back to tool-sessionexport.js inside the createJsonLink which creates an element to be clicked to download the map-config.json file we just created.

And that’s it, that’s the data flow process to create a map-config.json file. Next I’ll go into detail about all of the functions I talked about here during the data transfer process. 

## Session Export Functions

I'll start with the one function in sessionexport.js but then we're going to be moving to around line 760 in util.js, right after the whole /////////SMK EXPORT FUNCTIONALITY////////// line.

I'm going to go in the order the functions appear NOT the order they're called in, refer to the data flow section for that.


### createJsonLink
    function createJsonLink ( smk ) {
        let blob = new Blob([JSON.stringify(SMK.UTIL.copyIntoJSONObject( smk ), null, 2)], {type :    'application/json'});
        
        let a = document.createElement('a');
        a.href = window.URL.createObjectURL(blob);
        a.download = 'map-config.json';
        a.innerHTML = 'download JSON';
        jsonDownloadValue = a;
        a.dispatchEvent(new MouseEvent(`click`, {bubbles: true, cancelable: true, view: window}));
    }

createJsonLink ( smk ) takes in an SMK Object, calls SMK.UTIL.copyIntoJSONObject( smk ) while passing smk and turns the result of that(JSON) into a blob. From there it creates an element, creates a url for the blob and adds it to an href. The file name is created via the a.download value. Then the element is clicked via a dispatchEvent downloading the file.


### GeoJSONCreator class


```

    // returns a nice geoJSON object with or without styles
    GeoJSONcreator: class  {

        //feature collection time is the time that the feature collection was created, used to group parts of feature collections that are seperated back together
        // multiPointID is used to put back together multi points that get seperated
        // geometryCollectionIDAndMultiPoint is used to put points and multi points back into their respective geocollections
        // geometryCollection hour is used in tandem with geometryCollectionIDAndMultiPoint to reassmble multi points and points with their geo collections
        
        constructor(mainType,  geometryType, coordinates, propertyName, propertyContent, propertyStyle, radius, featureCollectionTime, multiPointID, geometryCollectionIDPointAndMultiPoint, geometryCollectionHour ){
            this.mainType = mainType;
            this.geometryType = geometryType;
            this.coordinates = coordinates;
            this.name = propertyName;
            this.content = propertyContent;
            this.style = propertyStyle;
            this.radius = radius;
            this.featureCollectionTime = featureCollectionTime;
            this.multiPointID = multiPointID;
            this.geometryCollectionIDPointAndMultiPoint = geometryCollectionIDPointAndMultiPoint;
            this.geometryCollectionHour = geometryCollectionHour;
        }


        getGeoJSONObjectWithStyle(){
            let geoJSON = '{"type": "","geometry": {"type": "","coordinates": ""}, "properties": { "name" : "", "content": "", "style" : "", "radius" : "", "featureCollectionTime": null, "multiPointID": null, "geometryCollectionIDPointAndMultiPoint": null, "geometryCollectionHour": null } }';
            geoJSON = JSON.parse(geoJSON);

            geoJSON.type = this.mainType;
            geoJSON.geometry.type = this.geometryType;
            geoJSON.geometry.coordinates = this.coordinates;
            geoJSON.properties.name = this.name;
            geoJSON.properties.content = this.content;
            geoJSON.properties.style = this.style;
            geoJSON.properties.radius = this.radius;
            geoJSON.properties.featureCollectionTime = this.featureCollectionTime;
            geoJSON.properties.multiPointID = this.multiPointID;
            geoJSON.properties.geometryCollectionIDPointAndMultiPoint = this.geometryCollectionIDPointAndMultiPoint;
            geoJSON.properties.geometryCollectionHour = this.geometryCollectionHour;
            
            return geoJSON;
        }

    },


```
The constructor creates all the needed types for our GeoJSON objects to be created with the relevant information to handle them layer.
mainType: What type of GeoJSON the layer was originally. EG Feature, GeoCollection, Feature Collection
geometryType: What type the geometry was Point/MultiPoint, LineString/MultiLineString, Polygon/MultiPolygon, and GeometryCollection.
Coordinates: The Coordinates of a GeoJSON Geometry as Longitude, Latitude.
Name: The type of geometry, but either GeoJSON or from Leaflet. If from Leaflet we'll be using leaflet names like Circle or Marker here instead of GeoJSON types.
Content: Refers to any text information attached to the GeoJSON, usually from tool-label.
Style: A style object structured like:

```
                  "style": {
                    "color": "#0066ff",
                    "weight": 3,
                    "opacity": 0.65,
                    "stroke": true,
                    "strokeWidth": 3,
                    "fill": true,
                    "lineCap": "round",
                    "lineJoin": "bevel",
                    "dashArray": null,
                    "dashOffset": null,
                    "fillColor": "#0066ff",
                    "fillOpacity": 0.2,
                    "fillRule": "evenodd"
                  },

```
These style objects are attached to all GeoJSON layers as they were created when the GeoJSON as imported into the system. Having a style in properties is part of the evidence of being originally a GeoJSON import rather than a leaflet drawing.
Radius: It's the radius, only used for Leaflet circles.
FeatureCollectionTime: The time when a given Feature Collection was created, used to differentiate between two Feature Collections as only one can be added at a time.
MultiPointID: Used to tell which MultiPoint a given point came from, as once they're added to leaflet they're no longer associated as a multi point just multiple points.
GeometryCollectionIDPointAndMultiPoint: Points and Multipoints are handled differently compared to most other types of GeoJSON and therefore need their own Geometry Collection ID.
GeometryCollectionHour: Used to tell apart GeometryCollections added at different times.

getGeoJSONObjectWithStyle:  Just creates a geoJSON string, parses it, then assigns all the values that were passed in on class instantiation.


### rebuildMapWithSessionExportJSONObject

```
//fetches the current state from copyIntoJSONObject, then rebuilds the map with that information
    // essentially rebuilds the map exactly as it is, but integrates added layers into the smk tools by re-initing
    rebuildMapWithSessionExportJSONObject: function ( smk ){
        let mapConfigJSON = this.copyIntoJSONObject(smk);
        
        mapConfigJSON = JSON.parse(JSON.stringify(mapConfigJSON));
        
        this.rebuildSMKMAP(mapConfigJSON);
        

    },


```
 Simple function, creates a map-config.json file from copyIntoJSONObject, JSON.stringify then JSON.parse to make sure we've done a deep copy, then call the rebuildSMKMAP function with the mapConfig.JSON




### createSMKJSONObject

```

   // creates a JSON object using the same structure as the eventual format as a map-config file
    createSMKJSONObject : function() {
        let smkJSONHolder = {
                "lmfId": null,
                "lmfRevision" : null,
                "version" : null,
                "name": null,
                "project": null,
                "createdBy" : null,
                "createdDate" : null,
                "modifiedBy" : null, 
                "modifiedDate" : null,
                "published": null,
                "surround": {
                    "type": null,
                    "title": null,
                    "imageSrc": null
                },
                "viewer": {
                    "type": null,
                    "location": {
                        "extent": [],
                        "center": [],
                        "zoom": null
                    },
                "baseMap" : null,
                "activeTool" : null,
                "clusterOption": {
                    "showCoverageOnHover": null
                },
                "device": null,
                "themes": [],
                "deviceAutoBreakpoint": null,
                "panelWidth": null
            },
            "layers": [ 
                {}

            ],
            "tools": [
                {}
            ],
            "_id": null,
            "_rev": null,
            "drawings": [
            ]
            }
            return smkJSONHolder
    },

```

This just recreates the structure of the map-config.json file to be filled later. Returns it. Nothing tricky here. Sorry.

### checkForContent

```

    //check if the passed object has tooltip, if it does it has content to be returned
    checkForContent: function( obj) {
        let content = null
        if ( obj._tooltip ) {
            content = obj._tooltip._content;
        }
        return content;
    },


```

Another easy one, just seeing if our object has a tooltip, if it does get the content of the tooltip and return it. Don't worry, there are some weird ones in here eventually.


### copyFromsmk

```

   // copy over the current values from smk into our json object holder
    copyFromsmk: function( jsonObjectHolder, smk) {

        

        if ( jsonObjectHolder.hasOwnProperty("lmfId")  && smk.hasOwnProperty('lmfId')){
            //////console.log ("both have a lmfid property")
            jsonObjectHolder.lmfId = smk.lmfId;
        }
        if ( jsonObjectHolder.hasOwnProperty("lmfRevision")  && smk.hasOwnProperty('lmfRevision')){
            //////console.log ("both have a lmfRevision property")
            jsonObjectHolder.lmfRevision = smk.lmfRevision;
        }
        if ( jsonObjectHolder.hasOwnProperty("version")  && smk.hasOwnProperty('version')){
            //////console.log ("both have a version property")
            jsonObjectHolder.version = smk.version;
        }
        if ( jsonObjectHolder.hasOwnProperty("name")  && smk.hasOwnProperty('name')){
            //////console.log ("both have a name property")
            jsonObjectHolder.name = smk.name;
        }
        if ( jsonObjectHolder.hasOwnProperty("project")  && smk.hasOwnProperty('project')){
            //////console.log ("both have a project property")
            jsonObjectHolder.project = smk.project;
        }
        if ( jsonObjectHolder.hasOwnProperty("createdBy")  && smk.hasOwnProperty('createdBy')){
            //////console.log ("both have a createdBy property")
            jsonObjectHolder.createdBy = smk.createdBy;
        }
        if ( jsonObjectHolder.hasOwnProperty("createdDate")  && smk.hasOwnProperty('createdDate')){
            //////console.log ("both have a createdDate property")
            jsonObjectHolder.createdDate = smk.createdDate;
        }
        if ( jsonObjectHolder.hasOwnProperty("modifiedBy")  && smk.hasOwnProperty('modifiedBy')){
            //////console.log ("both have a modifiedBy property")
            jsonObjectHolder.modifiedBy = smk.modifiedBy;
        }
        if ( jsonObjectHolder.hasOwnProperty("modifiedDate")  && smk.hasOwnProperty('modifiedDate')){
            //////console.log ("both have a modifiedDate property")
            jsonObjectHolder.modifiedDate = smk.modifiedDate;
        }
        if ( jsonObjectHolder.hasOwnProperty("published")  && smk.hasOwnProperty('published')){
            //////console.log ("both have a published property")
            jsonObjectHolder.published = smk.published;
        }
        if ( jsonObjectHolder.hasOwnProperty("surround")  && smk.hasOwnProperty('surround')){
            //////console.log ("both have a surround property")
            jsonObjectHolder.surround = smk.surround;
        }
        if ( jsonObjectHolder.hasOwnProperty("viewer")  && smk.hasOwnProperty('viewer')){
            jsonObjectHolder.viewer = JSON.parse(JSON.stringify(smk.viewer));  //
            
            // handle basemap
            let baseMap;
            if ( smk.$viewer.currentBasemap[0]._url.includes("World_Topo_Map")) {
                baseMap = "Topographic"; 
            }
            if ( smk.$viewer.currentBasemap[0]._url.includes("World_Street_Map")) {
                baseMap = "Streets";
            }
            if ( smk.$viewer.currentBasemap[0]._url.includes("World_Imagery")) {
                baseMap = "Imagery";
                
            }
            if ( smk.$viewer.currentBasemap[0]._url.includes("World_Ocean_Base")) {
                baseMap = "Oceans";
                
            }
            if ( smk.$viewer.currentBasemap[0]._url.includes("NatGeo_World_Map")) {
                baseMap = "NationalGeographic";
                
            }
            if ( smk.$viewer.currentBasemap[0]._url.includes("World_Dark_Gray_Base")) {
                baseMap = "DarkGray";
                
            }
            if ( smk.$viewer.currentBasemap[0]._url.includes("World_Light_Gray_Base")) {
                baseMap = "Gray";
                
            }
            jsonObjectHolder.viewer.baseMap = baseMap;
        }
        if ( jsonObjectHolder.hasOwnProperty("layers")  && smk.hasOwnProperty('layers')){
            //////console.log ("both have a layers property")
            jsonObjectHolder.layers = JSON.parse(JSON.stringify(smk.layers)); //
        }
        if ( jsonObjectHolder.hasOwnProperty("tools")  && smk.hasOwnProperty("tools")){
            //////console.log ("both have a tools property")
            jsonObjectHolder.tools = JSON.parse(JSON.stringify(smk.tools)); //
        }
        if ( jsonObjectHolder.hasOwnProperty("_id")  && smk.hasOwnProperty('_id')){
            //////console.log ("both have a _id property")
            jsonObjectHolder._id = smk._id;
        }
        if ( jsonObjectHolder.hasOwnProperty("_rev")  && smk.hasOwnProperty('_rev')){
            //////console.log ("both have a _rev property")
            jsonObjectHolder._rev = smk._rev;
        }
        return jsonObjectHolder
    },

```

Most of this is straightforward property filling, if we have a property in SMK and our jsonObjectHolder we fill our jsonObjectHolder with that value. The main exception is where we go to copy over the smk.viewer we want a deep copy rather than a shallow copy so we use the old JSON.parse/JSON.stringify combo. We also do that for layers, and tools. Basically anything with some content that may be modified later. Especially when we rebuild the map.

### recursiveToggleDisplayOff


```

    //jsonObjectHolder.tools[tool].display
    //turns off every display element so it can be compared to their current state and turned on again if necessary
    recursiveToggleDisplayOff: function (  displayArray ){

        for ( let displayItem in displayArray){
            displayArray[displayItem].isVisible = false;
            if (typeof displayArray[displayItem].isExpanded != "undefined" && displayArray[displayItem].items > 0){
                displayArray[displayItem].items = this.recursiveToggleDisplayOff(displayArray[displayItem].items)
            }
        return displayArray;
        }
    },

```
This iterates through all the layers in the display array checking their visibility to turn them all off.

displayArray: is all the layers in the layer tool display array. (In map-config if you look at the tools section, the layers tool in particular has a display value, that display value is an array with all the layers in it.)

isExpanded: used to check if the layer has subitems, if isExpanded is not undefined then it has sublayers

Returns the display array.


### recursiveSetDisplayVisibility

```

    // matches every item in the toolArray with items in the itemVisibilityArray, and assigns the visibility status of itemVisibility array to toolArray
    recursiveSetDisplayVisibility: function (toolArray, itemVisibilityArray){
        for (let  tool in toolArray){
            for (let item in itemVisibilityArray){
                if (toolArray[tool].id == itemVisibilityArray[item].id){
                    toolArray[tool].isVisible = itemVisibilityArray[item].isActuallyVisible;

                    if ( typeof toolArray[tool].isExpanded != "undefined" && typeof itemVisibilityArray[item].isExpanded != "undefined"){
                        toolArray[tool].isExpanded = itemVisibilityArray[item].isExpanded;
                    }
                    if (typeof toolArray[tool].items  != "undefined" && toolArray[tool].items.length > 0 && typeof itemVisibilityArray[item].items !="undefined" && itemVisibilityArray[item].items.length > 1){
                        toolArray[tool].items = this.recursiveSetDisplayVisibility(toolArray[tool].items, itemVisibilityArray[item].items );
                    }
                }
            }
        }
        return toolArray;
    },

```
A similar function to the one above, albeit more complicated because it checks the status of the tool to see if it's supposed to be visible or not, and then assigns the visibility based on that.

toolArray: same as display array, the tools currently in the display array of the layer tool
itemVisibilityArray: different, uses the root visibility to see if an item is currently visible
The two above items do use the same id values, so they can be matched.
isActualylVisible: the current up to date status of the visibility of an item
isExpanded: is used to see if both are folders (though if ID's match they should be) and then can be used to set isExpanded for the folder (so if it's open in the application it'll be set to open in the map-config)
Finally visibility is set, recursively.

Returns the toolArray.



### copyIntoJSONObject

```

    // takes the empty JSON holder and the smk object and fills the smkJSON holder with the useful values of smk to create a JSON file that can be used as a map-config
    // or at least as a similar file
    // should come back and clean this up into a readable for loop going through smk and checking all it's properties against jsonObjectHolder's properties that way
    copyIntoJSONObject: function( smk ){
        let jsonObjectHolder = this.createSMKJSONObject()
        
        jsonObjectHolder = this.copyFromsmk ( jsonObjectHolder, smk);

        // check state and set it appropriately for the various tool displayers
        // first turn everything off
        for (let tool in jsonObjectHolder.tools) {
            if (jsonObjectHolder.tools[tool].type == "layers") {
                jsonObjectHolder.tools[tool].display = this.recursiveToggleDisplayOff(jsonObjectHolder.tools[tool].display);
                jsonObjectHolder.tools[tool].display = this.recuresiveSetDisplayVisibility( jsonObjectHolder.tools[tool].display, SMK.MAP[1].$viewer.layerDisplayContext.root.items);
            }
        }
        
        // can find co-ordinates and zoom here, but only if it's changed
        if (smk.$viewer.map._animateToCenter){
            //////console.log(smk.$viewer.map._animateToCenter)
            jsonObjectHolder.viewer.location.center[0] = smk.$viewer.map._animateToCenter.lng;
            jsonObjectHolder.viewer.location.center[1] = smk.$viewer.map._animateToCenter.lat;
        }
        if (smk.$viewer.map._animateToZoom){
            //////console.log(smk.$viewer.map._animateToZoom)
            jsonObjectHolder.viewer.location.zoom = smk.$viewer.map._animateToZoom;
        }
        //handle all the exports of leaflet drawing layers as well as GeoJSON layers here
        if (smk.$viewer.type == "leaflet") {
            jsonObjectHolder = this.handleLeafletDrawingsAndGeoJSONLayers( smk, jsonObjectHolder );
        } else {
            ////console.log ("No esri3D support for circles yet, sorry.")
        }
        return jsonObjectHolder;
    },

```

jsonObjectHolder is our eventualy map-config.json file. Created and filled with current data in the first two lines.

jsonObjectHolder.tools are all the tools from the current map. These are set to their correct values via recursiveToggleDisplayOff and recursiveSetDisplayVisibility

smk.$viewer.map._animateToCenter is used to find our current map center, but only if it's changed recently.

smk.$viewer.map._animateTZoom is the same as above but for zoom rather that lat/lng.

jsonObjectHolder is set to the result of handleLeafletDrawingsAndGeoJSONLayers only if we're in a leaflet viewer otherwise none of those functions inside it will work.

return should be returning a complete map_config.json file after all the functions inside this.

### fillDrawingWithGeoJSON


Okay, this is the big one. It has a large loop, then calls multiple functions to deal with the two arrays created from the loop. It's not impossible to fathom once broken down, or if you focus on specfic sections.


```

  // Takes all the Layer information that comes from drawings or GeoJSON and converts it to GeoJSON for export 
    fillDrawingsWithGeoJSON: function( smk, jsonObjectHolder){
        let arrayOfGeometryCollections = []
        let arrayOfMultiPoints = []

        //this is a loop through every layer on the map
        for (let drawing in smk.$viewer.map._layers) {
            // if (typeof smk.$viewer.map._layers[drawing].options.style == "undefined") is true it means these are leaflet drawn drawings and not geoJson imports
            // this if is for leaflet layers created by the leaflet drawing tool
            if (typeof smk.$viewer.map._layers[drawing].options.style == "undefined") {
                    let drawingObj = this.getLeaftletDrawing(drawing, smk )
                    //check if drawing exists, and then convert it to geoJSON before adding it to the jsonObjectHolder
                    if (drawingObj != null) {
                        let geoJSONDrawingObj = this.convertLeafletDrawingToGeoJSON(drawingObj);
                        jsonObjectHolder.drawings.push( geoJSONDrawingObj );
                    }
                
                } else if (typeof smk.$viewer.map._layers[drawing].options.style !== "undefined" && typeof smk.$viewer.map._layers[drawing]._latlngs !== "undefined" ) {
                    // these should be all the layers imported through the geojson import tool in layerimport AKA were originally in GeoJSON
                    // need to handle geometry collections differently than straight geoJSON features
                    if (smk.$viewer.map._layers[drawing].options.originalGeoJSONType == "GeometryCollection"){
                        // check if arrayOfGeometryCollection already has a geometry collection in it
                        // if it does we need to find which element contains the other geometry collection pieces
                        if (arrayOfGeometryCollections.length != 0) {
                            for ( let element in arrayOfGeometryCollections) {
                                if (  this.checkForMatchingGeometryCollectionIDsAndHour(arrayOfGeometryCollections[element], smk.$viewer.map._layers[drawing])) {
                                    arrayOfGeometryCollections[element].arrayOfGeoCollectionElements.push(smk.$viewer.map._layers[drawing])
                                } else {
                                    // only should be added if we've already checked the other elements in the array to make sure there was nothing there
                                    if (element == arrayOfGeometryCollections.length - 1) {
                                        //must be a part of a different geometry collection
                                        arrayOfGeometryCollections.push(  this.createJSONGeometryCollectionObject(smk.$viewer.map._layers[drawing])   );
                                    }
                                }
                            }                          
                        } else {
                            // if the array doesn't have any elements in it, we can add the first element to the array which contains this geometry element
                            // as well as it's ID and Time for identification
                            arrayOfGeometryCollections.push(  this.createJSONGeometryCollectionObject(smk.$viewer.map._layers[drawing])   );
                        }
                    } else {
                        // handles everything that isn't a GeoJSON Geometry Collection
                        let geoJSONFromImport = this.retrieveExistingGeoJSONFromLeaflet(smk.$viewer.map._layers[drawing]);
                        jsonObjectHolder.drawings.push(geoJSONFromImport);
                    }

                // handles addition of point and multi point markers that only have a _latlng not a _latlngs
                } else if (typeof smk.$viewer.map._layers[drawing].options.style !== "undefined" && typeof smk.$viewer.map._layers[drawing]._latlng !== "undefined") {
                    if (smk.$viewer.map._layers[drawing].options.originalGeoJSONType == "MultiPoint") {
                        //multi points require special handling of their GeoJSON once retrieved to be reassembled into their multiarray form rather than seperate multipoint arrays
                        if (arrayOfMultiPoints.length != 0) {
                            for ( let element in arrayOfMultiPoints) {
                                if (  this.checkForMatchingMultiPointIDs(arrayOfMultiPoints[element], smk.$viewer.map._layers[drawing])) {
                                    arrayOfMultiPoints[element].arrayOfMultiPointElements.push(    smk.$viewer.map._layers[drawing]  )
                                } else {
                                    // only should be added if we've already checked the other elements in the array to make sure there was nothing there
                                    if (element == arrayOfMultiPoints.length - 1) {
                                    arrayOfMultiPoints.push( this.createJSONMultiPointCollectionObject(smk.$viewer.map._layers[drawing] ));
                                    }
                                }
                            }                          
                        } else {
                            // if the array doesn't have any elements in it, we can add the first element to the array which contains this multipoint element
                            // as well as it's ID and Time for identification
                            arrayOfMultiPoints.push( this.createJSONMultiPointCollectionObject(smk.$viewer.map._layers[drawing] ));
                        }
                    } else {
                        //the else just deals with regular points which are of course less complicated than multipoints
                        let geoJSONFromImport = this.retrieveExistingGeoJSONFromLeaflet(smk.$viewer.map._layers[drawing]);
                        jsonObjectHolder.drawings.push(geoJSONFromImport);
                    }
             }
        }

        // with all the multi point collections gathered together we need to assemble each element into the array (containing seperate multi points) into one multi point for each array element
        if (arrayOfMultiPoints.length != 0) {
            for (let multiPointElement in arrayOfMultiPoints){
                let multiPointGeoJSON = this.reassembleMultiPoints(arrayOfMultiPoints[multiPointElement]);
                jsonObjectHolder.drawings.push(multiPointGeoJSON);
            }
        } 

        
        // Once all the geomtry collections are, well collected they need to be built into their correct geoJSON, 
        if (arrayOfGeometryCollections.length != 0) {
            for (let element in arrayOfGeometryCollections){
                let geoJSONFromImport = this.reassembleGeoJSONGeometryCollection(arrayOfGeometryCollections[element]);
                jsonObjectHolder.drawings.push(geoJSONFromImport);
            }
        }

        // Now that the geometry collections are collected and identified, and all the multipoints and points are assemblemed in JSON, the two can be combined
        // we can loop through the available drawings for geometry collections, and then if a point matches their ID and hour it can be added to that geometry collection
        // if an encountered point has no collection then we can break
        // we'll make the changes into a copied version of jsonObjectHolder and then assign that to the actual jsonObjectHolder once the changes are made
        let tempJsonObjectHolder = jsonObjectHolder.drawings;
        tempJsonObjectHolder = this.combineGeometryCollectionsAndPointsAndMultiPoints(tempJsonObjectHolder, jsonObjectHolder);
        
        

        // still need to handle the chance that points and multipoints may have come from a geocollection made entirely of them, so we need to scan each element outside of a geocollection
        // and if it has a geocollection propery, then we need to scan each geocollection to see if the geocollectionID of the lone point/multi point matches the point of the geocollection
        // if there is a match, it's already inside and we can keep going, but if it finishes the loop without finding any geocollections with that ID then it needs to create it's geocollection
        tempJsonObjectHolder = this.handlePointAndMultiPointOnlyGeoCollections( tempJsonObjectHolder );

        


        // Now that all the points and multi points that should be inside their geoCollections are safely inside we'll copy over everything inside a geoCollection, or outside that has the
        // No Geo Collection value for their geometryCollectionIDPointAndMultiPoint
        jsonObjectHolder.drawings = []
        for (let drawing in tempJsonObjectHolder){
            if ( typeof tempJsonObjectHolder[drawing].properties != "undefined" && typeof tempJsonObjectHolder[drawing].properties.geometryCollectionIDPointAndMultiPoint != "undefined" && tempJsonObjectHolder[drawing].geometry.type != "GeometryCollection" && tempJsonObjectHolder[drawing].properties.geometryCollectionIDPointAndMultiPoint != "No Geo Collection" && tempJsonObjectHolder[drawing].properties.geometryCollectionIDPointAndMultiPoint != null){
                //nothing happens because we're not adding anything
            } else {
                jsonObjectHolder.drawings.push(tempJsonObjectHolder[drawing])
            }  
        }
        return jsonObjectHolder;
    },


```

It’s probably best if I break this down section by section and talk about the code handling certain things.


```
 // if (typeof smk.$viewer.map._layers[drawing].options.style == "undefined") is true it means these are leaflet drawn drawings and not geoJson imports
            // this if is for leaflet layers created by the leaflet drawing tool
            if (typeof smk.$viewer.map._layers[drawing].options.style == "undefined") {
                    let drawingObj = this.getLeaftletDrawing(drawing, smk )
                    //check if drawing exists, and then convert it to geoJSON before adding it to the jsonObjectHolder
                    if (drawingObj != null) {
                        let geoJSONDrawingObj = this.convertLeafletDrawingToGeoJSON(drawingObj);
                        jsonObjectHolder.drawings.push( geoJSONDrawingObj );
                    }


```

This if (right after the start of the for loop which is the third line of code in this function) is responsible for handling all the leaflet drawings held inside the map layers. They're identified with by being undefined style since leaflet drawings never have a style value.Then we just get the leaflet drawing, then convert it to GeoJSON, then add it to our drawings array.

The next section is for seperating GeoJSON and GeoJSON that belongs to a Geometry Collection.


```
} else if (typeof smk.$viewer.map._layers[drawing].options.style !== "undefined" && typeof smk.$viewer.map._layers[drawing]._latlngs !== "undefined" ) {
                    // these should be all the layers imported through the geojson import tool in layerimport AKA were originally in GeoJSON
                    // need to handle geometry collections differently than straight geoJSON features
                    if (smk.$viewer.map._layers[drawing].options.originalGeoJSONType == "GeometryCollection"){
                        // check if arrayOfGeometryCollection already has a geometry collection in it
                        // if it does we need to find which element contains the other geometry collection pieces
                        if (arrayOfGeometryCollections.length != 0) {
                            for ( let element in arrayOfGeometryCollections) {
                                if (  this.checkForMatchingGeometryCollectionIDsAndHour(arrayOfGeometryCollections[element], smk.$viewer.map._layers[drawing])) {
                                    arrayOfGeometryCollections[element].arrayOfGeoCollectionElements.push(smk.$viewer.map._layers[drawing])
                                } else {
                                    // only should be added if we've already checked the other elements in the array to make sure there was nothing there
                                    if (element == arrayOfGeometryCollections.length - 1) {
                                        //must be a part of a different geometry collection
                                        arrayOfGeometryCollections.push(  this.createJSONGeometryCollectionObject(smk.$viewer.map._layers[drawing])   );
                                    }
                                }
                            }                          
                        } else {
                            // if the array doesn't have any elements in it, we can add the first element to the array which contains this geometry element
                            // as well as it's ID and Time for identification
                            arrayOfGeometryCollections.push(  this.createJSONGeometryCollectionObject(smk.$viewer.map._layers[drawing])   );
                        }
                    } else {
                        // handles everything that isn't a GeoJSON Geometry Collection
                        let geoJSONFromImport = this.retrieveExistingGeoJSONFromLeaflet(smk.$viewer.map._layers[drawing]);
                        jsonObjectHolder.drawings.push(geoJSONFromImport);
                    }

} else if()/// goes into another section

```

So this section looks at all drawings that have a style, and have _.latlngs assigned to them. All GeoJSON files imported into the system end up with a style value and everything that isn't a point ends up with a ._latlngs value (Points end up with just a ._latlng).

To tell the difference between layers that were originally part of a Geometry Collection and those that were non-Geometry Collection layers I used the originalGeoJSONType value. If the layer wasn't a Geometry Collection then it's a non-Point non-Geometry Collection GeoJSON Layer and the layer can be safely passed to retrieveExistingGeoJSONFromLeaflet to convert the layer to GeoJSON and then it's returned to our jsonObjectHolder.drawings.

On the other hand, if it is a Geometry Collection there are a few situations we could be in. But before I get into the specfics I should explain the overarching logic. There is an arrayOfGeometryCollections which is an array that holds each distinct GeometryCollection in a seperate value, and then all Features from the same GeometryCollection go to the same position inside the arrayOfGeometryCollections.

This array exists because if you have multiple Geometry Collections you need to be able to tell the difference between them, but also because we're going to be creating the Geometry Collections inside this loop as we go because they don't currently exist. Layers have no concept of Geometry Collections.

So for example the "if (arrayOfGeometryCollections.length != 0)" is seeing if we've found any Geometry Collections yet, if we have this value will be higher than zero and we enter, but if not that means the Geometry Collection element we've found is the first element from a Geometry Collection we've seen. Since it's the first we've seen we can just add it to our array (after running createJSONGeometryCollectionObject).

Now because we've added to our arrayOfGeometryCollections the next value we find from that collection will need to go inside it, so first it'll pass the "if (arrayOfGeometryCollections.length != 0)" because that array now has a Geometry Collection inside it. Then we'll start looking for a match by going through all the Geometry Collections in the array looking for a match. 

We using a matching function, and if it matches we can add this element to that collection of Geometry Collection layers. If on the other hand it doesn't match any of the GeoCollections in the array we instead need to create a new Geometry Collection for it to belong to.

Now at this point while we're gathering all of the Geometry Collection Layers, they are just that, layers. They have not yet been converted to GeoJSON, that will happen later once we have all the layers with their GeoJSON Collections.


The next sections handles the point and multi point markers that we just avoided dealing with.

```

 // handles addition of point and multi point markers that only have a _latlng not a _latlngs
                } else if (typeof smk.$viewer.map._layers[drawing].options.style !== "undefined" && typeof smk.$viewer.map._layers[drawing]._latlng !== "undefined") {
                    if (smk.$viewer.map._layers[drawing].options.originalGeoJSONType == "MultiPoint") {
                        //multi points require special handling of their GeoJSON once retrieved to be reassembled into their multiarray form rather than seperate multipoint arrays
                        if (arrayOfMultiPoints.length != 0) {
                            for ( let element in arrayOfMultiPoints) {
                                if (  this.checkForMatchingMultiPointIDs(arrayOfMultiPoints[element], smk.$viewer.map._layers[drawing])) {
                                    arrayOfMultiPoints[element].arrayOfMultiPointElements.push(    smk.$viewer.map._layers[drawing]  )
                                } else {
                                    // only should be added if we've already checked the other elements in the array to make sure there was nothing there
                                    if (element == arrayOfMultiPoints.length - 1) {
                                    arrayOfMultiPoints.push( this.createJSONMultiPointCollectionObject(smk.$viewer.map._layers[drawing] ));
                                    }
                                }
                            }                          
                        } else {
                            // if the array doesn't have any elements in it, we can add the first element to the array which contains this multipoint element
                            // as well as it's ID and Time for identification
                            arrayOfMultiPoints.push( this.createJSONMultiPointCollectionObject(smk.$viewer.map._layers[drawing] ));
                        }
                    } else {
                        //the else just deals with regular points which are of course less complicated than multipoints
                        let geoJSONFromImport = this.retrieveExistingGeoJSONFromLeaflet(smk.$viewer.map._layers[drawing]);
                        jsonObjectHolder.drawings.push(geoJSONFromImport);
                    }

```

With both Points and Multi Points to handle Points are substantially easier. The Point layer just need to be sent to retrieveExistingGeoJSONFromLeaflet and you'll add your GeoJSON into the drawings array. Multi Points are slightly more complicated but the process is structurally similar to the process that  collects all the Geometry Collections. 

MultiPoints identify that the layer was originally a multi-point, then if we if our array of MultiPoints is still at zero we create a collection for multipoint layers, and add it to our array of multi points. Otherwise we're checking if our current layer is from an existing multi point, and if it's not and we've checked every position in the array we know it's from a new multipoint and create it's own position in the array and move on.

That's all for the big loop section of this function, now there are more or less just some clean up functions for the arrays we've been creating to turn them into GeoJSON as well as a way to combine Points and Multi Points with Geometry Collections or handle MultiPoints or Points that were from Geometry Collections just full of Points and Multi Points.

```


      // with all the multi point collections gathered together we need to assemble each element into the array (containing seperate multi points) into one multi point for each array element
        if (arrayOfMultiPoints.length != 0) {
            for (let multiPointElement in arrayOfMultiPoints){
                let multiPointGeoJSON = this.reassembleMultiPoints(arrayOfMultiPoints[multiPointElement]);
                jsonObjectHolder.drawings.push(multiPointGeoJSON);
            }
        } 


```

So for each element in our arrayOfMultiPoints we just want to create a MultiPoint GeoJSON object and add it to our drawings array.


The same needs to be done for our Geometry Collections:
```
     // Once all the geomtry collections are, well collected they need to be built into their correct geoJSON, 
        if (arrayOfGeometryCollections.length != 0) {
            for (let element in arrayOfGeometryCollections){
                let geoJSONFromImport = this.reassembleGeoJSONGeometryCollection(arrayOfGeometryCollections[element]);
                jsonObjectHolder.drawings.push(geoJSONFromImport);
            }
        }

```

At this point, all the layers have been converted into GeoJSON, but not 100% correctly as not everything is nested where it should be nested.


```

// Now that the geometry collections are collected and identified, and all the multipoints and points are assemblemed in JSON, the two can be combined
        // we can loop through the available drawings for geometry collections, and then if a point matches their ID and hour it can be added to that geometry collection
        // if an encountered point has no collection then we can break
        // we'll make the changes into a copied version of jsonObjectHolder and then assign that to the actual jsonObjectHolder once the changes are made
        let tempJsonObjectHolder = jsonObjectHolder.drawings;
        tempJsonObjectHolder = this.combineGeometryCollectionsAndPointsAndMultiPoints(tempJsonObjectHolder, jsonObjectHolder);

```

So the GeometryCollections and the Points and MultiPoints are all combined here, using a seperate array.

Then we need to handle Points and MultiPoints that came from GeoCollections of only Points and MultiPoints:

```
   // still need to handle the chance that points and multipoints may have come from a geocollection made entirely of them, so we need to scan each element outside of a geocollection
        // and if it has a geocollection propery, then we need to scan each geocollection to see if the geocollectionID of the lone point/multi point matches the point of the geocollection
        // if there is a match, it's already inside and we can keep going, but if it finishes the loop without finding any geocollections with that ID then it needs to create it's geocollection
        tempJsonObjectHolder = this.handlePointAndMultiPointOnlyGeoCollections( tempJsonObjectHolder );
```

The last section is only copying over "correct" values from the temp version of jsonObjectHolder. Correct being in this case meaning that objects that should be only inside Geometry Collections are inside (and the versions of them that existed outside are not transfered over) and the same for objects outside Geometry Collections that had no Geometry Collections are still transfered over.

And that's the end of most likely the largest function in util.js, yeah there are a few loops, but ultimately it works correctly and is partioned enough that you can see which loop is responsible for what overall process.


### handlePointAndMultiPointOnlyGeoCollections

This process is slightly complicated. The point of this function is to account for Points and MutliPoints that have come from Geometry Collections made entirely out of them. If they were, it means no Geometry Collection was created for them, and therefore they had none to be added to later.

This solves this by not only creating a collection of GeometryCollections, it also makes sure other Points and Multi Points that should be a part of those just created Geometry Collections get added correctly also.


```

// Handles the chance that points and multipoints may have come from a geocollection made entirely of them, so we need to scan each element outside of a geocollection
        // and if it has a geocollection propery, then we need to scan each geocollection to see if the geocollectionID of the lone point/multi point matches the point of the geocollection
        // if there is a match, it's already inside and we can keep going
        // if there is match and it's not already inside it's probably from a geocollection that was created during this function and should be added
        //but if it finishes the loop without finding any geocollections with that ID then it needs to create it's geocollection
        handlePointAndMultiPointOnlyGeoCollections: function  ( tempJsonObjectHolder) {
        for (let geoJSONElement in tempJsonObjectHolder){
            if ( // check if our object is a geoJSON element that is supposed to be a part of a GeoCollection
                typeof tempJsonObjectHolder[geoJSONElement].properties != "undefined"
                && typeof tempJsonObjectHolder[geoJSONElement].properties.geometryCollectionIDPointAndMultiPoint != "undefined" 
                && tempJsonObjectHolder[geoJSONElement].geometry.type != "GeometryCollection"
                && tempJsonObjectHolder[geoJSONElement].properties.geometryCollectionIDPointAndMultiPoint != "No Geo Collection" 
                && tempJsonObjectHolder[geoJSONElement].properties.geometryCollectionIDPointAndMultiPoint != null){
                // if it is we need to see if there are any geojson collections with that information, if there are we need to check if the element exists inside the collection
                let elementExistsInCollection = false;

                loopToCheckIfOurElementShouldBelongToAnExistingCollection:
                    for (let geoJSONCollection in tempJsonObjectHolder){
                        if ( // if this object is a geometry collection, since we know that we should compare ID's to see if this is a geometry collection our current element came from
                        tempJsonObjectHolder[geoJSONCollection].geometryCollectionIDPointAndMultiPoint != "undefined"
                        &&  tempJsonObjectHolder[geoJSONCollection].geometryCollectionHour != "undefined"){
                           
                            if ( // if this means this object came from this geometry collection, now we need to check if it's already inside it
                                tempJsonObjectHolder[geoJSONCollection].geometryCollectionIDPointAndMultiPoint == tempJsonObjectHolder[geoJSONElement].properties.geometryCollectionIDPointAndMultiPoint
                                && tempJsonObjectHolder[geoJSONCollection].geometryCollectionHour  == tempJsonObjectHolder[geoJSONElement].properties.geometryCollectionHour){
                                    

                                    loopToCheckIfOurElementIsAlreadyInTheCollection:
                                        for (let geometryCollectionElement in tempJsonObjectHolder[geoJSONCollection].geometry.geometries){
                                            if( 
                                            tempJsonObjectHolder[geoJSONCollection].geometry.geometries[geometryCollectionElement].type == tempJsonObjectHolder[geoJSONElement].geometry.type
                                            && tempJsonObjectHolder[geoJSONCollection].geometry.geometries[geometryCollectionElement].coordinates == tempJsonObjectHolder[geoJSONElement].geometry.coordinates){
                                                // if this is a match then the object already exists inside this geometry collection and we can break this loop
                                                // because we found our element inside an existing collection, we don't need to check for other collections (its specfic ID came from this one)
                                                elementExistsInCollection = true;
                                                break loopToCheckIfOurElementShouldBelongToAnExistingCollection;
                                            } else if ( geometryCollectionElement == tempJsonObjectHolder[geoJSONCollection].geometry.geometries.length - 1 ){
                                                // if this else occurs it means we checked every element and this point does not already exist, but it should be a part of this collection
                                                // this likely occurs because this GeoCollection was created during this loop, and so this point can be added to it

                                                // because features keep their properties above their geometry, the properties need to be grabbed and recombined with the geometry collection to fit in a geo collection
                                                let tempJsonPointOrMultiPointObject = tempJsonObjectHolder[geoJSONElement].geometry;
                                                tempJsonPointOrMultiPointObject.properties = (tempJsonObjectHolder[geoJSONElement].properties);
                                                tempJsonObjectHolder[geoJSONCollection].geometry.geometries.push(tempJsonPointOrMultiPointObject);
                                                elementExistsInCollection = true;
                                                break loopToCheckIfOurElementShouldBelongToAnExistingCollection;

                                            }  

                                        }
                                }
                        }
                    }
                    // so if we've checked every element and there are no geometry collections we've come from then we need to create one of our own, and add ourselves to it
                    if (!elementExistsInCollection){
                        //create the geometrycolelction shell
                        let geometryCollectionJSON = '{"type": "Feature", "geometry": { "type": "GeometryCollection", "geometries": [] }, "geometryCollectionHour" : "", "geometryCollectionIDPointAndMultiPoint": ""}';
                        geometryCollectionJSON = JSON.parse(geometryCollectionJSON);
                        // add the outer values to the geometry collection
                        geometryCollectionJSON.geometryCollectionHour = tempJsonObjectHolder[geoJSONElement].properties.geometryCollectionHour;
                        geometryCollectionJSON.geometryCollectionIDPointAndMultiPoint = tempJsonObjectHolder[geoJSONElement].properties.geometryCollectionIDPointAndMultiPoint;

                        // add the first point or multi point element to the geometry collection
                        let tempJsonPointOrMultiPointObject = tempJsonObjectHolder[geoJSONElement].geometry;
                        tempJsonPointOrMultiPointObject.properties = (tempJsonObjectHolder[geoJSONElement].properties);
                        geometryCollectionJSON.geometry.geometries.push(tempJsonPointOrMultiPointObject);

                        // add the new geometry collection to the end of the tempJsonObjectHolder
                        tempJsonObjectHolder.push(geometryCollectionJSON);
                    }

            }

        }
            return tempJsonObjectHolder
    }



```

So first we make sure this isn't an existing GeoCollection and then we make sure that the geometryCollectionIDPointAndMultiPoint isn't "No Geo Collection" or null. IE that this is a Point or Multi Point that actually was part of a GeoCollection.


```
                loopToCheckIfOurElementShouldBelongToAnExistingCollection:
                    for (let geoJSONCollection in tempJsonObjectHolder){
                        if ( // if this object is a geometry collection, since we know that we should compare ID's to see if this is a geometry collection our current element came from
                        tempJsonObjectHolder[geoJSONCollection].geometryCollectionIDPointAndMultiPoint != "undefined"
                        &&  tempJsonObjectHolder[geoJSONCollection].geometryCollectionHour != "undefined"){
                           
                            if ( // if this means this object came from this geometry collection, now we need to check if it's already inside it
                                tempJsonObjectHolder[geoJSONCollection].geometryCollectionIDPointAndMultiPoint == tempJsonObjectHolder[geoJSONElement].properties.geometryCollectionIDPointAndMultiPoint
                                && tempJsonObjectHolder[geoJSONCollection].geometryCollectionHour  == tempJsonObjectHolder[geoJSONElement].properties.geometryCollectionHour){
                                    

                                    loopToCheckIfOurElementIsAlreadyInTheCollection:
                                        for (let geometryCollectionElement in tempJsonObjectHolder[geoJSONCollection].geometry.geometries){
                                            if( 
                                            tempJsonObjectHolder[geoJSONCollection].geometry.geometries[geometryCollectionElement].type == tempJsonObjectHolder[geoJSONElement].geometry.type
                                            && tempJsonObjectHolder[geoJSONCollection].geometry.geometries[geometryCollectionElement].coordinates == tempJsonObjectHolder[geoJSONElement].geometry.coordinates){
                                                // if this is a match then the object already exists inside this geometry collection and we can break this loop
                                                // because we found our element inside an existing collection, we don't need to check for other collections (its specfic ID came from this one)
                                                elementExistsInCollection = true;
                                                break loopToCheckIfOurElementShouldBelongToAnExistingCollection;
                                            } else if ( geometryCollectionElement == tempJsonObjectHolder[geoJSONCollection].geometry.geometries.length - 1 ){
                                                // if this else occurs it means we checked every element and this point does not already exist, but it should be a part of this collection
                                                // this likely occurs because this GeoCollection was created during this loop, and so this point can be added to it

                                                // because features keep their properties above their geometry, the properties need to be grabbed and recombined with the geometry collection to fit in a geo collection
                                                let tempJsonPointOrMultiPointObject = tempJsonObjectHolder[geoJSONElement].geometry;
                                                tempJsonPointOrMultiPointObject.properties = (tempJsonObjectHolder[geoJSONElement].properties);
                                                tempJsonObjectHolder[geoJSONCollection].geometry.geometries.push(tempJsonPointOrMultiPointObject);
                                                elementExistsInCollection = true;
                                                break loopToCheckIfOurElementShouldBelongToAnExistingCollection;

                                            }  

                                        }
                                }
                        }
                    }
```

So this section uses the values in the tempJsonObjectHolder to find existing GeoCollections because we want to see if the Point Multi Point value already exists within it. Once we find a Geometry Collection that our object came from there are two main options. One this element already exists within that array, and therefore we can stop looking for a GeoCollection for it to belong to and break out. Or two it did come from this GeoCollection but there isn't a Feature inside it that matches this value so it actually needs to be added inside it.

Now if instead we went through all the elements and found no GeoCollections that our Points or MultiPoints came from then instead we need to create a Geometry Collection shell to house or Points and//or MultiPoints.

```
 // so if we've checked every element and there are no geometry collections we've come from then we need to create one of our own, and add ourselves to it
                    if (!elementExistsInCollection){
                        //create the geometrycolelction shell
                        let geometryCollectionJSON = '{"type": "Feature", "geometry": { "type": "GeometryCollection", "geometries": [] }, "geometryCollectionHour" : "", "geometryCollectionIDPointAndMultiPoint": ""}';
                        geometryCollectionJSON = JSON.parse(geometryCollectionJSON);
                        // add the outer values to the geometry collection
                        geometryCollectionJSON.geometryCollectionHour = tempJsonObjectHolder[geoJSONElement].properties.geometryCollectionHour;
                        geometryCollectionJSON.geometryCollectionIDPointAndMultiPoint = tempJsonObjectHolder[geoJSONElement].properties.geometryCollectionIDPointAndMultiPoint;

                        // add the first point or multi point element to the geometry collection
                        let tempJsonPointOrMultiPointObject = tempJsonObjectHolder[geoJSONElement].geometry;
                        tempJsonPointOrMultiPointObject.properties = (tempJsonObjectHolder[geoJSONElement].properties);
                        geometryCollectionJSON.geometry.geometries.push(tempJsonPointOrMultiPointObject);

                        // add the new geometry collection to the end of the tempJsonObjectHolder
                        tempJsonObjectHolder.push(geometryCollectionJSON);
                    }


```

After that the function finishes and we return our modified tempJsonObjectHolder.



### isPointOrMultiFromGeoCollection

Simple function, checking if a Point or Multi Point is from a Geometry Collection.

```

    //first check if feature is a point or multi point
    // if not then return
    // then if it is,
    // check if it's geometryCollectionIDPointAndMultiPoint equals "No Geo Collection", if so then return
    // if not then compare it's geometryCollectionIDPointAndMultiPoint and geometryCollecionHour for a match
    isPointOrMultiFromGeoCollection : function ( maybeGeoCollectionPointOrMultiPoint, geoCollection){
        let match = false

        // if this is true the geoCollection is not a geoCollection
        if (typeof geoCollection.geometryCollectionHour == "undefined" && typeof geoCollection.geometryCollectionIDPointAndMultiPoint  == "undefined"){
            return match;
        }
        //checking if it's a point or multi point, if it isn't return false
        if (maybeGeoCollectionPointOrMultiPoint.geometry.type == "Point" || maybeGeoCollectionPointOrMultiPoint.geometry.type == "MultiPoint"){
                // checking if it's part of a geo collection, if it isn't return false
            if (maybeGeoCollectionPointOrMultiPoint.properties.geometryCollectionIDPointAndMultiPoint == "No Geo Collection"){
                return match;
            }
            //checking if ID's and hours match
            if (maybeGeoCollectionPointOrMultiPoint.properties.geometryCollectionIDPointAndMultiPoint == geoCollection.geometryCollectionIDPointAndMultiPoint && maybeGeoCollectionPointOrMultiPoint.properties.geometryCollectionHour == geoCollection.geometryCollectionHour){
                
                match = true;
                return match;
            }
        }
        return match;
    },



```

The first if elemeninates it from an existing GeoCollection because it doesn't know what those things are by having geometryCollectionour and geometryCollectionIDPointandMultiPoint undefined.

The second check is for Point and Multi Point to make sure it's one of those types. If it is one of those types then we need to see if not from a Geometry collection.

The final test is seeing if the Geometry Collection we're comparing against is the the same as the Geometry Collection ID attached to our Points and Multi Points. If they match, match becomes true and we return.



### createJSONMultiPointCollectionObject

This creates a housing for all MultiPoints that need to be collected when they're still loose MultiPoints layers.

```
    createJSONMultiPointCollectionObject: function  ( geoJSONFromLeaflet ) {
        let jsonArrayElements = '{ "id": "", "arrayOfMultiPointElements": [] }'
        jsonArrayElements = JSON.parse(jsonArrayElements)
        jsonArrayElements.id = geoJSONFromLeaflet.options.id
        jsonArrayElements.arrayOfMultiPointElements.push(geoJSONFromLeaflet)

        return jsonArrayElements
    },
```

### reassembleMultiPoints

This function takes leaflet layers representing Multi Points, and returns a single GeoJSON element with all the MultiPoint values as one feature.

```
   reassembleMultiPoints: function ( multiPointElements){
        let multiPointGeoJSONIndividual = [];

        for (let individualMultiPoints in multiPointElements.arrayOfMultiPointElements){
            multiPointGeoJSONIndividual.push(this.retrieveExistingGeoJSONFromLeaflet(multiPointElements.arrayOfMultiPointElements[individualMultiPoints]));
        }
        for (let singleMultiPoint in multiPointGeoJSONIndividual){
            if (singleMultiPoint != 0) {
            
            //by putting all the points in the same section of the GeoJSON you reassmble the multipoint correctly
            multiPointGeoJSONIndividual[0].geometry.coordinates.push(multiPointGeoJSONIndividual[singleMultiPoint].geometry.coordinates[0]);
            }
        }
        //that's also why we only return the first point, as it has all the other points inside it
        return multiPointGeoJSONIndividual[0];
    },

```

The function's first loop starts by looping through all the layers that are from the same GeoCollection in the first place. Then it transforms the leaflet layer data into real GeoJSON via the retrieveExistingGeoJSONFromLeaflet function.

Once all the leaflet layers have been transformed to GeoJSON everything still isn't quiet correct. For example instead of a Multi Point Feature having 10 different point values, you'd have ten Multi Point Features each with one point value.

So since this function only accepts MultiPoints from the same collection, in the second loop we take all the coordinate values from layer multipoints and add them to the coordinates section of the first multi point.

Then we just return that Multi Point feature and not the others ensuring you get your one Multi Point with ten valus and not vice versa.

### checkForMatchingMultiPointIDs

This checks if an arrayOfMultiPoints ID vlaue is the same as an individual Multi Point's ID value. 


```
   checkForMatchingMultiPointIDs : function (arrayOfMultiPoints, multiPointElement){
        let match = false
        if (arrayOfMultiPoints.id == multiPointElement.options.id ){
            match = true;
        }
        return match
    },
```

I am positive you understand how this works. 



### handleLeafletDrawingsAndGeoJSONLayers

This drawing is generally one of the last steps taken by the Session Export process. It's main concerns other than calling fillDrawingsWithGeoJSON (which does most of the work) it wraps the returned drawing in the FeatureCollections any of those GeoJSON drawings originally came from. As the Feature Collections are the outmost layer to wrap around GeoJSON it needs to be done last. Granted it probably could have been done first. But probably not in the middle.


```
 handleLeafletDrawingsAndGeoJSONLayers: function  ( smk, jsonObjectHolder ){
                   // geometry collections can be multiple objects and must be stored in an array of their subelements until they can be all collected at once
                    jsonObjectHolder = this.fillDrawingsWithGeoJSON(smk, jsonObjectHolder)
                   //  wrap everything that comes from a feature collection in it's feature collection, that way markers which are outside their feature collections
                   // will not interfere, eg we will only check markers outside feature elements versus markers inside feature elements

                   // we can assume that points appear by themselves, or as part of a collection which contains other non point elements

                   let arrayOfFeatureCollections = []
                   for ( let drawing in jsonObjectHolder.drawings){
                        let featureCollection = '{ "type": "FeatureCollection", "features" : [], "properties": { "featureCollectionID" : null}} ';
                        featureCollection = JSON.parse(featureCollection);
                        let featureCollectionID = null

                        switch(jsonObjectHolder.drawings[drawing].geometry.type) {
                            case "Point":
                                featureCollectionID = this.getFeatureElementFeatureCollectionTime( jsonObjectHolder.drawings[drawing])
                                arrayOfFeatureCollections = this.buildingAFeatureCollection ( arrayOfFeatureCollections, featureCollection, featureCollectionID, jsonObjectHolder.drawings[drawing])
                                break;
                            case "LineString":                                
                                featureCollectionID = this.getFeatureElementFeatureCollectionTime( jsonObjectHolder.drawings[drawing])                                
                                arrayOfFeatureCollections = this.buildingAFeatureCollection ( arrayOfFeatureCollections, featureCollection, featureCollectionID, jsonObjectHolder.drawings[drawing])
                                break;
                            case "Polygon":                               
                                featureCollectionID = this.getFeatureElementFeatureCollectionTime( jsonObjectHolder.drawings[drawing])                              
                                arrayOfFeatureCollections = this.buildingAFeatureCollection ( arrayOfFeatureCollections, featureCollection, featureCollectionID, jsonObjectHolder.drawings[drawing])
                                break;
                            case "MultiPoint":                                
                                featureCollectionID = this.getFeatureElementFeatureCollectionTime( jsonObjectHolder.drawings[drawing])                               
                                arrayOfFeatureCollections = this.buildingAFeatureCollection ( arrayOfFeatureCollections, featureCollection, featureCollectionID, jsonObjectHolder.drawings[drawing])
                                break;
                            case "MultiLineString":                                
                                featureCollectionID = this.getFeatureElementFeatureCollectionTime( jsonObjectHolder.drawings[drawing])                                
                                arrayOfFeatureCollections = this.buildingAFeatureCollection ( arrayOfFeatureCollections, featureCollection, featureCollectionID, jsonObjectHolder.drawings[drawing])
                                break;
                            case "MultiPolygon":                                
                                featureCollectionID = this.getFeatureElementFeatureCollectionTime( jsonObjectHolder.drawings[drawing])                                
                                arrayOfFeatureCollections = this.buildingAFeatureCollection ( arrayOfFeatureCollections, featureCollection, featureCollectionID, jsonObjectHolder.drawings[drawing])
                                break;
                            case "GeometryCollection":                            
                                featureCollectionID = this.getFeatureElementFeatureCollectionTimeForGeometryCollection( jsonObjectHolder.drawings[drawing].geometry )                               
                                arrayOfFeatureCollections = this.buildingAFeatureCollection ( arrayOfFeatureCollections, featureCollection, featureCollectionID, jsonObjectHolder.drawings[drawing])
                                break;
                            default:
                                console.log("Not one of the choices")  
                        }
                   }
                   // now that all the featureCollections have been built it should be safe to add them to the jsonObjectHolder, though ideally we'll clear out any element with
                   // a feature collection id first, which works fine for non-markers. All loose markers outside collections 

                   // remove all features with feature elements
                   // create a temporary array to hold the drawings we want to keep
                   let tempDrawings = []
                   for ( let drawing in jsonObjectHolder.drawings) {
                       if ( typeof jsonObjectHolder.drawings[drawing].properties =="undefined" || jsonObjectHolder.drawings[drawing].properties.featureCollectionTime != null){
                           // this if handles the loose No Collection features which are supposed to be kept as they were added outside a feature collection (for non-geo collection)
                            if (typeof jsonObjectHolder.drawings[drawing].properties !="undefined" && jsonObjectHolder.drawings[drawing].properties.featureCollectionTime == "No Collection"){
                                tempDrawings.push(jsonObjectHolder.drawings[drawing])
                            // the else-if on the other hand handles loose No Collection features which are kept as they're added outside a feature collection but are GeometryCollections
                            } else if(typeof jsonObjectHolder.drawings[drawing].geometry.type !="undefined" && jsonObjectHolder.drawings[drawing].geometry.type == "GeometryCollection"){
                                for ( let geometryCollectionElement in jsonObjectHolder.drawings[drawing].geometry.geometries){
                                    if (typeof jsonObjectHolder.drawings[drawing].geometry.geometries[geometryCollectionElement].properties !="undefined" && jsonObjectHolder.drawings[drawing].geometry.geometries[geometryCollectionElement].properties.featureCollectionTime == "No Collection"){
                                        tempDrawings.push(jsonObjectHolder.drawings[drawing])
                                        break
                                    }
                                }
                            } else {
                                //this deletes all the elements that are part of feature collections and are already safely in those feature collections
                                delete jsonObjectHolder.drawings[drawing];
                            }
                       } else {
                           tempDrawings.push(jsonObjectHolder.drawings[drawing])
                       }
                   }
                   jsonObjectHolder.drawings = tempDrawings;
                   // once they're all removed the json object holder drawings can have the feature element collections added
                   for (let featureCollectionFromArray in arrayOfFeatureCollections){
                       jsonObjectHolder.drawings.push(arrayOfFeatureCollections[featureCollectionFromArray])
                   }
        return jsonObjectHolder
    },

```

So this function right away fills in our jsonObjectHolder with all the data from fillDrawingsWithGeoJSON which means we have all our data set correctly, all our GeoJSON in place, and the only thing they're missing is being wrapped in a Feature Collection if they were from one originally.

To do this we iterate through all the drawings in jsonObjectHolder.drawings and check it's type (note that because we're using uppercase values we're not matching any of the leaflet drawings that were translated to GeoJSON, these are all values that were originally GeoJSON).

So for all the non-Geometry Collection types we get an ID to see which feature collection they belonged to, we pass that value alongside our arrayOfFeatureCollections (the empty shell to hold all the possible different Feature Collections),  the featureCollection object holding the GeoJSON structure of a Feature Collection, and then then the specific GeoJSON we're adding.

If the value was part of a Feature Collection our arrayOfFeatureCollections is assigned itself but with a feature collection with GeoJSON inside it.

This repeats for all our drawings and then we move to the second half of the Feature Collection process.

```
                   // now that all the featureCollections have been built it should be safe to add them to the jsonObjectHolder, though ideally we'll clear out any element with
                   // a feature collection id first, which works fine for non-markers. All loose markers outside collections 

                   // remove all features with feature elements
                   // create a temporary array to hold the drawings we want to keep
                   let tempDrawings = []
                   for ( let drawing in jsonObjectHolder.drawings) {
                       if ( typeof jsonObjectHolder.drawings[drawing].properties =="undefined" || jsonObjectHolder.drawings[drawing].properties.featureCollectionTime != null){
                           // this if handles the loose No Collection features which are supposed to be kept as they were added outside a feature collection (for non-geo collection)
                            if (typeof jsonObjectHolder.drawings[drawing].properties !="undefined" && jsonObjectHolder.drawings[drawing].properties.featureCollectionTime == "No Collection"){
                                tempDrawings.push(jsonObjectHolder.drawings[drawing])
                            // the else-if on the other hand handles loose No Collection features which are kept as they're added outside a feature collection but are GeometryCollections
                            } else if(typeof jsonObjectHolder.drawings[drawing].geometry.type !="undefined" && jsonObjectHolder.drawings[drawing].geometry.type == "GeometryCollection"){
                                for ( let geometryCollectionElement in jsonObjectHolder.drawings[drawing].geometry.geometries){
                                    if (typeof jsonObjectHolder.drawings[drawing].geometry.geometries[geometryCollectionElement].properties !="undefined" && jsonObjectHolder.drawings[drawing].geometry.geometries[geometryCollectionElement].properties.featureCollectionTime == "No Collection"){
                                        tempDrawings.push(jsonObjectHolder.drawings[drawing])
                                        break
                                    }
                                }
                            } else {
                                //this deletes all the elements that are part of feature collections and are already safely in those feature collections
                                delete jsonObjectHolder.drawings[drawing];
                            }
                       } else {
                           tempDrawings.push(jsonObjectHolder.drawings[drawing])
                       }
                   }
                   jsonObjectHolder.drawings = tempDrawings;
                   // once they're all removed the json object holder drawings can have the feature element collections added
                   for (let featureCollectionFromArray in arrayOfFeatureCollections){
                       jsonObjectHolder.drawings.push(arrayOfFeatureCollections[featureCollectionFromArray])
                   }

```

Because all the elements outside a Feature Collection were copied to inside a Feature Collection that data now exists in two places. Therefore everything outside that has a Feature Collection needs to be removed.

This is accomplished by keeping an array of all the drawings we wish to keep, by creating a temp array and only transfering to it values that are either Features and Geometry Collections that did not have Feature Collections and entire Feature Collections. Anythng else loose is not transfered over and therefore discarded when drawings is given the value of tempDrawings.

Then at the end all the Feature Collection(including their inner values) are added to the jsonObjectHolder.


### buildingAFeatureCollection

This function is responsible for collecting all GeoJSON inside the original Feature Collections they came from.

```

    buildingAFeatureCollection: function ( arrayOfFeatureCollections, featureCollectionJSON, featureCollectionID, geoJSONFeature ){

        //First we check if the array of feature collections is empty, if it is we skip to the else where we put the first element in it
        // However if it's not empty we start comparing it's feature collection ID, with the feature collection ID of the element we're looking to add
        // If there is a match, great add that feature to the feature collection object inside the array
        // if there isn't a match we need to wait until we've checked every element of the array, if there still isn't a match we need to create a new array element and push that
        
        // This if handles points being added which still do not have proper processing AND any feature that isn't part of a collection
        if (featureCollectionID == null || featureCollectionID == "No Collection"){
            return arrayOfFeatureCollections
        }

        if (arrayOfFeatureCollections.length != 0) {
            for (let featureCollection in arrayOfFeatureCollections){
                
                // this is the simplest option, we looked for a match and found one so we're adding this feature to that collection
                if (arrayOfFeatureCollections[featureCollection].properties.featureCollectionID == featureCollectionID) {
                    arrayOfFeatureCollections[featureCollection].features.push(geoJSONFeature)
                    break;

                } else {
                    // this is where we checked all existing elements and couldn't find a match so we've added one
                    if (featureCollection == arrayOfFeatureCollections.length - 1){
                        featureCollectionJSON.properties.featureCollectionID = featureCollectionID
                        featureCollectionJSON.features.push(geoJSONFeature)
                        arrayOfFeatureCollections.push( featureCollectionJSON)
                    }
                }
           }
           // this else handles the condition where there isn't anything in the array of feature collections yet so we need to place the first feature collection object into it with the first feature
        } else {
            featureCollectionJSON.properties.featureCollectionID = featureCollectionID
            featureCollectionJSON.features.push(geoJSONFeature)
            arrayOfFeatureCollections.push( featureCollectionJSON)
        }       
        return arrayOfFeatureCollections
    },

```

Essentially there are three options: 

1.  Our arrayOfFeatureCollections is empty, so the element we found that belongs to a feature collection jumps to the outer else so we assign the featureCollectionID to the featureCollectionJSON we passed in, then put the GeoJSON inside the featureCollectionJSON.features. Finally we put that featureCollectionJSON inside the arrayOfFeatureCollections so the other elements from it can be added to that loop.

2. We found a match between a Feature Collection inside our array, and the Feature we're compairing it with. In that case we can add that Feature Element right to our Feature Collection.

3. We checked all of the existing Feature Collections in the array of Feature Collections and didn't find a Feature Collection so we use our featureCollectionJSON by assigning it a new ID and adding our GeoJSONFeature to it. Similar to one, except it occurs when there are already other Feature Collections.

Finally at the end we return our arrayOfFeatureCollections now updated.


### getFeatureElementFeatureCollectionTime

It's a get function!

```

    getFeatureElementFeatureCollectionTime: function  ( feature ){
        return feature.properties.featureCollectionTime;
        
    },

```

Somtimes in software you need to get values often enough you write a get function. Sometimes you just do it because it looks nicer.


### getFeatureElementFeatureCollectionTimeForGeometryCollection

Like above, but for Geometry Collections. 

```

    getFeatureElementFeatureCollectionTimeForGeometryCollection: function  ( feature ){
        for ( let geometry in feature.geometries){

           if(feature.geometries[geometry].properties.featureCollectionTime != null) {
               return feature.geometries[geometry].properties.featureCollectionTime
           }
        }
        console.log("Wait.")
    },

```

Geometry Collections are structured slightly differently so they need a slightly different getter. That's about it.

### reassembleGeoJSONGeometryCollection

This function is responsible for taking all the layers that represent a single Geometry Collection (here refered to as element) and rebuilding that it into a GeoJSON Geometry Collection. It achieves this by building the standard GeoJSON Geometry Collection outer shell, and then in a loop translating all it's elements into GeoJSON, then stripping out the useful parts of those to add to the Geometry Collection GeoJSON.

```
    reassembleGeoJSONGeometryCollection: function ( element ){
        let geoJSONGeomtryCollectionObj = '{ "type": "Feature", "geometry": { "type": "GeometryCollection", "geometries": [] }, "geometryCollectionIDPointAndMultiPoint": null, "geometryCollectionHour": null }';
        geoJSONGeomtryCollectionObj = JSON.parse(geoJSONGeomtryCollectionObj);
        
        let geometryCollectionID = element.arrayOfGeoCollectionElements[0].options.creationID;
        let hour = element.arrayOfGeoCollectionElements[0].options.hour;
        
        for (let geoInformation in element.arrayOfGeoCollectionElements){
            

            // this function is designed to return the element as a feature object, so once we have the information we need
            // it needs to be pulled out of the geoJSON and assigned to our geometry collection object
           let geoJSON = this.retrieveExistingGeoJSONFromLeaflet( element.arrayOfGeoCollectionElements[geoInformation]);
           
            let geoJSONGeometryCollectionJSON = '{ "type": "", "coordinates": "", "properties": { "name" : null, "content" : null, "style" : null, "radius" : null, "featureCollectionTime": null }}';

            geoJSONGeometryCollectionJSON = JSON.parse(geoJSONGeometryCollectionJSON);
            geoJSONGeometryCollectionJSON.type = geoJSON.geometry.type;
            geoJSONGeometryCollectionJSON.coordinates = geoJSON.geometry.coordinates;

            geoJSONGeometryCollectionJSON.properties.name =  geoJSON.geometry.type;
            geoJSONGeometryCollectionJSON.properties.content = geoJSON.properties.content;
            geoJSONGeometryCollectionJSON.properties.style = geoJSON.properties.style;
            geoJSONGeometryCollectionJSON.properties.featureCollectionTime = geoJSON.properties.featureCollectionTime;

            geoJSONGeomtryCollectionObj.geometryCollectionIDPointAndMultiPoint = geometryCollectionID;
            geoJSONGeomtryCollectionObj.geometryCollectionHour = hour;

            geoJSONGeomtryCollectionObj.geometry.geometries.push(geoJSONGeometryCollectionJSON);

        }

        

        return geoJSONGeomtryCollectionObj

    },

```

We open by creating the Geometry Collection GeoJSON. Then we find that GeometryCollection ID by grabbing it from the first elements creationID.

Then we start looping through all the elements in our arrayOfGeoCollectionElements. Each one of them get's their GeoJSON info from their layer by using retrieveExistingGeoJSONFromLeaflet.

Next we build the inner Geometry Collection Structure which isn't the same structure as a GeoJSON Feature as it has less detail. It's information is filled from the information from the geoJSON we retrieved from the retrieve function. 

Once all the data has been assigned from each loop we can return a finished GeoJSON Geometry Collection.


### comparePoints

Sometimes you need to compare two points to see if they match. That's what this does. 

```

    comparePoints: function ( originalPoint, currentPoint){
        let match = false;
        
        if ( JSON.stringify(originalPoint.coordinates) === JSON.stringify(currentPoint.geometry.coordinates)){
            match = true
            
        }
        return match
    },

```

Seriously, if the two points match, they match and return true.

### checkForMatchingGeometryCollectionIDsAndHour

Similar, except matching two sets of values, both ID AND hour. Woah.

```
   checkForMatchingGeometryCollectionIDsAndHour: function ( arrayOfGeoCollectionElementsElement, geoJSONFromLeaflet ){
        let match = false
        //console.log("array ID is: ", arrayOfGeoCollectionElementsElement.id, "and geoJSON id is: ", geoJSONFromLeaflet.options.creationID)
        //console.log("array hour is: ", arrayOfGeoCollectionElementsElement.hour, " and geoJSON hour is: ", geoJSONFromLeaflet.options.hour)

        if (arrayOfGeoCollectionElementsElement.id == geoJSONFromLeaflet.options.creationID && arrayOfGeoCollectionElementsElement.hour == geoJSONFromLeaflet.options.hour){
            match = true;
            //(console.log("Match!"))
        }
        return match
    },

```



### createJSONGeometryCollectionObject

This creates the shell to hold all the GeometryCollection Layers in one place.


```
    createJSONGeometryCollectionObject: function  ( geoJSONFromLeaflet){
        let jsonArrayElements = '{ "id": "", "hour": "", "arrayOfGeoCollectionElements": [] }'
        jsonArrayElements = JSON.parse(jsonArrayElements)
        jsonArrayElements.id = geoJSONFromLeaflet.options.creationID
        jsonArrayElements.hour = geoJSONFromLeaflet.options.hour
        jsonArrayElements.arrayOfGeoCollectionElements.push(geoJSONFromLeaflet)

        return jsonArrayElements
    },
```

This function just creates a shell to hold Geometry Collection Layers that are from the same Geometry Collection and place inside that shell the first shell beloning to this Geometry Collection. These layers are not GeoJSON yet, they're just leaflet layer data being stored together to eventually be reconstructed.
 


### retrieveExistingGeoJSONFromLeaflet

This function is ultimately the place all those layers we know were GeoJSON come to get translated into GeoJSON objects. It has two different tracks depending on if the incomming information was from a Geometry Collection or not, and then inside each track are individual switches for each GeoJSON Feature Type.

The reason this section is so wide is that the GeoJSON is created by passing relevant data to SMK.UTIL.GeoJSONcreator which first builds the object with all the information needed to build the GeoJSON, then turning it into GeoJSON by calling the .getGeoJSONObjectWithStyle() function.

Different GeoJSON types tend to have different needs when being build, and you can see the difference depending which type of GeoJSON has more null values. In general Points and MultiPoints tend to need more information than anything else to handle correctly.

Anyways, the code:
```

// retrieves actual json data from the information leaflet has in smk.$viewer.map._layers and returns a GeoJSON object
    retrieveExistingGeoJSONFromLeaflet: function ( geoJSONFromLeaflet ){
        let rebuiltGeoJSON = null;
        let geoJSONObject = null;
        let toolTipInfo = null;

        if (typeof geoJSONFromLeaflet._tooltip != "undefined" && geoJSONFromLeaflet._tooltip != null){
            toolTipInfo = geoJSONFromLeaflet._tooltip._content;
        }
        
        //console.log("The passed in object is: ", geoJSONFromLeaflet )
        //console.log("The styling for this object is: ", geoJSONFromLeaflet.options.style);
        //console.log("The co-ords for imported geoJson layers is: ", geoJSONFromLeaflet._latlngs);
        // if the object we're coming from is a GeometryCollection we want to base the switch on it's subtype rather than original type
        if ( geoJSONFromLeaflet.options.originalGeoJSONType == "GeometryCollection"){
            switch(geoJSONFromLeaflet.options.geoCollectionSubType) {
                case "Point":
                    geoJSONObject = new SMK.UTIL.GeoJSONcreator("Feature", "Point", this.convertLeafletLatLngToGeoJSONPointAndMultiPoints(geoJSONFromLeaflet._latlng, "Point"), "Point", toolTipInfo, geoJSONFromLeaflet.options.style, null, geoJSONFromLeaflet.options.featureCollectionTime, null,  geoJSONFromLeaflet.options.creationID, geoJSONFromLeaflet.options.geoCollectionHour)
                    rebuiltGeoJSON = geoJSONObject.getGeoJSONObjectWithStyle();
                    break;
                case "LineString":
                    geoJSONObject = new SMK.UTIL.GeoJSONcreator("Feature", "LineString", this.convertLeafletLatLngArrayToGeoJSONStandard(geoJSONFromLeaflet._latlngs), "LineString", toolTipInfo, geoJSONFromLeaflet.options.style, null, geoJSONFromLeaflet.options.featureCollectionTime, null, null, null)
                    rebuiltGeoJSON = geoJSONObject.getGeoJSONObjectWithStyle();
                    break;
                case "Polygon":
                    geoJSONObject = new SMK.UTIL.GeoJSONcreator("Feature", "Polygon", this.convertLeafletLatLngArrayToGeoJSONStandardForPolygons(geoJSONFromLeaflet._latlngs), "Polygon", toolTipInfo, geoJSONFromLeaflet.options.style, null, geoJSONFromLeaflet.options.featureCollectionTime, null, null, null)
                    rebuiltGeoJSON = geoJSONObject.getGeoJSONObjectWithStyle();
                    break;
                case "MultiPoint":
                    geoJSONObject = new SMK.UTIL.GeoJSONcreator("Feature", "MultiPoint", this.convertLeafletLatLngToGeoJSONPointAndMultiPoints(geoJSONFromLeaflet._latlng, "MultiPoint"), "MultiPoint", toolTipInfo, geoJSONFromLeaflet.options.style, null, geoJSONFromLeaflet.options.featureCollectionTime, geoJSONFromLeaflet.options.id, geoJSONFromLeaflet.options.creationID, geoJSONFromLeaflet.options.geoCollectionHour)
                    rebuiltGeoJSON = geoJSONObject.getGeoJSONObjectWithStyle();
                    break;
                case "MultiLineString":
                    geoJSONObject = new SMK.UTIL.GeoJSONcreator("Feature", "MultiLineString", this.convertLatLngArrayToGeoJSONStandardForMultiLineStrings(geoJSONFromLeaflet._latlngs), "MultiLineString", toolTipInfo, geoJSONFromLeaflet.options.style, null, geoJSONFromLeaflet.options.featureCollectionTime, null, null, null)
                    rebuiltGeoJSON = geoJSONObject.getGeoJSONObjectWithStyle();
                    break;
                case "MultiPolygon":
                    geoJSONObject = new SMK.UTIL.GeoJSONcreator("Feature", "MultiPolygon", this.convertLatLngArrayToGeoJSONStandardForMultiPolygons(geoJSONFromLeaflet._latlngs), "MultiPolygon", toolTipInfo, geoJSONFromLeaflet.options.style, null, geoJSONFromLeaflet.options.featureCollectionTime, null, null, null)
                    rebuiltGeoJSON = geoJSONObject.getGeoJSONObjectWithStyle();
                    break;
                default:
                    console.log("Not one of the defaults")  
            }
        } else {
            switch(geoJSONFromLeaflet.options.originalGeoJSONType) {
                case "Point":
                    geoJSONObject = new SMK.UTIL.GeoJSONcreator("Feature", "Point", this.convertLeafletLatLngToGeoJSONPointAndMultiPoints(geoJSONFromLeaflet._latlng, "Point"), "Point", toolTipInfo, geoJSONFromLeaflet.options.style, null, geoJSONFromLeaflet.options.featureCollectionTime, null, geoJSONFromLeaflet.options.creationID, geoJSONFromLeaflet.options.geoCollectionHour)
                    rebuiltGeoJSON = geoJSONObject.getGeoJSONObjectWithStyle();
                    break;
                case "LineString":
                    geoJSONObject = new SMK.UTIL.GeoJSONcreator("Feature", "LineString", this.convertLeafletLatLngArrayToGeoJSONStandard(geoJSONFromLeaflet._latlngs), "LineString", toolTipInfo, geoJSONFromLeaflet.options.style, null, geoJSONFromLeaflet.options.featureCollectionTime, null, null, null)
                    rebuiltGeoJSON = geoJSONObject.getGeoJSONObjectWithStyle();
                    break;
                case "Polygon":
                    geoJSONObject = new SMK.UTIL.GeoJSONcreator("Feature", "Polygon", this.convertLeafletLatLngArrayToGeoJSONStandardForPolygons(geoJSONFromLeaflet._latlngs), "Polygon", toolTipInfo, geoJSONFromLeaflet.options.style, null, geoJSONFromLeaflet.options.featureCollectionTime, null, null, null)
                    rebuiltGeoJSON = geoJSONObject.getGeoJSONObjectWithStyle();
                    break;
                case "MultiPoint":
                    geoJSONObject = new SMK.UTIL.GeoJSONcreator("Feature", "MultiPoint", this.convertLeafletLatLngToGeoJSONPointAndMultiPoints(geoJSONFromLeaflet._latlng ,"MultiPoint"), "MultiPoint", toolTipInfo, geoJSONFromLeaflet.options.style, null, geoJSONFromLeaflet.options.featureCollectionTime, geoJSONFromLeaflet.options.id, geoJSONFromLeaflet.options.creationID, geoJSONFromLeaflet.options.geoCollectionHour)
                    rebuiltGeoJSON = geoJSONObject.getGeoJSONObjectWithStyle();
                    break;
                case "MultiLineString":
                    geoJSONObject = new SMK.UTIL.GeoJSONcreator("Feature", "MultiLineString", this.convertLatLngArrayToGeoJSONStandardForMultiLineStrings(geoJSONFromLeaflet._latlngs), "MultiLineString", toolTipInfo, geoJSONFromLeaflet.options.style, null, geoJSONFromLeaflet.options.featureCollectionTime, null, null, null)
                    rebuiltGeoJSON = geoJSONObject.getGeoJSONObjectWithStyle();
                    break;
                case "MultiPolygon":
                    geoJSONObject = new SMK.UTIL.GeoJSONcreator("Feature", "MultiPolygon", this.convertLatLngArrayToGeoJSONStandardForMultiPolygons(geoJSONFromLeaflet._latlngs), "MultiPolygon", toolTipInfo, geoJSONFromLeaflet.options.style, null, geoJSONFromLeaflet.options.featureCollectionTime, null, null, null)
                    rebuiltGeoJSON = geoJSONObject.getGeoJSONObjectWithStyle();
                    break;
                default:
                    console.log("Not one of the defaults")  
            }
        }
        return rebuiltGeoJSON
    },

```


So the first thing we do, is see if we have any tooltip information, because if we do we want to save that as toolTipInfo, so the GeoJSON can be created with that content information later. 

The difference between Geometry Collections and regular GeoJSON is largely just where you're looking for the layer infomation.

For any given case, there will be multiple values being passed into the GeoJSONCreator. If you need more details on what those do the individual vlaues are covered on the section on the GeoJSONCreator.

All of them need a function to convert their Latitude and Longitude as Leaflet tends to reverse the order of Latitude and Longitude compared to other sources like GeoJSON.


### convertLeafletLatLngArrayToGeoJSONStandardForPolygons

So we're nearly at the end here, but there are many types of Latitude Longitude conversion to handle before we get there. This is one of them, and generally the point is just to reverse the order, but as sometimes the lat/lng's are relatively deep inside the object they can be tricky to get to.

```

       //leaflet does lat, then lng, everything else is lng then lat
    // for multiple points
    convertLeafletLatLngArrayToGeoJSONStandardForPolygons: function ( latlngs ) {
        
        let holdingArray = [];
        let firstPoint = null;
        
        //for points that don't have an array of latlngs and just have one
        
        // in this case there are multiple to look for

        for (let outerArr in latlngs){
            let convertedLNGLATS = [];
            for (let latlng in latlngs[outerArr]){
                let convertedLNGLAT = [];
                convertedLNGLAT.push(latlngs[outerArr][latlng].lng);
                convertedLNGLAT.push(latlngs[outerArr][latlng].lat);
                convertedLNGLATS.push(convertedLNGLAT);
                // need to handle storage of the first geometry point so we don't forget it becuase leaflet likes to ignore the extra point
                if ( latlng == 0){      
                    firstPoint = convertedLNGLAT;
                }
                 //then if we're done the loop need to add that last element back on before we move on
                 if ( latlng == (latlngs[outerArr].length - 1) ){
                            
                    convertedLNGLATS.push(firstPoint);
                    firstPoint = null
                }

            }
            
            holdingArray.push(convertedLNGLATS)
        }

        return holdingArray;
    
    },

```

For Polygons their coordinates array is essentially an outer array, then one or more inner array(s) which is/are holding all the arrays of co-ordinates. 

So here we need to loop into the outer array  because we'll need to convert both sets of points eventually. Once inside the inner array we need to iterate through all the co-ordinate values. For each set of co-ordinates we need to reverse there lat/lng by essentially pushing them into the convertedLNGLAT array in the order Longitude latitude which is the opposite of how leaflet was storing them. 

Now as that's only one of the sets of polygons it's possible and there could be more, our converetedLNGLAT, is pushed into an array of convertedLNGLATS which accounts for the possibility of there being two inner sets of co-ordinates.

In addition, in GeoJSON the first co-ordinate of a Polygon is also the last value in a Polygon so that first point needs to be saved, so when we get to the end of the loop it can be added on.

Once all of these conversions are finished we can add the convertedLNGLATS array to the holdingArray which is essntially wrapping it in an outer array, and then returning it.


### convertLatLngArrayToGeoJSONStandardForMultiLineStrings

More Latitude Longitude conversion! In this case for MultiLineStrings.


```
     //converted for and multi line strings
     convertLatLngArrayToGeoJSONStandardForMultiLineStrings: function ( latlngs ) {
        
        let outerArray = [];
        
        // in this case there are multiple to look for
        for (let collectionOfCoords in latlngs){
            let convertedLNGLATS = [];
            for ( let latlng in latlngs[collectionOfCoords]) {
                let convertedLNGLAT = [];
                convertedLNGLAT.push(latlngs[collectionOfCoords][latlng].lng);
                convertedLNGLAT.push(latlngs[collectionOfCoords][latlng].lat);
                convertedLNGLATS.push(convertedLNGLAT);
            }
        outerArray.push(convertedLNGLATS);
        }
        return outerArray;
    },

```

As per the previous entry we need an outerArray, we need to dig into the latitude and longitude and push them to the convertedLNGLAT array in the opposite order they were stored by leaflet, then push that smaller array into the convertedLNGLATS array, then finally push that into the outerArray all to preserve the correct nesting order.


### convertLatLngArrayToGeoJSONStandardForMultiPolygons

More conversion, this one is very simliar to the conversion for Polygons except as expected since MultiPolygons can have multiple Polygons there needs to be one more array layer to keep the Polygons seperate.


```
         //converted for and multi line polygons
        convertLatLngArrayToGeoJSONStandardForMultiPolygons: function ( latlngs ) {

        let finalArray = []
        let firstPoint = null
        
        for ( let outerArrayElements in latlngs){
            let outerArray = []
            for (let middleArrayElements in latlngs[outerArrayElements]){
                let middleArray = [];
                for ( let latlng in latlngs[outerArrayElements][middleArrayElements]) {

                    
                    let convertedLNGLAT = [];
                    convertedLNGLAT.push(latlngs[outerArrayElements][middleArrayElements][latlng].lng);
                    convertedLNGLAT.push(latlngs[outerArrayElements][middleArrayElements][latlng].lat);
                    // need to handle storage of the first geometry point so we don't forget it becuase leaflet likes to ignore the extra point
                    if ( latlng == 0){
                        
                        firstPoint = convertedLNGLAT;
                        
                    }

                    middleArray.push(convertedLNGLAT);
                    //then if we're done the loop need to add that last element back on before we move on
                    if ( latlng == (latlngs[outerArrayElements][middleArrayElements].length - 1) ){
                        
                        middleArray.push(firstPoint);
                        firstPoint = null
                    }

                }
                outerArray.push(middleArray)
            }
            finalArray.push(outerArray)
        }
        return finalArray;
    },

```

So the latlng object has three main layers to get through, the outerArrayElements, the middleArray Elements, and finally the layer with the coordinate object that only contains a Latitude and Longitude.

As you iterate down the layers you eventually get to the the lat/lng you're looking to switch and do so by the usual method of push the second element into the first element in the convertedLNGLAT array, and then the first into the second thus reversing it.

Because it's a Polygon we need to save the firstPoint to add it to the end of the middleArray as the last point. Then as we had out we push arrays into arrays to return the final nested version.


### convertLeafletDrawingToGeoJSON

Ah, finally something that isn't just a Latitude Longitude reversal. (Granted I think there are still one or two more after this.)

This is a relatively simple function that converts our layers that were not originally GeoJSON and were instead created as leaflet layers and turns them into GeoJSON so they can be easily parsed when loaded by session import or sent to another system.

```

    convertLeafletDrawingToGeoJSON: function  (leafletDrawingObject ){

        
        let geoJSON = null;
        let geoJSONObject = null;

        console.log("the drawing object is: ", leafletDrawingObject)

        switch (leafletDrawingObject.type){
            case "circle":
                geoJSONObject = new SMK.UTIL.GeoJSONcreator("Feature", "Point", this.convertLeafletLatLngToGeoJSONStandard(leafletDrawingObject), leafletDrawingObject.type, leafletDrawingObject.content, null, leafletDrawingObject.radius, null, null, null);
                geoJSON = geoJSONObject.getGeoJSONObjectWithStyle();
                break;
            case "line":
                geoJSONObject = new SMK.UTIL.GeoJSONcreator("Feature", "LineString", this.convertLeafletLatLngArrayToGeoJSONStandard(leafletDrawingObject.latlngs), leafletDrawingObject.type, leafletDrawingObject.content, null, null, null, null, null);
                geoJSON = geoJSONObject.getGeoJSONObjectWithStyle();
                break;
            case "polygon":
                geoJSONObject = new SMK.UTIL.GeoJSONcreator("Feature", "Polygon", this.convertLeafletLatLngArrayToGeoJSONStandard(leafletDrawingObject.latlngs[0]), leafletDrawingObject.type, leafletDrawingObject.content, null, null, null, null, null);
                geoJSON = geoJSONObject.getGeoJSONObjectWithStyle();
                break;
            case "marker":
                geoJSONObject = new SMK.UTIL.GeoJSONcreator("Feature", "Point", this.convertLeafletLatLngToGeoJSONStandard(leafletDrawingObject), leafletDrawingObject.type, leafletDrawingObject.content, null, null, null, null, null);
                geoJSON = geoJSONObject.getGeoJSONObjectWithStyle();
                break;
            default:
                return null
        }

        return geoJSON;

    },
```

This function works by checking the leafletDrawingObject's type, then running SMK.UTIL.GeoJSONcreator which takes the relevant information and then turning that into GeoJSON via the getGeoJSONObjectWithStyle function. Then returning GeoJSON.

If you need more information on the GeoJSONcreator class this page has an entry on it.


### convertLeafletLatLngArrayToGeoJSONStandard

For a standard function this didn't get used as often as I was hoping, seems like almost every type needed it's own version. This is designed to work on reversing the standard latlngs by finding the longitude and pushing it into the ConvertedLNGLAT arrays first slot, then the latitude into the second spot their by reversing their order.

```

    //leaflet does lat, then lng, everything else is lng then lat
    // for multiple points
    convertLeafletLatLngArrayToGeoJSONStandard: function ( latlngs ) {
        let convertedLNGLATS = [];
        
        //for points that don't have an array of latlngs and just have one
        
        // in this case there are multiple to look for
        for (let latlng in latlngs){
            let convertedLNGLAT = [];
            convertedLNGLAT.push(latlngs[latlng].lng);
            convertedLNGLAT.push(latlngs[latlng].lat);
            convertedLNGLATS.push(convertedLNGLAT);
            
        }
        return convertedLNGLATS;
    
    },

```

### convertLeafletLatLngToGeoJSONStandard

Same as above but for objects with only a single latitude and longitude.

```
    //leaflet does lat, then lng, everything else is lng then lat
    //for a single point
    convertLeafletLatLngToGeoJSONStandard: function ( latlng ) {
        let convertedLNGLATS = [];
        
        //for points that don't have an array of latlngs and just have one
        
        convertedLNGLATS.push(latlng.latlng.lng);
        convertedLNGLATS.push(latlng.latlng.lat);

        return convertedLNGLATS;
    },

```


### convertLeafletLatLngToGeoJSONPointAndMultiPoints

Very similar to the above but has some slight differences depending on if point or multi point. Well mostly just if multipoint because they need an outer array to keep them seperate from the other points.


```
    //leaflet does lat, then lng, everything else is lng then lat
    //for a single point
    convertLeafletLatLngToGeoJSONPointAndMultiPoints: function ( latlng, type ) {
        let convertedLNGLATS = [];
        if (type == "Point") {
        
        
        //for points that don't have an array of latlngs and just have one
        
        convertedLNGLATS.push(latlng.lng);
        convertedLNGLATS.push(latlng.lat);

        } else if (type == "MultiPoint"){
        
        //for points that don't have an array of latlngs and just have one
        
        convertedLNGLATS.push(latlng.lng);
        convertedLNGLATS.push(latlng.lat);
        let outerArray = []
        outerArray.push(convertedLNGLATS)
        return outerArray
        }

        return convertedLNGLATS;
    },
```

So if it's a point it's handled identically to the previous function. If it's a Multi Point it's handled the same as the previous function, but then we create an array to nest it inside of.


### getLeaftletDrawing

This function differentiates between the different types of smk drawings that are possible. Returning a drawing object with the relevant information attached.

```
    getLeaftletDrawing: function (drawing, smk) {

         // handle the export of circles created in leaflet here
        if (smk.$viewer.map._layers[drawing]._mRadius && smk.$viewer.map._layers[drawing]._latlng  ) {
            ////console.log("_mRadius exists and is: ", smk.$viewer.map._layers[drawing]._mRadius)
            

            let radius = smk.$viewer.map._layers[drawing]._mRadius;
            ////console.log(radius)
            ////console.log("_latling exists and is: ", smk.$viewer.map._layers[drawing]._latlng)
            let latlng = smk.$viewer.map._layers[drawing]._latlng;
            //checking for _content which would be there if a tooltip had occured
            let content = this.checkForContent( smk.$viewer.map._layers[drawing] );
            let circleObj = { type: "circle", latlng, radius, content};

            return circleObj;

        // handle support for lines and polygons
        } else if (smk.$viewer.map._layers[drawing]._latlngs && smk.$viewer.map._layers[drawing]._path ) {
            if ( smk.$viewer.map._layers[drawing]._path.attributes[6].nodeValue == "none") {
                // handle retriveing the latlangs needed for making a line, and give it the type of "line"
                ////console.log("This is a line!")
                ////console.log("_latlngs exists and is: ", smk.$viewer.map._layers[drawing]._latlngs)
                let latlngs = smk.$viewer.map._layers[drawing]._latlngs;
                //checking for _content which would be there if a tooltip had occured
                let content = this.checkForContent( smk.$viewer.map._layers[drawing] );
                
                let lineObj = { type: "line", latlngs, content };
                return lineObj;

                
            } else { //if nodeValue is not "none" then it's a polygon
                ////console.log("This is a polygon")
                ////console.log("_latlngs exists and is: ", smk.$viewer.map._layers[drawing]._latlngs)
                let latlngs = smk.$viewer.map._layers[drawing]._latlngs;
                //checking for _content which would be there if a tooltip had occured
                let content = this.checkForContent( smk.$viewer.map._layers[drawing] );
                
                
                let polygonObj = { type: "polygon", latlngs, content};
                return polygonObj;
                
            }
          
            // handle exporting of markers
        } else if (smk.$viewer.map._layers[drawing]._icon && smk.$viewer.map._layers[drawing]._latlng && smk.$viewer.map._layers[drawing]._shadow  ) {
            let latlng = smk.$viewer.map._layers[drawing]._latlng;
            //checking for _content which would be there if a tooltip had occured
            let content = this.checkForContent( smk.$viewer.map._layers[drawing] );
            let markerObj = { type: "marker", latlng, content  };
            return markerObj;
            

        }

    },

```

The criteria used to differentiate between leaflet drawings can see arcane at times, but often these are the few features or properties that are always different beween the types. For example, only circles hae an _mRadius property so if it has that, we know it's a circle. (they also only have a single _latlng representing their center point).

Once we know we have a circle we just need to grab the data we'll need for the object like it's radius, latitude and longitude, and any content that may be attached. Content being text content that is added to the object after creation.

Lines and polygons always have ._latlngs (note the s on the end) and ._path value, but they have a simlar value assignment. If it wasn't a line then it was a Polygon.

Finally markers have a _latlng like circles, but they also have a _shadow property to differentiate them. The assignment is the same as the others however.


Okay, that's all the functions relevant to session export. Hope this was helpful.
