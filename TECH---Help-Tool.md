# Help Tool

The help tool shows a list of tools and links to their wiki article on how to operate them.

## Brief Overview
The help tool is used to display information about the tools native to SMK. While most of the tools are default tools and therefore will link to the SMK wiki User Manual page on them, it is also designed to be a space to get information on Custom Tools.

If you have a custom tool that you've added, you can provide a custom description inside the panel-help.html page. 


## Adding the Help Tool to your Map-Config.json file
```
    {
      "type": "help",
      "enabled": true,
      "order": 12,
      "position": "list-menu",
      "icon": "help_outline",
      "title": "Help Menu"
    },
```
To add the Help Tool to your Map-Config.json file, navigate to the tools section. (Probably control-f for '"tools": [' minus single quotes. Once you find it, insert it between any two tools.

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
      "type": "help",
      "enabled": true,
      "order": 12,
      "position": "list-menu",
      "icon": "help_outline",
      "title": "Help Menu"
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