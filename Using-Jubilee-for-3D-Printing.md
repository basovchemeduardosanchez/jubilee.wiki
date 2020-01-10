Jubilee runs Marlin-flavored GCode, which is compatible with various 3D Printer Slicers. Since the firmware keeps track of changing tools, invoking a tool change from the Slicer perspective is just a matter of sending over the "Tx" command (i.e: _T0_, _T1_, etc) of the desired tool to switch to. GCode after a "Tx" command will be executed with the printer holding "Tool-x."

To get started pick a Slicer package and continue from there.
* [Printing with Simplify3D]
* [Printing with Prusa Slicer](https://github.com/machineagency/jubilee/wiki/3D-Printing-from-Prusa-Slicer)
* [Printing with Cura]