**This page is a draft and definitely not finished yet**

The goal is to set the XYZ offset values per nozzle such that all nozzles are aligned relative to each other. In other words, if we start at location (a,b,c) with *Tool-0*, change to any other tool, and return to location (a,b,c), the nozzle tips should be in more-or-less the exact same spot. In practice we can align tools within 0.02mm of each other in XY using the method below.

## Part 1: Measuring Z offsets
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



## Measuring XY offsets
Here, when the carriage is empty, we assume a "virtual tool" that sits directly on top of the ZProbe location. The goal is to find the XY offset from tool to ZProbe as shown in the image below.

![](img/default_extruder_probe_offset.PNG)

Note that it is not sufficient to simply take the values from the CAD model as shown above. Each tool is assembled slightly differently, so these values need to be measured on the actual tool itself.

To start, we will get a measurement from 

For extruders there are two ways of measuring tool offsets
* by [printing a Vernier scale](https://www.thingiverse.com/thing:2847643)
* using a usb microscope

This page discusses the usb microscope method as it is more generalizeable across tools.
### Measuring and Setting Offsets with a USB Microscope

USB Microscopes are now fairly cheap. We use [this microscope](https://www.amazon.com/Jiusion-Magnification-Endoscope-Microscope-Compatible/dp/B06WD843ZM/ref=sxin_0_ac_d_pm?ac_md=1-0-VW5kZXIgJDI1-ac_d_pm&keywords=usb+microscope&pd_rd_i=B06WD843ZM&pd_rd_r=1811b325-b820-4b6f-9fce-a85e8a277f10&pd_rd_w=MMazw&pd_rd_wg=RWvMx&pf_rd_p=02e79b16-eab7-4369-852f-d04a58a4d9b5&pf_rd_r=X51ES1ATDR7SC9P0JS8A&psc=1&qid=1571593016) ($22) for calibration.

### The General Idea
Our goal is to have the active tips of all tool move to the same position in the real world when commanded to move to the same position. Our coupling is **repeatable**, so the a single tool will be picked up in a consistent fashion. But all tools will be assembled slightly differently, so their "pickup" locations will likely all be different. We must dial in a constant offset setting for each tool such that they match each other.

To calibrate the tools against each other. We need a way to measure __the differences in positions between tools.__ One way to do that is with a usb microscope pointed upwards to take pictures of nozzles in the same commanded position and then correcting this position by eye until the nozzles overlap each other. In practice, we can get XY nozzle alignment that's __better than 0.05mm__ using this method across tools.

To make this work, we need to ensure that the usb microscope position remains absolutely fixed to the frame when we change tools. The default usb microscope is pretty bad at doing this, so we made a better one that you can download and print.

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