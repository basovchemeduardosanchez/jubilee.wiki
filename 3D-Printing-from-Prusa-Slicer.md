To get started, download [Prusa Slicer](https://www.prusa3d.com/drivers/) and install the [Prusa Slicer Jubilee Configuration](https://github.com/machineagency/jubilee/tree/master/software/slicer_settings/prusa_slic3r).

When you first open Prusa Slicer, the Configuration Assistant pops up.  Click "Next" through Prusa FFF and Prusa MSLA, and Custom Printer settings, choose your update settings, then hit "Finish".

#### How to import the PrusaSlicer config

1. Download the [PrusaSlicer config](https://raw.githubusercontent.com/machineagency/jubilee/master/software/slicer_settings/prusa_slic3r/jubilee_prusa_slicer_config_bundle.ini) to a folder on your computer (**NOTE:** make sure the file is saved with the file extension `.ini`)
2. Open the PrusaSlicer application
3. From the application menu, select: _File > Import > Import Config Bundle_
4. Select your saved config file

If your config loaded correctly, you should now see the Jubilee printer listed under user presets in the PrusaSlicer settings menus. 

## Getting the machine ready for printing.

Ensure the bed plate is installed and clear of debris.

Turn on Jubilee and home the machine. 

### Monochrome Printing
TODO: write the section on selecting slicer settings.

Start your GCode file with the upload-and-start button on the Duet UI.

### Multimaterial Printing
TODO: write this

### Adding the Jubilee build plate to Prusa Slicer

![Prusa Bed Model](https://github.com/erikmcclain/Jubilee-Mods/blob/master/wikipics/prusa_slicer_01.png)

Add the files from the link below to a directory on your PC, note if you ever change the files path you will need to re-link the files in Prusa Slicer
[https://github.com/machineagency/jubilee/tree/master/software/slicer_settings/prusa_slic3r/bed_rendering](https://github.com/machineagency/jubilee/tree/master/software/slicer_settings/prusa_slic3r/bed_rendering)

To add the files follow these steps.
1.  Open the printer settings tab 
2.  Press the "Set..." button under "Size and coordinates" for "Bed Shape"
3.  Load the "Jubilee_Bed_Graphic.png" to "Texture"
4.  Load the "Jubilee Prusa Plate.stl" to "Model" and press "OK"

![Applying Prusa Bed Model](https://github.com/erikmcclain/Jubilee-Mods/blob/master/wikipics/prusa_slicer_02.png)
