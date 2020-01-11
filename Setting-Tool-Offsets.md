**This page is a draft and definitely not finished yet**

## Measuring Z offsets
This guide shows you how to set the tool height from the bed such that the lowest tip of the tool touches the bed at Z=0.

### Note:
Z offsets can be measured while the bed is either hot or cold, but the temperature of your bed **must be stable**. If it has recently been heated or cooled-down, wait 3 minutes for the temperature to remain stable at the setpoint before measuring the offset as the aluminum bed plate can expand vertically up to 0.1mm during this time.

## Steps
Have a look at the diagram below to get a sense of what we are measuring.

TODO DIAGRAM HERE.

The offset value is _the negative distance between tool tip and the limit switch_.

First clear any existing offsets for the tool you wish to calibrate.

    G10 Px

where _x_ is the tool index.

Lower the bed (increase Z) such that the tool will not crash into the bed when it's picked up. Then pickup the tool. If it's an extruder, heat it up to printing temperature and do a retraction (about 10mm) so it doesn't ooze. Clean any residual ooze if any emerges. Now move it to the apprximate center of the bed with

    G0 X150 Y150

To measure the Z offset, select a piece of paper. Measure it's average thickness by taking a few readings in various spots. Remember that number. Then slide it into the bed above the tool.

Manually step the Z upwards until it just barely "snags" the paper. At this point, your tool is above the bed at a value approximately equal to the thickness of the paper.

TODO: FINISH THIS PART.


In the GCode window, apply this offset now (for a sanity check). Then move the Z axis up to about 5mm. Now remove the paper. Gradually lower it to about 0.1mm to confirm that the offset was applied correctly. If it was not, reinstall the paper and try again.

## Measuring XY offsets
For extruders there are two ways of measuring tool offsets
* by [printing a Vernier scale](https://www.thingiverse.com/thing:2847643)
* using a usb microscope

This page discusses the usb microscope method as it is more generalizeable across tools.
### Measuring and Setting Offsets with a USB Microscope

USB Microscopes are now fairly cheap. We use [this microscope](https://www.amazon.com/Jiusion-Magnification-Endoscope-Microscope-Compatible/dp/B06WD843ZM/ref=sxin_0_ac_d_pm?ac_md=1-0-VW5kZXIgJDI1-ac_d_pm&keywords=usb+microscope&pd_rd_i=B06WD843ZM&pd_rd_r=1811b325-b820-4b6f-9fce-a85e8a277f10&pd_rd_w=MMazw&pd_rd_wg=RWvMx&pf_rd_p=02e79b16-eab7-4369-852f-d04a58a4d9b5&pf_rd_r=X51ES1ATDR7SC9P0JS8A&psc=1&qid=1571593016) ($22) for calibration.

### Notes
The main idea is that we will use the first tool's X/Y location as a reference (or datum) and calibrate the remaining tools relative to the first tool's location.

Note that it is **extremely** important that the usb microscope **does not move** during this time. Tugging on the wire, leaning on the frame, and even moving the bed up-and-down during calibration will all mess with the calibration.

### The Procedure
First check your existing configuration file and ensure that no XYZ offsets are being applied to any tools yet. We can identify these as **G10** commands.

Pick up tool 0 and position it over a reference position. We chose 150x150 for this example.

Adjust the Z height such that the microscope fits below the nozzle. Manually move the camera to the center of the bed. Focus the microscope on the tip of the nozzle.

With a gluestick such as those used for printing, *glue down* the PLA microscope stand to the print bed in this position. Ensure that it is securely fastened to the bed.

Take a picture of tool 0.

Now, pick up tool 1. Move it to 150x150 location, and take a second picture.

With a picture-viewing program, flip back-and-forth between the pictures of tool 0 and tool 1.

PICTURE HERE

Use the image of tool 1 to decide what XY directions to move to such that both images have aligned nozzles. Note that one axis of the picture will be "flipped" since the microscope is upside-down pointing upwards. Delete tool 1's picture.

Now adjust the nozzle slightly (0.1mm) in the XY directions you've chosen and take another picture for tool 1. Confirm that (1) the nozzle moved in the direction you wanted and (2) the distance between tool 1 and tool 0 is getting closer. 

Repeat this process until tool 0 and tool 1's images are aligned. At this point look at the XY location of tool 1 and subtract it from 150. This is your G10 XY offset.

Apply the offset directly into your GCode console.
    
    G10 P1 X<some_value> Y<some_value>
    
Now move the tool to X150, Y150 using:
    
    G0 X150 Y150
    
Confirm that this location is the correct location. If not, switch the signs of your offset, reapply it, and try again.

Repeat this process for any additional tools you may have, calibrating them against the location of tool 0. When finished, celebrate with a Victory GIF!

<p align="center">
  <img src="img/nozzle_alignment.gif" height="300" />
</p>