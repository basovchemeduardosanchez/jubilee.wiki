0. Pre-assemble an entire tool post and loosely fasten it to the rail approximately where you want it; don't tighten it down
1. Jog the carriage to someone around the center of the bed
2. Manually place a tool against the lock plate and lock it using the macro, and make sure so position offsets are applied in X and Y for any tools (that means T-1 is selected as the "active" tool)
3. Jog the carriage close to the parking post, without engaging the dowel pins (roughly by eye, and don't go too far in Y so you don't crash into the parking post or other parked tools)
3.
4. Jog the carriage forward in Y a bit until you start engaging the dowel pins on the tool post
5. Manually "fiddle" with the toolpost till it looks lined up by eye with the tool
6. Jog the carriage forward again in Y until the tool is properly locked against the dowel pins (the parking wings are fully engaged and you have a good lock) - usually this means the tool is all the way back against the extrusion across X that the parking post fastens to
7. Fasten down the bolts into the t-nuts to lock the parking post in the X and Y positions. Make a note of the XY position reported by the printer from DWC and save this as your XY coordinates for the current tool you're parking.
8. Adjust the toolpost Y adjustment until you're comfortable the dowel pins are relatively horizontal in this locked position. Tighten down the bolts for the Y adjustment.
9. Manually disengage the tool using the unlock macro, and back off the carriage in Y until it clears the tool completely.
10. Update your tpost and tfree macros with the new XY parked position.
11. Test a tool change to the tool you just parked.
12. Do a little happy dance, and start from step 0 for the next tool.