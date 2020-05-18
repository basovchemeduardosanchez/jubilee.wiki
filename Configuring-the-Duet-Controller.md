**This is the OLD OUT-OF-DATE WIKI!**
Please see the [new wiki](https://jubilee3d.com/) from now on.

These instructions assume you have a way to connect a MicroSD card to your computer, such as with an [adapter](https://www.amazon.com/s?k=micro+sd+card+adapter&ref=nb_sb_noss_2). If you do not have such a connection, you will need to establish an ethernet connection by applying the settings over the USB connection first and then uploading the config files over ethernet. Those instructions are [in Duet3d's documentation](https://duet3d.dozuki.com/Guide/1.\)+Getting+Connected+to+your+Duet/7). (Note that this second option is substantially more difficult.)

## Connecting and Uploading Files with a Duet2
Configuring a "Jubilee" style machine on the Duet controller is a matter of simply replacing the controllers "blank" configuration with the Jubilee configuration.

Unplug the Duet2's MicroSD card and plug it into your computer.

Open the SD card's file system. Copy and paste the contents in Jubilee's [sys](https://github.com/machineagency/jubilee/tree/master/software/duet_config_files/duet2/sys) and [macros](https://github.com/machineagency/jubilee/tree/master/software/duet_config_files/duet2/macros) folders from the repository into the respective *sys* and *macros* folders on the SD card, and overwrite all the files with the same names.

Remove the MicroSD card from your computer and plug it back into Jubilee's Duet controller. Jubilee is now ready to be powered on.