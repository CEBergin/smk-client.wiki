Print
The Print Tool is one of the simplest Forest Health Tools that operates by opening an HTML panel with four different button options inside it. Each of the four buttons calls a different function or a different call to a Library object.

The print tool imports the leaflet browser print library to handle printing for three of it’s four buttons, and ultimately calls browser.print() for the last button because the Print Tool has yet to configure the leaflet browser print library to recognize WMS layers.

The Print Tool has three main functions and some code that runs on the panel being opened:


 
The Main print function inside Vue methods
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
This function recieves an event from the panel-print.html page which looks like:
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



printCheck()



preparePrint()


And then the code that runs on the panel being opened.
