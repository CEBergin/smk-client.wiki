# Session Import

Session Import, or rather tool-sessionimport.js is the starting point for the process where a user can select a map-config.json file and cause the system to add that data to the currently running configuration. While you could create your own map-config.json, or obtain it elsewhere, the most likely place to have obtained one is the Session Export tool.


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
