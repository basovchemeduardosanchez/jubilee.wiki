## Prerequisites
You must have your parking post locations dialed in such that you can automatically pick up the extruder with the heater you wish to calibrate.

## When to Calibrate an Extruder Heater
You should (re)calibrate the extruder heater
* if you have just built an extruder tool
* if you replaced the heater cartridge
* if you replaced the temperature sensor

## Steps
Open Jubilee's web page and navigate to the GCode Console. Tell Jubilee to pickup the extruder tool with the heater you wish to calibrate. Ensure that your extruder's heater and temperature sensor are plugged in and that the sensor is reading believable results. If the extruder is hot, wait for it to cool to an ambient temperature. Then enter:

    M303 Hx S250

Where _x_ is the extruder's corresponding heater index. If you did not change the config, the heater index follows the convention of 1 + _extruder\_index_. Also note that extruders are numbered starting from 0.

This procedure takes about 5 minutes and ramps the extruder heater up to 250C and then back down to near-ambient temperature. When the procedure is done, the console will report back with a message describing the heater parameters and listing any warnings.

When the machine is done calibrating, enter

    M500

to save the tuning results to the config-override.g file on the SD card.

## Warnings
* It's possible that the wiring for a heater or sensor was accidentally connected to a different tool. The calibration will abort if the sensor reading does not rise when the heater is turned on.