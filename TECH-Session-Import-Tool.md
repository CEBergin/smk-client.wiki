# Session Import

Session Import allows you to import map-config.json files into your map.  

## Brief Overview

Session Import, or rather tool-sessionimport.js is the starting point for the process where a user can select a map-config.json file. Once selected this will cause the system to add that data to the currently running configuration. While you could create your own map-config.json, or obtain it elsewhere, the most likely place to have obtained one is the Session Export tool.

The Session Import tool works by copying the current map data into a map-config.json file, then merging our existing layer and tool data with the layer and tool data of the incoming file. We also store our drawings and GeoJSON separately.

Then pass that merged SMK file into rebuildSMKMAP which is a utility file which essentially destroys the map and rebuilds it with the map-config file that was passed to it. This is not a full re-initialization however so it's mostly a quick flash. Then all the drawings from the original map are added in. Finally the view is set to where the imported file was looking.

## Adding the Session Import Tool to your Map-Config.json file
```
    {
      "type": "sessionimport",
      "enabled": true,
      "order": 8,
      "position": "list-menu",
      "icon": "input",
      "title": "Session Import"
    },
```
To add the Session Import Tool to your Map-Config.json file, navigate to the tools section. (Probably control-f for '"tools": [' minus single quotes. Once you find it, insert it between any two tools.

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
      "type": "sessionimport",
      "enabled": true,
      "order": 8,
      "position": "list-menu",
      "icon": "input",
      "title": "Session Import"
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
