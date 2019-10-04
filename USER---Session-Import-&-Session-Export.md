## Session Import & Session Export

Session Import  ![Session Import](https://raw.githubusercontent.com/CEBergin/smk-client/master/images/smk-wiki-images/ForestHealthSMKImages/materialDesignIcons/input-24px.svg?sanitize=true) and Session Export  ![Session Export](https://raw.githubusercontent.com/CEBergin/smk-client/master/images/smk-wiki-images/ForestHealthSMKImages/materialDesignIcons/backup-24px.svg?sanitize=true) while separate buttons are essentially two halves of the same whole. The file that Session Export creates is the same file that Session Import is looking for you to give it. They’re both just single buttons on the toolbar, side by side.


The Session Import&Export buttons are located on the menu bar in the upper left corner of the screen. If they are not here but instead a     icon is instead, then please click it instead as that will open a dropdown menu. The dropdown menu will then contain the two icons. Clicking on either icon will start their respective processes.


### Session Export

Session Export once clicked asks you to save a file named **Map-Config.json**. This is the file that captures your session as it is at that moment including all layers imported via Layer Import and Session Import. It also includes any GeoJSON you may have imported, as well as any drawings made using the leaflet drawing tools. Any labels attached to the map are saved to this file as well. The status of your map is also saved including the map’s current base map, where the map is centered, and which layers are visible.

In summation, Session Export saves the entire map’s state as a session file called Map-Config.json.

### Session Import

Session Import once clicked will have you browse your computer. Navigate to wherever you’ve saved the Map-Config.json file you’d like to add to your session and open it.

Session Import will add to your session, not overwrite it. You will not lose any saved Layers, GeoJSON, Drawings or Labels. The open layers will change to whatever layers were open when the session file creators made it, as well as move your viewpoint to where the viewpoint was specified in the session file. 

Essentially, everything from the session file will be copied to your map, so your map will be the same as the session file creator’s map plus everything you had on your map.
