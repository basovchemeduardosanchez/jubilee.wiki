# Overview
## This is a WORK IN PROGRESS and the instructions will be updated soon. Use this procedure at your own risk.
This is a basic procedure to manually dial in parking post locations for tool on Jubilee. Please note that tool pickup and drop-off moves should be "Manhattan" style (a big move in Y until you're completely clear of any tools and parking posts, then a move in X) to avoid collisions with other tools or parking posts.

## What You'll Need
1. A fully functional printer **tool lock and motion system** (ie it homes and moves properly in X, Y, Z, and tool lock axes, and all lock/unlock/tpost/tfree macros and files have been updated to work for your machine)
2. A **fully assembled tool post**, with the required fasteners/tee-nuts to attach it to the X frame member

## What To Do
1. Power up your printer, and **home all axes**.
2. Take your parking post assembly and loosely fasten it to the rail approximately where you want it; you should still be able to move the parking post around to adjust it in X and Y.
2. Move your bed in Z such that any tools you're about to mount will fully clear the bed. Usually a value of Z50 or more is enough for this.
3. Jog the carriage to somewhere close to the center of the printer bed.
3. With tool ***T-1*** selected (no active tool), manually place your tool against the lock carriage, and lock the tool onto the carriage using the *tool lock* macro **(DO NOT SELECT A TOOL USING THE _Tx_ COMMANDS - this is critical)**
4. Jog the carriage to roughly where you want to end up across the X axis. Eyeball it, or use a measuring tape/ruler if you want to.
5. Jog the carriage forward in Y until its just in front of the parking post assembly, making sure you don't engage the parking dowel pins just yet.
6. Line up the parking post on the rail to the tool in X.
7. Slowly jog the carriage forward in Y until the tool starts engaging the parking dowel pins.
8. Take a look to make sure everything is lined up: dowel pins, parking wings, etc.
9. Jog the carriage further in Y until you've achieved a **full dock**. Depending on your tool mount, you may or may not have the tool actually touching the front of the extrusion that holds the parking posts.
10. Adjust the position in X to your liking using the steppers (not by hand, we don't want to lose position).
11. Once your tool and parking post are fully engaged and in the final position you want them to be, take a note of the X and Y values reported for the printer's current position in the web interface. This will be needed for the tpost and tfree macros for this specific tool and parking position.
12. Tighten down the tee-nuts to lock in your X position for this tool.
13. Adjust your parking post height adjustment until you're satisfied that the tool is properly supported and parallel to the Y rails of your printer. Tighten down the screws for the height adjustment to lock it in.
14. Unlock the tool from the carriage using the *tool unlock* macro (and not using a T-1 or _Tx_ command).
15. Jog the now decoupled carriage back in Y until it fully clears your tool(s) and parking post(s). Take a note of this value of Y position from the web interface, as this will be close to your final choice of "Tool Clearance Limit" for all of your _tfree_ files.
16. Update the relevant tpost and tfree files for the tool you have just set up. Make sure you're always clearing tools in Y in tfree (the max value of Y from step 15 above) before the carriage performs any X movements. Also make sure you're fully clearing tools in Y with a tool actually locked on to the carriage (this value will change per tool, and also depends on the other tools mounted to your printer's parking posts - you have to tailor this to your build).
17. Try out a tool change to the new parking post using the _Tx_ commands. Test both selecting a tool and parking it. While testing, see if your setup needs a few tweaks to make sure the lock pin fully engages the ramp (slightly change Y in tpost) upon locking. Check to see if the tool has been docked correctly after unlocking (change Y in tfree).