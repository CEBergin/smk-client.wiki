# Layer Import

The Layer Import Tool is one the more powerful tools in SMK. It allows you to import GeoJSON, WMS, and arcGIS files directly into SMK. arcGIS currently has a hardcoded location where it fetches layers from, but WMS is any WMS service that exists.

## Adding the Layer Import Tool to your Map-Config.json file
```
    {
      "type": "layerimport",
      "enabled": true,
      "order": 11,
      "position": "list-menu",
      "icon": "landscape",
      "title": "Layer Import"
    },
```
To add the Layer Import Tool to your Map-Config.json file, navigate to the tools section. (Probably control-f for '"tools": [' minus single quotes. Once you find it, insert it between any two tools.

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
      "type": "layerimport",
      "enabled": true,
      "order": 11,
      "position": "list-menu",
      "icon": "landscape",
      "title": "Layer Import"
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
