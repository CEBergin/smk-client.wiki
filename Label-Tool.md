#Label

The label tool provides functionality for labeling your GeoJSON or leaftlet drawings on the map.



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

