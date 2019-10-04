# Label

The label tool provides functionality for labeling your GeoJSON or Leaftlet drawings on the map.

## Brief Overview

The label tool works by looping through all the layers on the map, check if a layer is either GeoJSON or a Leaflet Drawing. When a file is imported to the map, it's labels are created as a temporary measure, then when the Label Tool is opened it deletes those labels and recreates them, that way it has the ID's it needs to edit or remove them.

Once the Label Menu is open, a text entry field is displayed for each layer that's from a Leaflet Drawing or GeoJSON. From there you can set or destroy labels. There is functionality to temporarily display a " Here. " label on mouseover to help users find what label relates to what GeoJSON or Leaflet Drawing.





## Adding the Label Tool to your Map-Config.json file
```
    {
      "type": "label",
      "enabled": true,
      "order": 10,
      "position": "list-menu",
      "icon": "label",
      "title": "Label"
    },
```
To add the Label Tool to your Map-Config.json file, navigate to the tools section. (Probably control-f for '"tools": [' minus single quotes. Once you find it, insert it between any two tools.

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
      "type": "label",
      "enabled": true,
      "order": 10,
      "position": "list-menu",
      "icon": "label",
      "title": "Label"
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
