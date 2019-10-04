# Print Tool

The print tool adds simple printing functionality to SMK.

## Brief Overview

The print tool makes use of a Leaflet Print library called [Leaflet Browser Print](https://github.com/Igor-Vladyka/leaflet.browser.print). It offers some simple printing solutions by automatically picking up non-arcGIS layers on the map. And then calling browser print after adjusting the printing image.

We've also provided straight window.print functionality to cover corner cases while Print is being improved.



## Adding the Print Tool to your Map-Config.json file
```
    {
      "type": "print",
      "enabled": true,
      "order": 7,
      "position": "list-menu",
      "icon": "print",
      "title": "Print"
    },
```
To add the Print Tool to your Map-Config.json file, navigate to the tools section. (Probably control-f for '"tools": [' minus single quotes. Once you find it, insert it between any two tools.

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
      "type": "print",
      "enabled": true,
      "order": 7,
      "position": "list-menu",
      "icon": "print",
      "title": "Print"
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

## Print Overview

The Print Tool is one of the simplest Forest Health Tools that operates by opening an HTML panel with four different button options inside it. Each of the four buttons calls a different function or a different call to a Library object.

The print tool imports the leaflet browser print library to handle printing for three of it’s four buttons, and ultimately calls browser.print() for the last button because the Print Tool has yet to configure the leaflet browser print library to recognize WMS layers.

The Print Tool has three main functions and some code that runs on the panel being opened:


 
## print
```
       print: function  ( event ) {
            let id = event.srcElement.id;
            let map = SMK.MAP[1].$viewer.currentBasemap[0]._map;
            let modeToUse;
           
            switch(id) {
                case "auto":
                    modeToUse = L.control.browserPrint.mode.auto();
                    map.printControl.print(modeToUse);
                    break;
                case "landscape":
                    modeToUse = L.control.browserPrint.mode.landscape();
                    map.printControl.print(modeToUse);
                    break;
                case "portrait":
                    modeToUse = L.control.browserPrint.mode.portrait();
                    map.printControl.print(modeToUse);
                    break;
                case "defaultPrint":
                    preparePrint();
                    break;
                default:
                    console.log("These are buttons, do I really need a default case? May as well.");
              } 
        }
```
This function receives an event from the panel-print.html page which looks like:
```
    <div>
        <ul>
            <li class="printListItem"><button v-on:click="print"  id="auto" class="printtoolButton ">Print Auto</button></li>
            <li class="printListItem"><button v-on:click="print"  id="landscape" class="printtoolButton ">Landscape Print</button></li>
            <li class="printListItem"><button v-on:click="print"  id="portrait" class="printtoolButton ">Portrait Print</button></li>
            <li class="printListItem"><button v-on:click="print"  id="defaultPrint" class="printtoolButton ">Browser Print for WMS Layers</button></li>
        </ul>
    </div>
```

We're receiving the id from the event to use for our switch statement, and then getting our current map the SMK object. Inside the switch statement we're getting the mode of printing from browser print for the first three options and then immediately printing.

In the "defaultPrint" case we're instead calling "preparePrint()"


## preparePrint()
```
    function preparePrint(){
        
        let mainSmkElement = document.getElementById("smk-map-frame");

        // closing the expande element so it's not in the way for printing
        let smkOverlayElements = mainSmkElement.getElementsByClassName("smk-overlay");
        for (let element in smkOverlayElements){
            if (!isNaN(element)){
                let toolBarElements = smkOverlayElements[element].getElementsByClassName("smk-toolbar");
                   let classElements = toolBarElements[0].getElementsByClassName("smk-tool smk-tool smk-print-tool smk-tool-active smk-tool-enabled");
                   classElements[0].childNodes[0].click();
                   break;
            }
        }
        setTimeout(function(){
            printCheck();
        }, 500);
    }
```

preparePrint's purpose is to call printCheck, but before that it's goal is to close Print Panel so it's not in the way of the eventual call to window.print().

It does this by getting the mainSmkElement, finding the smk-overlay, looping through the smkOverlayElements until it gets to the smk-toolbar. From there it selects the print-tool by element class name and clicks on it. Then it calls set timeout to give the click function enough time to resolve before calling printCheck();





## printCheck()

```
    function printCheck(){
        let mainSmkElement = document.getElementById("smk-map-frame");
        let isElasticPanelExpanded = true;
        // making sure the element is closed so we can print
        let smkOverlayElements = mainSmkElement.getElementsByClassName("smk-overlay");
        for (let element in smkOverlayElements){
            if (!isNaN(element)){
                let toolBarElements = smkOverlayElements[element].getElementsByClassName("smk-sidepanel smk-expanded");
                if (toolBarElements.length == 0){
                    isElasticPanelExpanded = false;
                    break; 
                }
            }
        }
        if (!isElasticPanelExpanded){
            window.print();
        }
    }
```


Print check is similar to the below function, except it's reason to dig through elements is to make sure the side panel is closed before calling window.print().

It does this by getting the smk-map-frame, then getting the smk-overlay, then digging through the elements of the overlay looking for the smk-sidepanel, then if it's closed by checking toolBarElements.length being equal to 0. At the end, if the panel was closed we call window.print.



And then the code that runs on the panel being opened.

```
   PrintTool.prototype.afterInitialize.push( function ( smk ) {
        var self = this
        
        smk.on( this.id, {
            'activate': function () {

            
            if (pressed == false) {
                
            let map = SMK.MAP[1].$viewer.currentBasemap[0]._map;
            L.control.browserPrint(
                {
                    title: 'Forest Health',
                    closePopupsOnPrint: false,
                    printModes: [
                        L.control.browserPrint.mode.landscape("TABLOID VIEW", "tabloid"),
                        "Portrait",
                        L.control.browserPrint.mode.auto("Automatico", "B4"),
                        L.control.browserPrint.mode.custom("Séléctionnez la zone", "B5")
                    ],
                    manualMode: false
                }).addTo(map);

            pressed = true
            }


            if ( !self.enabled ) return
        
            self.active = !self.active

            }
        } )

    } )
```

For the most part this just handles the page being toggled open and closed, hence calling var self = this and then later the whole if (!self.enabled) return self.active = !self.active.

The important part is that if pressed (a global variable set to false to start) is equal to false then we set up the browser print object and attach it to our SMK object. This is what allows us to call browser print elsewhere. There is also some customization of which each print mode means when it's called under printModes the definitions of which can be found on the leaflet browser print github page. closePopupsOnPrint is set to false because we want to see our labels when printing the page.

Finally pressed is set to true so this only happens one time.



