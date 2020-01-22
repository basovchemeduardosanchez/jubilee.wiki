The [V2 Shopping List](https://docs.google.com/spreadsheets/d/1pRzBQxVzL9c4T9b1RrKvSjlSwJJhJ7NcbSV6iJUv0X0/edit#gid=0) assumes configuring Jubilee for 3D printing with two tool heads. Options for other parts exist, though, and they are listed here. Check back as this list grows with new upgrades.

## Frame Configuration
### Electronics Options
* Duet2 + Duex5
    * this is the default in the V2 shopping list
* Duet3 + Raspi +  2 Duet Expander Boards
    * this is not yet officially supported with a config file, but the back panel has a hole pattern to accomodate these boards.

### Bed Options
* MIC6 Aluminum Plate with embedded magnets
    * this is the default in the V2 shopping list.
* MIC6 Aluminum Plate BYOM (Bring your own magnets) style
    * This plate has pockets for magnets, but you will need to supply your own magnets
* Plain MIC6 Aluminum Plate
    * this is especially handy for non-printing applications.

### Crossbar Options
* 6mm Carbon Fiber Crossbar
    * This is the default in the V2 shopping list.
    * Light and stiff. This option is for extremely fast rapid movement and ideal for printing materials that do not require a heated chamber.
    * ~60 grams
    * Top Speed: 20000 - 30000 mm/min.
* **Coming Soon:** Aluminum Crossbar
    * a pocketed aluminum crossbar, enabling the machine to carry heavier tools and operate at higher temperatures without warping.
    * ~140 grams
    * Top Speed: 15000 - 20000 mm/min.

## Tools
### Extruder Options
* The [Default Extruder](https://github.com/machineagency/jubilee/tree/master/cads/tools/direct_drive_bondtech_groovemount_extruder) can accommodate an E3D V6 (default) or Volcano nozzle without adjusting the heights of other components.


## Planned Upgrades
* [Metal Corner Plates]
    * These corner plates are stiffer and have the added benefit of acting like heatsinks for the XY motors.
* [Aluminum Crossbar]
    * An aluminum crossbar may be slightly heavier but would also have a similar coefficient of thermal expansion as the metal MGN12 X-axis rail. As a result, heating up the inside of the chamber would not cause the crossbar to warp.
* [Hemera Extruder Tool]
* [9mm Belt Upgrade]
* [E3D Tool Plate Style Bondtech Extruder] comparable to the default extruder