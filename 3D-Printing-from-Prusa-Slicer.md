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
