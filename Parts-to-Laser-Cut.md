## Kits
If you don't have laser cutter access, don't fret! All laser cut parts are now offered as kits from SeeMeCNC
* [Delrin Piece Kit](https://www.seemecnc.com/products/jubilee-laser-cut-delrin-piece-kit?_pos=5&_sid=7b3936e60&_ss=r)
* [Acrylic Back Panel](https://www.seemecnc.com/products/jubilee-back-side-panel?_pos=2&_sid=7b3936e60&_ss=r)
* [Acrylic Ethernet-Side Side Panel](https://www.seemecnc.com/products/jubilee-ethernet-side-panel?_pos=3&_sid=7b3936e60&_ss=r)
* [Acrylic 120v Plug Side Panel](https://www.seemecnc.com/products/jubilee-120v-side-panel?_pos=1&_sid=7b3936e60&_ss=r)


## Laser Cutter Hardware
### Cutting Delrin
You will need at least a 60W CO2 laser cutter to cut through 1/8th in. Delrin in a single pass. For lower power lasers, multiple passes are needed. Also ensure that your fumes are being extracted properly as cutting Delrin releases small amounts of formaldehyde.

### Cutting Acrylic
You will need at least a 40W laser cutter to cut through 1/8th in. Acrylic in a single pass. You will also need a bed that can accommodate a 24x24 piece of sheet stock.

### Notes on File Types
Two types of file versions are available:
* [offset](https://github.com/machineagency/jubilee/tree/master/fabrication_exports/laser_cut_parts/offset)
* [original](https://github.com/machineagency/jubilee/tree/master/fabrication_exports/laser_cut_parts/original)

Most laser cutters will directly trace the lines and arcs present in a DXF file. For these laser cutters, *use the offset files*. The offset files roughly account for the approximate width of the laser cutter focal point and will provide more dimensionally-accurate parts.

For the few laser cutters that perform kerf compensation, use the original files.

If you are unsure, using the offset files is probably your best bet.

## Delrin Laser-Cut Parts and Quantities
### 1/16th in. Delrin
* 2x Cinch Plate
* 2x Back Pulley Reinforcement Plate
* 2x Crossbar Pulley Reinforcement Plate
* 2x Motor Pulley Reinforcement Plate

### 3/32nd in. Delrin
* 1x Spring Slide Face 
### 1/8th in. Delrin
* 2x Compression Flexure *per tool*

## Acrylic Laser-Cut Parts and Quantities
### 1/8in (~3mm) Acrylic
* 1x electronics panel [offset](https://github.com/machineagency/jubilee/blob/master/fabrication_exports/laser_cut_parts/offset/0.125_acrylic_cuts/duet_2_electronics_back_panel.DXF) [original](https://github.com/machineagency/jubilee/blob/master/fabrication_exports/laser_cut_parts/original/0.125_acrylic_cuts/duet_2_electronics_back_panel.DXF)
* 1x Ethernet-Side Side Panel [offset](https://github.com/machineagency/jubilee/blob/master/fabrication_exports/laser_cut_parts/offset/0.125_acrylic_cuts/ethernet_side_side_panel.DXF) [original](https://github.com/machineagency/jubilee/blob/master/fabrication_exports/laser_cut_parts/original/0.125_acrylic_cuts/ethernet_side_side_panel.DXF)
* 1x 120v Plug Side Panel [offset](https://github.com/machineagency/jubilee/blob/master/fabrication_exports/laser_cut_parts/offset/0.125_acrylic_cuts/120v_side_side_panel.DXF) [original](https://github.com/machineagency/jubilee/blob/master/fabrication_exports/laser_cut_parts/original/0.125_acrylic_cuts/120v_side_side_plates.DXF)

## Sourcing Sheet Stock
Delrin can be purchased in various widths from OnlineMetals.com and Eplastics.com

### Online Metals
* [1/16 in. (1.57mm) Delrin Sheet Stock](https://www.onlinemetals.com/en/buy/plastic/0-0625-plastic-sheet-acetal-natural/pid/6759)
* [3/32nd in. (2.38mm) Delrin Sheet Stock](https://www.onlinemetals.com/en/buy/plastic/0-09375-plastic-sheet-acetal-natural/pid/6760)
* [1/8 in. (3.175mm) Delrin sheet stock](https://www.onlinemetals.com/en/buy/plastic/0-125-plastic-sheet-acetal-natural/pid/6761)

### EPlastics
* [1/16 in. (1.57mm) Delrin Sheet Stock](https://www.eplastics.com/ACTLNAT0-06012X12)
* [3/32nd in. (2.38mm) Delrin Sheet Stock](https://www.eplastics.com/ACTLNAT0-09312X12)
* [1/8 in. (3.175mm) Delrin sheet stock](https://www.eplastics.com/ACTLNAT0-12512X12)

### McMaster-Carr
McMaster-Carr also sells Delrin, but it is not packed flat and may warp in transit.
