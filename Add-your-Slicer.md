Other Slicer packages can be made compatible with Jubilee, provided that they respect the following nuances.

## GCode style
Jubilee uses "Marlin-flavored" GCode accepting absolute travel command moves but relative extruder command moves.

## Changing Tools
Since the firmware keeps track of changing tools, invoking a tool change from the Slicer perspective is just a matter of sending over the "Tx" command (i.e: _T0_, _T1_, etc) of the desired tool to switch to. GCode after a "Tx" command will be executed with the printer holding "Tool-x."